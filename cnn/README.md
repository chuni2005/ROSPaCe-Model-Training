# CNN 流程
1. 資料切分與編碼
   - 切分 Train / Val / Test（80% / 10% / 10%，使用分層抽樣）。
   - 輸入特徵：罕見類別歸為 0 (UNK)，其餘轉連續整數 ID，存成 feature_vocab.json。
   - 目標欄位 attack：固定 observe = 0，其餘攻擊編碼為 1, 2, ..., K-1，存成 target_vocab.json。
2. 雙分支前處理（Dataset）
   - 類別：讀取對應的整數 ID 陣列。
3. 建立融合模型
	- 影像分支：CNN（或預訓練 ResNet）→ GlobalAveragePooling 壓成一維向量。
	- 類別分支：各欄位過獨立 nn.Embedding → 加上 Dropout。
	- 輸出層：兩者 Concatenate 串接 → Linear 輸出 K 個類別（不加 Softmax）。
4. 訓練與驗證迴圈
	- 損失函數用 nn.CrossEntropyLoss(weight=類別權重)，優化器用 AdamW。
	- 每個 Epoch 計算驗證集的 Macro F1-Score，創高時儲存 best_model.pth（自動包含 CNN 與 Embedding 權重）。
5. 上線推論（Inference）
	- 載入 best_model.pth 與兩份 vocab.json。
	- 輸出經 Softmax 後，用 argmax 取得具體攻擊類別（或用 1 - P(observe) 判斷是否異常）。