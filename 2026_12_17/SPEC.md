# SPEC — 模型參數與超參數（Model Parameters & Hyperparameters）講義與實作

## 1. 目標
產出一份給機器學習初學者（徐老師課程學員）的繁體中文講義 Markdown，以及一份可直接執行的 Jupyter Notebook 實作檔，完整說明「模型參數（Model Parameters）」與「超參數（Hyperparameters）」的差異、實際觀察方式與調參流程。

## 2. 交付檔案（皆位於 `2026_12_17`）
- `模型參數與超參數.md`：繁體中文講義。
- `模型參數與超參數.ipynb`：繁體中文實作 Notebook，**所有 cell 都已執行並保存輸出**，不得有 error 輸出。

## 3. 講義 Markdown 規格
1. 使用繁體中文，標題層級清楚，適合課堂教學與自學。
2. 至少包含以下章節：
   - 學習目標與一句話總結
   - 什麼是模型參數：定義、由訓練資料學習而來、常見例子（線性迴歸係數與截距、決策樹的切分條件、神經網路權重與偏差）
   - 什麼是超參數：定義、由人（或搜尋流程）在訓練前設定、常見例子（決策樹 `max_depth`、KNN `n_neighbors`、SVM `C`／`kernel`、Ridge `alpha`、學習率、樹的數量等）
   - 模型參數 vs 超參數比較表（至少涵蓋：來源、何時決定、誰決定、是否由訓練更新、範例、如何取得）
   - 以 scikit-learn 為例：`fit()` 學到參數（尾底線屬性如 `coef_`、`intercept_`、`feature_importances_`）、建構子設定的是超參數（如 `DecisionTreeClassifier(max_depth=3)`）
   - 超參數如何影響模型：`max_depth` 太小→欠擬合、太大→過擬合；以訓練集與驗證集分數對照說明
   - 調參流程：訓練集／驗證集／測試集分工、交叉驗證、Grid Search、Random Search、Bayesian Optimization（概念介紹），以及避免資料洩漏、測試集只能看一次
   - 一段可對照 Notebook 的程式碼範例
   - 重點整理與課後練習（至少 3 題，附參考答案或提示）
3. 名詞首次出現時附英文術語。
4. 內容需與 Notebook 的示範一致（同一資料集、同一個模型與超參數名稱）。
5. 講義內以相對連結指向 `模型參數與超參數.ipynb`。

## 4. 實作 Notebook 規格
1. 使用 nbformat v4、`kernelspec` 與 `language_info` 設定為 Python 3（支援 `uv run jupyter` 或既有 `.venv` 執行）。
2. 只使用課堂環境已安裝套件：`numpy`、`pandas`、`scikit-learn`、`matplotlib`、`seaborn`、`mplfonts`（不得要求額外安裝）。
3. 使用 scikit-learn 內建資料集（例如 `load_breast_cancer` 或 `load_wine`），不依賴外部 CSV 或網路；固定 `random_state` 確保可重現。
4. 至少包含以下示範，且每個段落有繁體中文 Markdown 說明：
   - **示範一：模型參數** — 線性迴歸（或 Logistic Regression）`fit()` 後印出 `coef_`、`intercept_` 等學到的參數，說明數量與意義；在同一資料上以不同隨機切分重訓，展示參數會隨訓練資料改變。
   - **示範二：超參數** — 建立 `DecisionTreeClassifier(max_depth=...)`，展示超參數在 `fit()` 前就由人指定；比較不同 `max_depth`（至少 4 種，例如 1、3、5、None）的訓練分數、驗證分數、樹深度與葉節點數，並標示何處欠擬合／過擬合。
   - **示範三：不同演算法的超參數** — 至少示範 KNN 的 `n_neighbors` 或 SVM 的 `C` 其中一項，說明它屬於超參數而非從資料學到的參數。
   - **示範四：調參** — 使用 `GridSearchCV`（搭配交叉驗證）搜尋超參數，印出 `best_params_`、`best_score_`，並在測試集評估一次；說明 `best_estimator_` 的參數是搜尋後重新 fit 學到的。
   - **視覺化** — 至少一張圖（例如不同 `max_depth` 的訓練／驗證分數曲線，或 `n_neighbors` 對分數的影響），圖表需正常顯示中文（使用 `mplfonts` 的 `Noto Sans CJK SC` 並設 `axes.unicode_minus=False`），不得出現方框亂碼。
   - **總結** — Markdown 表格比較模型參數與超參數，並列出本 Notebook 觀察到的重點。
5. 全部 cell 必須實際執行且輸出已保存：程式碼 cell 的 `execution_count` 連續且不為 null、無 `output_type: error`、無 traceback；輸出需包含關鍵結果（分數表、`best_params_` 等）。
6. 不得包含 `%pip install` 或任何需要安裝套件的指令。

## 5. 驗收標準（滿分 100 分，達 90 分以上通過）
| 項目 | 配分 | 通過條件 |
|---|---:|---|
| 講義完整性與正確性 | 25 | 章節齊全、定義正確、比較表完整、調參觀念正確（無資料洩漏等錯誤） |
| 講義可讀性與教學性 | 15 | 繁體中文流暢、適合初學者、有例子與課後練習、名詞附英文 |
| Notebook 程式品質與可重現性 | 20 | 只用既有套件、內建資料集、固定 random_state、結構清楚、無多餘安裝指令 |
| Notebook 實作內容 | 25 | 四個示範與視覺化皆到位，能清楚區分參數與超參數，GridSearchCV 結果正確 |
| Notebook 已執行且無錯誤 | 10 | 所有 code cell 有連續 execution_count、無 error/traceback、輸出具意義 |
| 圖表與中文顯示 | 5 | 圖表正常輸出、中文無亂碼、座標軸與標題清楚 |
| 檔案與連結一致 | 5 | 檔名正確、相對連結有效、講義與 Notebook 內容一致 |
