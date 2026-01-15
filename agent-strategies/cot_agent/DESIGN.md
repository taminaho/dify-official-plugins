# CoT Agent 実装ガイド

このドキュメントは、`agent-strategies/cot_agent` 配下で Dify Agent がどのように実装され、実行時にどのように動作するかをまとめたものです。エントリポイント、マニフェスト構造、各戦略のフローを把握するための概要として活用してください。

## コンポーネント構成

```mermaid
flowchart TD
    A[main.py<br>Plugin エントリポイント] --> B[manifest.yaml<br>プラグイン定義]
    B --> C[provider/agent.yaml<br>エージェント登録]
    C --> D[provider/agent.py<br>AgentProvider 実装]
    C --> E[strategies/function_calling.py]
    C --> F[strategies/ReAct.py]
    F --> G[prompt/template.py<br>ReAct 用プロンプト]
    F --> H[output_parser/cot_output_parser.py<br>ストリーム解析]
```

- **エントリポイント (`main.py`)**: `Plugin(DifyPluginEnv(MAX_REQUEST_TIMEOUT=240))` を生成し、プラグインサーバーを起動します。Dify ランタイムからは `manifest.yaml` を通じてこのエントリポイントが呼ばれます。
- **マニフェスト (`manifest.yaml`)**: プラグインのメタデータとランナー設定を宣言し、エージェント戦略を `agent_strategies` 配列で公開します。
- **プロバイダ (`provider/agent.yaml` & `provider/agent.py`)**: `AgentProvider` を継承した `LanggeniusAgentProvider` を登録し、実際の戦略コード（`strategies/*.py`）へのエントリを提供します。

## Function Calling 戦略

`strategies/function_calling.py` は、LLM の Function Calling 機構を用いてツール呼び出しを逐次実行するシンプルな戦略です。

### 入力パラメータ
- `query` / `instruction`: ユーザー質問とシステム指示をプロンプト化。
- `model`: `AgentModelConfig` により LLM 設定（履歴メッセージ、補完パラメータ、機能フラグ）を受け取ります。
- `tools`: 利用可能なツール一覧。`_init_prompt_tools` により LLM に渡すツールスキーマへ変換されます。
- `maximum_iterations`: ツール呼び出しを繰り返す最大ステップ数（デフォルト 3）。
- `context`: 取得済みコンテキストを Retriever 資源として最後に返却可能。

### フロー概要
1. **プロンプト組み立て**: 履歴メッセージの先頭に System 指示、末尾に User クエリを追加し、必要に応じて画像をテキスト化してトークン削減します。
2. **LLM 呼び出し**: `ModelFeature.STREAM_TOOL_CALL` が有効ならストリーミングで受信し、`tool_calls` が含まれるかを確認。`stop` 語はパラメータから取得します。
3. **ツール検出とレスポンス集約**: ストリーム/一括結果からツール名・引数を抽出しつつ、モデル出力テキストを蓄積。最終イテレーションではツールなしで直接回答を返します。
4. **ツール実行**: 抽出したツールごとに `self.session.tool.invoke` を呼び、テキスト・リンク・画像・JSON などのレスポンスを統合。画像や BLOB は追加の AgentInvokeMessage として透過的に上位へ返却します。
5. **ログと使用量の集計**: 各ラウンド・モデル呼び出し・ツール呼び出しで `LogMessage` を生成し、価格・トークン数などのメタデータを `ExecutionMetadata` にまとめ、最後に JSON で返却します。

### ループ終了条件
- ツール呼び出しが検出されない（`function_call_state` が False）。
- `maximum_iterations` に達する。
- 最終ステップに到達した場合はツール定義を除去し、LLM に直接回答させます。

## ReAct 戦略

`strategies/ReAct.py` は Reasoning + Acting の交互プロセスを実装し、LLM ストリームを解析しながらツールを逐次実行します。

### プロンプト
- `prompt/template.py` の ReAct テンプレートを使用し、`{{instruction}}`・`{{tools}}`・`{{tool_names}}` を埋め込んだ System メッセージを生成します。
- `stop` 語に "Observation" を自動追加（ただし一部プロバイダは除外）し、Thought/Action/Observation のサイクルを閉じやすくします。

### ストリーム解析
- `output_parser/cot_output_parser.py` の `CotAgentOutputParser.handle_react_stream_output` が LLM のトークンストリームを走査し、
  - `Thought:` / `Action:` / `Answer:` のプレフィックスで状態遷移を管理。
  - JSON ブロックを検出して `AgentScratchpadUnit.Action` として構造化。
  - それ以外のテキストは状態付き `ReactChunk` として返却。
- この仕組みにより、Reasoning とツール実行の境界をストリーム上で判定します。

### 実行サイクル
1. **プロンプト生成**: 履歴と直近の思考ログ (`agent_scratchpad`) をまとめて LLM に投げる。最終イテレーションではツールリストを空にして強制終了させる。
2. **LLM ストリーム処理**: `ReactChunk` をユーザー向けメッセージとして逐次送信しつつ、`Action` を検出すると scratchpad に保持。
3. **ツール呼び出し**: `AgentScratchpadUnit.Action` が存在すれば対応ツールを実行し、結果を Observation として scratchpad に格納。画像・BLOB は追加メッセージとして透過させます。
4. **ログ記録**: Thought/Action/Observation/Usage を各ステップの `LogMessage` に記録。
5. **終了**: 最大イテレーションまたはツール呼び出しなしで停止。コンテキストがあれば Retriever 資源を返し、累積使用量を JSON で通知します。

## 共通の補足事項
- 両戦略とも `maximum_iterations` と `history-messages` 機能をサポートし、`context` が与えられれば最後に Retriever 情報を返却します。
- `tool_instances` には実行時パラメータも含まれ、LLM からの引数とマージしてツールを呼び出します。
- 画像応答は BLOB/IMAGE_LINK を透過し、LLM には "すでに生成済み" である旨を知らせる文面を付与します。

## 参考ファイル
- エントリポイントとマニフェスト: `main.py` / `manifest.yaml`
- エージェント登録: `provider/agent.yaml`, `provider/agent.py`
- 戦略実装: `strategies/function_calling.py`, `strategies/ReAct.py`
- プロンプトと出力解析: `prompt/template.py`, `output_parser/cot_output_parser.py`
