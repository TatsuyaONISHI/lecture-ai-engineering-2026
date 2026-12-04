# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、用語集 MCP サーバーから各回の要点を返すツールを公開した。
- 結果：`--list-tools` に `glossary_get_lecture_summary` が表示された。「第2回では何を学びますか？」のトレースで `glossary_get_lecture_summary({'lecture': 2})` が呼び出され、第2回の要点が返った。`uv run pytest -q` は 21 件すべて成功した。
- 気づき・疑問：サーバーが公開するツールを追加すると、エージェント側のコードを変更しなくても、起動時にツール一覧が取得され質問に応じて使われる。
