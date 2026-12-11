# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：

STEP1 

    @techmen668 ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run --with mlflow==3.18.0 python -m app.gate
    [条件] モデル gemini-3.5-flash-lite ／ 指示 fa2ed182b0d1 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット cd35f77
    [段階0] テストを実行します（LLM を呼びません）
    1 failed, 29 passed in 4.81s
    ベースラインから変わったもの: 指示、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
    ..F...........................                                           [100%]
    =================================== FAILURES ===================================
    ________________ test_ask_prints_input_and_output_token_counts _________________

    monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x733b81240ef0>
    capsys = <_pytest.capture.CaptureFixture object at 0x733b81240bf0>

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
    ----------------------------- Captured stdout call -----------------------------
    [response_time] 1.25 sec
    [tokens] input=12 output=7
    =========================== short test summary info ============================
    FAILED tests/test_ask.py::test_ask_prints_input_and_output_token_counts - ass...
    1 failed, 29 passed in 4.81s

[判定] 不合格：段階0のテストが通りません。

テストの期待値が 0.2 のままなのに、app/ask.py の TEMPERATURE が 0.7
に変更されていたため、段階0で不合格になった。第1回の宿題の実装でTEMPERATUREを0.7に変更したものを元に戻す必要が生じた。

app/ask.pyファイルのTEMPERATUREのパラメータを0.2に戻し、再実行した。

    @techmen668 ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run --with mlflow==3.18.0 python -m app.gate
    [条件] モデル gemini-3.5-flash-lite ／ 指示 fa2ed182b0d1 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット cd35f77（未コミットの変更あり）
    [段階0] テストを実行します（LLM を呼びません）
    30 passed in 4.63s
    ベースラインから変わったもの: 指示、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
    [段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
    lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・5.7 秒）
    モデルが混み合っています（503）。少し待ってから再実行してください。（30 秒待って再実行します）
    lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.2 秒）
    lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.4 秒）
    [集計]
    退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
    出典付与率: 1.00（ベースライン 1.00 ± 0.00）
    検索エラーの割合: 0.00（ベースライン 0.00）
    1回の質問のモデル応答: 2.00（ベースライン 2.33）
    1回の質問の時間: 平均 3.5 秒・中央値 2.4 秒・最大 5.7 秒（ベースライン 平均 2.6 秒）
    [判定] 合格：退行ケースはすべて合格しました
    [run] MLflow に記録しました（experiment: lec08-gate ／ run: cd35f77+未コミットの変更）
    画面で見るには、別のターミナルで次を実行します:
    uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
    2026/12/11 08:50:56 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...



model・・・gemini-3.5-flash-lite
instructions_sha・・・fa2ed182b0d1
tools_sha・・・03f13ee9fb3e
index_sha・・・600d7a3633d8
rag_top_k・・・5
eval_set・・・data/eval/lec08_regression.jsonl v1
judge・・・ルール判定（LLM 採点なし）
pass_rate・・・1
citation_rate・・・1
requests_per_question・・・2
latency_sec・・・平均3.45333 　中央2.4　最大5.71

STEP2

    @techmen668 ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run --with mlflow==3.18.0 python -m app.gate --name 出典の指示なし
    echo $?

    [条件] モデル gemini-3.5-flash-lite ／ 指示 793e114bb2b3 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット cd35f77（未コミットの変更あり）
    [段階0] テストを実行します（LLM を呼びません）
    30 passed in 5.00s
    ベースラインから変わったもの: 指示、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
    [段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
    モデルが混み合っています（503）。少し待ってから再実行してください。（30 秒待って再実行します）
    lec01-5steps   出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・8.7 秒）
        回答の冒頭: 第1回講義資料によると、AIエンジニアリングは以下の5つの工程の繰り返し（改善サイクル）で行われます。  1. **問題設定**    - 入力と出力を決める …
    lec02-lora     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・3.9 秒）
        回答の冒頭: 第2回の講義資料によると、LoRAでは以下のように固定するものと学習するものが分かれています。  * **固定するもの（学習しないもの）：**   * 元の重み…
    lec03-loop     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・4.8 秒）
        回答の冒頭: 第3回資料では、エージェントの「ループ」の仕組みについて以下のように説明されています。  * **ツールの結果を自動的にモデルに入力する仕組み**として説明され…
    [集計]
    退行ケースの合格率: 0.00（ベースライン 1.00 ± 0.00）
    出典付与率: 0.00（ベースライン 1.00 ± 0.00）
    検索エラーの割合: 0.00（ベースライン 0.00）
    1回の質問のモデル応答: 2.00（ベースライン 2.33）
    1回の質問の時間: 平均 5.8 秒・中央値 4.8 秒・最大 8.7 秒（ベースライン 平均 2.6 秒）
    [判定] 不合格：退行ケースのうち 3 件が不合格です。この変更はゲートで止まります
    [run] MLflow に記録しました（experiment: lec08-gate ／ run: 出典の指示なし）
    画面で見るには、別のターミナルで次を実行します:
    uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
    2026/12/11 09:26:01 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...
    1

runの結果比較

| 確認項目|STEP1のrun |出典の指示なし |
|---|---:|---:|
|instructions_sha |fa2ed182b0d1|793e114bb2b3|
|model |gemini-3.5-flash-lite|gemini-3.5-flash-lite|
|index_sha |600d7a3633d8|600d7a3633d8| 
|citation_rate|1|0| 
|pass_rate |1|0| 

search_materialsのspan出力確認

    - page_id: lec03-main-p012
    document_id: lec03-main
    lecture: 3
    document_title: AIエージェント
    section: Part 2 エージェントを組み立てる
    title: ループ：ツールの結果を自動的にモデルに入力する
    page: 12

- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：STEP1のrunと「出典の指示なし」のrunを比較すると、モデルと検索インデックスは同じで、instructions_shaだけが変わっていた。その結果、citation_rateが1から0、pass_rateが1から0へ低下したsearch_materialsのトレースではページ番号を含む検索結果が取得できていたため、原因は検索ではなく、出典を付ける指示を削除したことによる回答生成の変更である。

STEP3

[判定] 合格：退行ケースはすべて合格しました


- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
