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
  - `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` の1行を追加した。
- 結果：
  - `--list-tools` で、ツールが7個から8個になり、`glossary_get_lecture_summary` が追加された
  - 「第2回では何を学びますか？」と質問すると、`glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回の要点をもとに回答した
  - `uv run pytest -q` は 21 passed だった
- 気づき・疑問：
  - エージェントは起動するたびにツールの一覧をサーバーから取得するので、サーバー側に1行足すだけで使えるようになった


---

- 取り組んだレベル：実装
- やったこと：
  - 第3回で作った `make_quiz` を、`app/mcp_server.py` で公開した。範囲外の回では、問題を作れる回の一覧を `return` で返す
  - 公開しただけでは、「第99回のクイズを作って」と聞いてもツールが呼ばれなかった（3回試して3回とも）。モデルは自分で「存在しない」と判断し、「第1回〜第10回など」と回の範囲を推測で答えていた
  - そこで docstring に「その回があるか分からなくても、まずこのツールを呼ぶこと」と書き足した
  - 比べるために、一時的に `return` を `raise ValueError` に変えて試した（試したあと元に戻した）
- 結果：
  - docstring を直したあとは、ツールが呼ばれた
    - `[tool call]   glossary_make_quiz({'lecture': 99})`
    - `[tool return] glossary_make_quiz -> 第99回の用語は用語集にありません。問題を作れる回: 第1回, 第2回, 第3回, 第4回, 第6回`
    - 回答にも、この5つの回がそのまま出た
  - `raise` にしたときは、`[tool error] glossary_make_quiz -> Error executing tool make_quiz` だけがモデルに届き、作れる回の一覧は届かなかった。モデルは「第1回〜第15回など」と、また推測で答えた
  - `uv run pytest -q` は 21 passed だった
- 気づき・疑問：
  - 分かりやすいメッセージを返す処理を書いても、ツールが呼ばれなければ意味がない。範囲外のときにどうするかも、説明文に書いておく必要があった
  - `raise` だと、例外のメッセージはサーバーの中で止まり、モデルには一般的なエラー文しか届かない。モデルに読ませたい内容は `return` で返すほうがよい
