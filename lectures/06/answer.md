# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation
- 気づき・疑問：エージェントから使えることを確かめられた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：エージェント側は変えずにサーバ側のmcp_server.pyを修正し、ツールを追加・公開する。
- 結果：一覧にツールが増え、質問で呼ばれた。テストも問題なく完了した。
- 気づき・疑問：エージェントは、サーバに毎回問い合わせるため、エージェント側を変えずにサーバ側を変えるという方法がある。どちらを変えるかは、変更量や変更範囲によると思った。
