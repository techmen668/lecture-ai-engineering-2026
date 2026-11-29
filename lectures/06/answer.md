# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary　　　　　　　　　　　

- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル レベル'})

- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})

- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})

- 気づき・疑問：

演習のSTEP1にてエージェントのツールを表示した際にmake_quizのツールに関するエラーが発生した。原因を調べると、第5回の更新を取り込んだ際にツールの実装と承認処理が失われ、登録だけが残っていた。復旧中に検索用ツールも一時的に抜けたため、別のエラーが続いた。必要な実装を戻した後、ツール一覧は表示できた。


## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎


- やったこと：

  1. `app/mcp_server.py`の改変
  2. `git status` で、変更されたファイルが `app/mcp_server.py` だけであることを確認。
  3. エージェント側を変えずに、一覧に `glossary_get_lecture_summary` が増えたことを確認。
  4. 「第2回では何を学びますか？」と質問し、書き足したツールが呼ばれることを確認。
  5. `uv run pytest -q` を実行し、テストがすべて通ることを確認。


- 結果：

2.`git status` で、変更されたファイルが `app/mcp_server.py` だけであることを確認

  @techmen668 ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $  source /workspaces/lecture-ai-engineering-2026/.venv/bin/activate
  (aie2026-exercises) @techmen668 ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ git status
  On branch lec06
  Your branch is up to date with 'origin/lec06'.

  Changes not staged for commit:
    (use "git add <file>..." to update what will be committed)
    (use "git restore <file>..." to discard changes in working directory)
          modified:   app/mcp_server.py
          modified:   lectures/06/answer.md

3. エージェント側を変えずに、一覧に `glossary_get_lecture_summary` が増えたことを確認

  (aie2026-exercises) @techmen668 ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --list-tools
  [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
  [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
  [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
  Installed 46 packages in 1.04s
                  pydantic-ai v2.57.0 • Python 3.12.3
        / \
      /   \       agent: target • model: test:test • tools: 8 • capabilities: 0
    /___.___\
    /    |    \    observability: off — see every model and tool call live, with cost
  /      |      \    set it up free with Logfire and a GitHub login: https://pydantic.dev/ai-setup.md
  `---.._|_..---'    or use any OpenTelemetry backend: https://pydantic.dev/docs/ai/logfire/#otel

                  goes away once observability is on — or PYDANTIC_AI_NO_BANNER=1
  モデルに見えているツール: 8 個
　(略)

  [glossary_get_lecture_summary]
    指定した回（1始まりの整数）の講義の要点を返す。
    
    「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
    引数: {"lecture": {"title": "Lecture", "type": "integer"}}

4. 「第2回では何を学びますか？」と質問し、書き足したツールが呼ばれることを確認

  (aie2026-exercises) @techmen668 ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"
  [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
  [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
  [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
  [model] gemini-3.5-flash-lite
  [tools] MCP サーバー（app/mcp_servers.json）
                  pydantic-ai v2.57.0 • Python 3.12.3
        / \
      /   \       agent: target • model: google:gemini-3.5-flash-lite • tools: 8 • capabilities: 0
    /___.___\
    /    |    \    observability: off — see every model and tool call live, with cost
  /      |      \    set it up free with Logfire and a GitHub login: https://pydantic.dev/ai-setup.md
  `---.._|_..---'    or use any OpenTelemetry backend: https://pydantic.dev/docs/ai/logfire/#otel

                  goes away once observability is on — or PYDANTIC_AI_NO_BANNER=1
  第2回では**「ファインチューニングとLoRA」**について学びます。

  ### 主な学習内容
  1. **事前学習とファインチューニングの違い**
    - ファインチューニングが向く場面（出力形式や口調、特定タスクの振る舞いの制御）と、向かない場面（新しい事実の追加など）の理解。
  2. **SFT（教師あり微調整）**
    - 入力と出力のペアデータを使った学習の考え方とデータの重要性。
  3. **PEFTとLoRA（Low-Rank Adaptation）**
    - 全パラメータではなく小さな低ランク行列だけを学習させることで、必要なGPUメモリや保存容量を大幅に削減する仕組み。
    - 主なハイパーパラメータ（ランク $r$、学習率、エポック数）やQLoRAとの違い。
  4. **演習**
    - Google Colab上で小さなモデルをLoRAで学習させ、出力形式の遵守率などを学習前後で比較する体験。

  ---
  関連する回：第2回

  --- trace ---
  [tool call]   glossary_get_lecture_summary({'lecture': 2})
  [tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

  ## この回のねらい

  - 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
  - LoRAの考え方を理解し、Google Colab上で小さなモデルを…
  [usage] 入力 5,938 tokens / 出力 253 tokens / モデル応答 2 回


5. `uv run pytest -q` を実行し、テストがすべて通ることを確認します

  (aie2026-exercises) @techmen668 ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run pytest -q

  ..F....................                                                                                                                                                                                                              [100%]
  ================================================================================================================= FAILURES =================================================================================================================
  ______________________________________________________________________________________________ test_ask_prints_input_and_output_token_counts _______________________________________________________________________________________________

  monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7ba1227c6b40>, capsys = <_pytest.capture.CaptureFixture object at 0x7ba1227c66c0>

      def test_ask_prints_input_and_output_token_counts(monkeypatch, capsys):
          call = {}
      
          class FakeClient:
              class models:
                  @staticmethod
                  def generate_content(model, contents, config):
                      call.update(model=model, contents=contents, config=config)
                      return SimpleNamespace(
                          usage_metadata=SimpleNamespace(
                              prompt_token_count=12,
                              candidates_token_count=7,
                          ),
                          text="回答",
                      )
      
          monkeypatch.setattr(ask.genai, "Client", lambda api_key: FakeClient())
          monkeypatch.setattr(ask, "get_api_key", lambda: "test-key")
          monkeypatch.setattr(ask.time, "perf_counter", iter([1.0, 2.25]).__next__)
      
          assert ask.ask("質問") == "回答"
          assert call["model"] == ask.MODEL
          assert call["contents"] == "質問"
  >       assert call["config"].temperature == ask.TEMPERATURE == 0.2
  E       assert 0.7 == 0.2
  E        +  where 0.7 = ask.TEMPERATURE

  tests/test_ask.py:29: AssertionError
  ----------------------------------------------------------------------------------------------------------- Captured stdout call -----------------------------------------------------------------------------------------------------------
  [response_time] 1.25 sec
  [tokens] input=12 output=7
  ========================================================================================================= short test summary info ==========================================================================================================
  FAILED tests/test_ask.py::test_ask_prints_input_and_output_token_counts - assert 0.7 == 0.2
  1 failed, 22 passed in 7.76s


- 気づき・疑問：

  テストは22件通過し、1件は `app.ask` の温度設定（0.7）とテストの期待値（0.2）の不一致で失敗した。どちらの値を正とするか確認が必要。

  











- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：