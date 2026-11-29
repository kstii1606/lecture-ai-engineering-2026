# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：
　app/mcp_servers.jsonに追加するだけで拡張性が高まることを理解できた

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加
- 結果：
　変更前
　　[tool call]   glossary_search_glossary({'query': '第2回'})
　　[usage] 入力 5,487 tokens / 出力 185 tokens / モデル応答 2 回
　変更後
　　[tool call]   glossary_get_lecture_summary({'lecture': 2})
　　[usage] 入力 5,942 tokens / 出力 245 tokens / モデル応答 2 回
- 気づき・疑問：
　　search_glossary：講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
　　get_lecture_summary：指定した回（1始まりの整数）の講義の要点を返す。
　　なので回答が異なることを確認できた
