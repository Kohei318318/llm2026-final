# LLM講座2 2026 最終課題（RAG）

## ファイル構成
- rag_inference.ipynb: 提出に使った検索・推論ノートブック
- 01_synth_qa.ipynb: 配布チャンクから Qwen3.5-0.8B で QA を合成し，機械的フィルタで採用する
- 02_build_train_data.ipynb: 合成質問を検索し，資料10件を付けた学習データを作る
- 03_lora_train.ipynb: LoRA の学習
- 04_merge_and_upload.ipynb: LoRA を元の重みへ書き戻し，元と同じ構造で保存して Hugging Face に上げる

## 提出時のコード（rag_inference.ipynb）
運営配布のノートブックから変えた箇所は次のとおり．
- [step1.1]: RETRIEVERS の並び，USE_RERANKER = True，RERANKER_NAME = "bge"，CONTEXT_TOP_K = 10，RUN_ID
- [step7.1]: GENERATOR の model と revision，生成パラメータ（max_new_tokens 128，temperature 0 など），answer_prompt

検索コード（Step 3〜5）と，モデルの起動・生成（[step7.2]・[step8.1]）は配布のまま．
検索設定は BM25 + Ruri + BGE-M3（RRF），BGE リランカー，候補50件，文脈10件．

## スコア
- v1（lora_prep）: 0.36046（最良）
- v4（run_lora_v4）: 0.34053（最後の提出）
v1 と v4 は，GENERATOR の model と revision だけが違い，検索設定は同じ．
設定は実行フォルダの generation_config.json と retrieval_config.json で確認済み．

## モデル（Hugging Face，revision 固定）
- v1: Kohei0318/llm2026-qwen35-lora-v1 / ddd5349f47f1a82a12a3ba461e0c55a2bc587bdf
- v2: Kohei0318/llm2026-qwen35-lora-v2 / c2d6478fba7bf30611da8045acec826652cc7de6
- v3: Kohei0318/llm2026-qwen35-lora-v3 / ed3e8caac83d4b7d3e2e22009082f6c89441d225
- v4: Kohei0318/llm2026-qwen35-lora-v4 / 98cc1f41b1e53c48f4909d48ae11d19e23fae0a1

## 学習について
- 学習データは，配布チャンクのみから合成した QA．公式の質問ファイル，人手作成データ，外部データは使っていない．
- v1〜v3 の資料は Ruri の検索結果から作り，v4 の資料は本番と同じ検索で作った．
- 学習用コードは全バージョンで共通．バージョンごとの違いは，03_lora_train.ipynb と 04_merge_and_upload.ipynb の設定ブロックのコメントに記載．
- 01_synth_qa.ipynb は，2回の実行（乱数の種，質問の長さの範囲，保存先のみ違う）を1つにまとめたもの．1回目は，フィルタ前の生出力を保存していなかった．
- 合成 QA の作成には，公式の質問は使っていない．
