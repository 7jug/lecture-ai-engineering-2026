# 第6回 解答

## 演習

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：外部サーバーを足すとツールの説明文だけで入力が増える（STEP 2 は 715 tokens、STEP 3・4 は約1万 tokens）。fetch の説明文は作者が書いた英文がそのままモデルに渡る

## 宿題

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に server.tool()(tools.get_lecture_summary) を1行追加（エージェント側は変更なし）
- 結果：ツールが7個→8個になり glossary_get_lecture_summary が追加。「第2回では何を学びますか？」で glossary_get_lecture_summary({'lecture': 2}) が呼ばれた。pytest 21 passed
- 気づき・疑問：エージェントは起動のたびにサーバーへツール一覧を問い合わせるので、サーバー側の変更だけで使えるツールが増える
