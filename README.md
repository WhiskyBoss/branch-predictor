# 分支預測實驗室 Branch Predictor Lab

單檔 `index.html`（zh-Hant、無外部相依、行動優先），比較六種真實實作的分支預測器在同一條分支軌跡上的表現。

## 功能
- 預測器：Always-Taken、1-bit、2-bit 飽和計數器、Two-Level Adaptive（local history + PHT）、Gshare（GHR XOR PC）、Perceptron（權重向量 + 歷史內積 + 訓練門檻 θ）。
- 軌跡來源：迴圈、交替、相關分支、隨機偏置（可設種子）、巢狀迴圈，以及自訂序列編輯器（`T/N` 或 `B1:T B2:N`）。
- 比較表：正確率、誤預測數、誤預測罰則 cycles（可調）；內部狀態視覺化（計數器熱圖 / perceptron 權重）；逐步重播。

## 原理
每個預測器都是獨立的 predict/update 實作，依序跑過整條軌跡；表格以 PC 索引、固定大小，會發生別名碰撞，如真實硬體。Perceptron 採 Jiménez & Lin (2001) 的簡化版：8-bit 全域歷史、16 個 perceptron、θ=29。

## Caveats
教育用途簡化模型：不模擬 BTB、return stack、間接分支目標預測與取指頻寬；罰則 cycles 為固定值估算；結果不代表任何真實處理器。
