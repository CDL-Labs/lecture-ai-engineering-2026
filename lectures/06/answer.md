# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
  - 通常のエージェント：search_materials
  - MCPエージェント：glossary_search_glossary
- STEP 2 の [tool call]：
  - [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  - [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - [tool call]   aws_aws___search_documentation({'search_phrase': '"Using versioning" Amazon S3 S3 バージョニング', 'topics': ['general']})
- 気づき・疑問：
  - MCPを利用することで、エージェント本体のコードを変更せず、設定ファイルへの追記だけで利用可能なツールを1個から7個に拡張できることが確認できた。
  - AWSのドキュメント検索では、モデルが検索条件を変更して再検索する動作も確認できた。
  - 今後、複数のMCPサーバーを接続した際のツール選択の精度や、トークン消費量、アクセス権限の管理についても検証してみたい。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追加し、既存の関数をMCPツールとして公開した。
- 結果：
  - --list-tools で glossary_get_lecture_summary が追加され、ツール数が7個から8個になったことを確認した。
  - 「第2回では何を学びますか？」という質問に対して、以下のツールが呼び出され、講義概要が返された。
  - [tool call]   glossary_get_lecture_summary({'lecture': 2})
  - pytestの実行結果：21 passed in 4.19s
- 気づき・疑問：
  - 既存の関数を1行のコードでMCPツールとして公開でき、エージェント側のコードを変更せずに機能を拡張できることが確認できた。
  - MCPによってツールの提供側と利用側を分離できるため、複数のAIエージェント間でツールを再利用する際にも有効だと感じた。
