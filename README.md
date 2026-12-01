配布ノートブックから変えた箇所はRETRIEVERS の並び、USE_RERANKER = True、RERANKER_NAME = "bge"、CONTEXT_TOP_K = 10、GENERATOR の model と revision、RUN_ID です。
検索コード（Step 3〜5）と推論コード（Step 7〜8）は配布のままで変えていません。
v1 は lora_prep の実行で 0.36046 でした。設定は実行フォルダの generation_config.json と retrieval_config.json で確認済みです。
v4 は run_lora_v4 で 0.34053 でした。
## スコア
- v1（lora_prep）: 0.36046（最良）
- v4（run_lora_v4）: 0.34053（最後の提出）
v1 と v4 は、GENERATOR の model と revision だけが違い、検索設定は同じです。

## 提出時の revision
- v1: Kohei0318/llm2026-qwen35-lora-v1 / ddd5349f47f1a82a12a3ba461e0c55a2bc587bdf
- v4: Kohei0318/llm2026-qwen35-lora-v4 / 98cc1f41b1e53c48f4909d48ae11d19e23fae0a1
