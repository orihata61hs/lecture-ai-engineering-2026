# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': '[https://modelcontextprotocol.io/](https://modelcontextprotocol.io/)'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - エージェント側（`app/mcp_servers.json`・`app/mcp_agent.py`）は変更せず、サーバー側の `app/mcp_server.py` に `tools.get_lecture_summary` を公開して保存した。
  - `git status` で変更ファイルを確認し、`uv run python -m app.mcp_agent --list-tools` と `uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"` を実行した。
  - `uv run pytest -q` でテストを実行し、途中で見つかった `app/ask.py` のインデント崩れを修正して再確認した。
- 結果：
  - `--list-tools` の一覧に `glossary_get_lecture_summary` が追加され、モデルに見えているツールが7個から8個に増えたことを確認した。
  - `--trace "第2回では何を学びますか？"` の実行で `[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回の講義要点をもとに回答が返ることを確認した。
  - （※`uv run pytest -q` の最終結果をここに記入してください。例：全テストが通過した／修正後に再実行して確認した）
- 気づき・疑問：
  - エージェント側のコードや設定を変更しなくても、起動時にMCPサーバーへツール一覧を問い合わせる仕組みのため、サーバー側の公開追加だけで新しいツールが利用できる点が便利だと感じた。
  - 過去の演習ファイル（`app/ask.py`）に残っていたインデント不備が `pytest` 失敗の原因になっており、今回の変更と既存の不具合を切り分けて確認する重要性を実感した。※どこかのタイミングでmainを更新していた模様
