配布ノートブックから変えた箇所はRETRIEVERS の並び、USE_RERANKER = True、RERANKER_NAME = "bge"、CONTEXT_TOP_K = 10、GENERATOR の model と revision、RUN_ID です。
検索コード（Step 3〜5）と推論コード（Step 7〜8）は配布のままで変えていません。
v1 は lora_prep の実行で 0.36046 でした。設定は実行フォルダの generation_config.json と retrieval_config.json で確認済みです。
v4 は run_lora_v4 で 0.34053 でした。
