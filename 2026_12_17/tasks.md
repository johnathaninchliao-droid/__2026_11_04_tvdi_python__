# tasks — 模型參數與超參數講義與實作

## T1 講義 Markdown
- [x] T1-1 建立 `模型參數與超參數.md`，使用繁體中文與清楚標題層級
- [x] T1-2 撰寫學習目標、模型參數定義與常見例子（線性迴歸、決策樹、神經網路）
- [x] T1-3 撰寫超參數定義與常見例子（`max_depth`、`n_neighbors`、`C`、`alpha`、學習率等）
- [x] T1-4 製作模型參數 vs 超參數比較表
- [x] T1-5 說明 scikit-learn 的 `fit()` 學參數與建構子設超參數，附程式碼範例
- [x] T1-6 說明 `max_depth` 對欠擬合／過擬合的影響
- [x] T1-7 說明調參流程（訓練／驗證／測試集、交叉驗證、Grid Search、Random Search、Bayesian Optimization）與注意事項
- [x] T1-8 加入重點整理與至少 3 題課後練習（附答案或提示）
- [x] T1-9 加入指向 `模型參數與超參數.ipynb` 的相對連結

## T2 Notebook 實作
- [x] T2-1 建立 `模型參數與超參數.ipynb`（nbformat v4、Python 3 kernelspec）
- [x] T2-2 載入 scikit-learn 內建資料集並固定 `random_state`，設定繁體中文字型
- [x] T2-3 示範一：線性／邏輯迴歸 `fit()` 後印出 `coef_`、`intercept_`，並展示不同切分會學到不同參數
- [x] T2-4 示範二：`DecisionTreeClassifier(max_depth=...)` 比較至少 4 種深度之訓練／驗證分數、樹深度與葉節點數
- [x] T2-5 示範三：KNN `n_neighbors` 或 SVM `C` 示範超參數
- [x] T2-6 示範四：`GridSearchCV` 搜尋超參數，印出 `best_params_`、`best_score_` 與測試集分數
- [x] T2-7 繪製至少一張訓練／驗證分數曲線圖，中文標籤正常顯示
- [x] T2-8 加入 Markdown 總結表格與重點
- [x] T2-9 以課堂環境實際執行 Notebook 並保存所有輸出，確認無 error

## T3 驗收
- [x] T3-1 檢查交付檔案齊全與命名正確
- [x] T3-2 依 `SPEC.md` 評分表逐項評分
- [x] T3-3 若未達 90 分，提供具體改進指示並要求 opencode 修正（最多 3 輪）
- [x] T3-4 更新所有任務勾選狀態
