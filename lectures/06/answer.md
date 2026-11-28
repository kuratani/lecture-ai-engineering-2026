# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
  - glossary_search_glossary
- STEP 2 の [tool call]：
  - glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  - fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング とは'})
  - aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})
- 気づき・疑問：
  - AWS のツール名は `aws_aws___search_documentation` で、`aws` が2回出てくる。設定ファイルのサーバー名 `aws` に、サーバー側のツール名が連結しているためである
  - STEP 4 の入力は 11,272 トークンで、STEP 2 の約16倍だった。サーバーを追加すると、そのツールの説明文も毎回送られるので、使わないサーバーは外しておいたほうがよい
  - STEP 4 では、最初の日本語の検索で目的の結果が出ず、英語で検索し直していた。検索語の言語で結果が変わるのは意外だった

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` の1行を追加した。エージェント側（`app/mcp_servers.json`、`app/mcp_agent.py`）は変えていない
- 結果：
  - `--list-tools` で、ツールが7個から8個になり、`glossary_get_lecture_summary` が追加された
  - 「第2回では何を学びますか？」と質問すると、`glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回の要点をもとに回答した
  - `uv run pytest -q` は 21 passed だった
- 気づき・疑問：
  - エージェントは起動するたびにツールの一覧をサーバーから取得するので、サーバー側に1行足すだけで使えるようになった
  - 引数の型 `integer` と説明文は、関数の型ヒントと docstring から作られている。説明文の書き方で、モデルがツールを選ぶかどうかが変わりそうだ
