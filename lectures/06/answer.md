# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
[tool call]   aws_aws___search_documentation({'search_phrase': '"Versioning" site:docs.aws.amazon.com/AmazonS3/latest/userguide', 'topics': ['general']})
- 気づき・疑問：

- 取り組んだレベル：基礎
- 変更したこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、既存の講義要約関数をMCPツールとして公開した。
- 動作確認：「第2回では何を学びますか？」と質問すると、`glossary_get_lecture_summary({'lecture': 2})` が呼ばれた。返された要約をもとに、ファインチューニングとLoRAの要点や演習内容が説明された。
- テスト結果：`uv run pytest -q` → `21 passed in 4.42s`
- 気づき：サーバー側で関数を公開すると、エージェントが接続時にツールを取得し、質問に応じて引数を指定して呼び出せることが分かった。