# CTFL v4.0.1 Cheatsheet／考前速查

[教材首頁](README.md) · [章節與 Learning Objectives](index.md) · [官方樣題 A–D](sample-exams/README.md) · [官方課綱 PDF](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf)

**考試：40 題／40 分，26 分及格（65%），標準時間 60 分鐘。** 只剩 5 分鐘：先掃第 4 章的覆蓋分母、第 5 章的估算公式，再做最後的自測。有 15 分鐘：用 7 分鐘重做第 4 章小例、5 分鐘掃易混名詞、3 分鐘做自測。

## 1. Fundamentals of Testing／測試基礎

- **Verification（驗證）**：是否符合指定需求？**Validation（確認）**：是否滿足使用者與其他利害關係人的實際需要？**Testing（測試）** 找缺陷或引出失效；**Debugging（除錯）** 診斷並修正缺陷。
- **Root cause（根本原因）→ Error（人為錯誤）→ Defect（工作產物中的缺陷）→ Failure（執行時可觀察到的失效）**。缺陷不一定會被觸發。
- **Analysis** 決定測什麼（test conditions）；**Design** 決定怎麼測（test cases）；**Implementation** 備妥資料、程序、套件與環境；**Execution** 執行並比對實際和預期結果。**Traceability** 串起測試依據、測案、結果與缺陷，可用於評估覆蓋和變更影響。

| Seven Testing Principles／七項測試原則 | 快記 |
| --- | --- |
| Testing shows the presence, not the absence of defects | 測試能證明有缺陷，無法證明零缺陷。 |
| Exhaustive testing is impossible | 除了極簡情況，無法窮舉；用風險、技術和優先順序取捨。 |
| Early testing saves time and money | 越早發現缺陷，越能減少後續重工。 |
| Defects cluster together | 少數元件常集中大多數缺陷。 |
| Tests wear out | 重複同一批測案較難抓到新缺陷，仍有迴歸價值。 |
| Testing is context dependent | 測試做法取決於情境。 |
| Absence-of-defects fallacy | 即使符合規格，產品仍可能不符合真實需求。 |

## 2. Testing Throughout the SDLC／開發生命週期中的測試

- **Test levels（測試層級）**：Component（單一元件）→ Component Integration（元件介面）→ System（整個系統）→ System Integration（與其他系統或外部服務的介面）→ Acceptance（業務需求與上線準備度）。**Test types（測試類型）** 如 Functional／Non-functional、Black-box／White-box，可以跨層級使用。
- **Confirmation Testing（確認測試）**：原缺陷修好了嗎？**Regression Testing（迴歸測試）**：變更是否造成不良副作用？**Maintenance Testing（維護測試）** 常由修改、環境遷移或退役觸發；用 Impact Analysis 判斷受影響範圍。
- **Shift Left（左移）**：把回饋提前，例如提早審查需求或做靜態分析，後期測試仍有其用途。**TDD** 從程式碼測試出發；**ATDD** 從共同定義的驗收測試出發；**BDD** 用利害關係人可理解的行為情境描述預期結果（常用 Given/When/Then）。

## 3. Static Testing／靜態測試

- **Static Testing** 不執行測試物件，透過 Review 或 Static Analysis 可直接找出缺陷；**Dynamic Testing** 執行軟體以觀察失效。需求歧義可在審查發現，執行時的效能問題可用動態測試量測。
- **Review 流程**：規劃 → 啟動 → 個別審查 → 溝通與分析 → 修正與報告。發現的 **anomaly（異常）** 需先分析，才知道是否為缺陷。
- **Review 類型**：Informal Review 無須遵循明確流程；Walkthrough 由作者帶領，個別審查可省略；Technical Review 由具技術資格的審查者參與、Moderator 主持；Inspection 最正式、收集指標，作者不能兼任 Review Leader 或 Scribe。**Review Leader** 負總責；**Moderator** 負責讓會議有效進行；**Scribe** 記錄發現與決議。

## 4. Test Analysis and Design／測試分析與設計

**覆蓋率 = 已覆蓋的不同項目數 ÷ 全部覆蓋項目數 × 100%。** 先辨認題目指定的分母，再數項目；同一項目測兩次只算一次。

| 技術 | 覆蓋項目與解題提示 |
| --- | --- |
| **Equivalence Partitioning（EP，等價類別劃分）** · FL-4.2.1 K3 | 每個有效、無效分區至少一次。多組分區的 Each Choice 要覆蓋每組的每個分區，不要求測遍組合。 |
| **Boundary Value Analysis（BVA，邊界值分析）** · FL-4.2.2 K3 | 只適用於有順序的分區。2-value：每個邊界值及相鄰分區中最近的值；3-value：每個邊界值及它兩側的鄰值。把各邊界的結果合併去重。 |
| **Decision Table Testing（決策表測試）** · FL-4.2.3 K3 | 分母是決策表中的可行規則（欄）。`–` 表示該條件不影響結果；不可行的組合不列入分母。 |
| **State Transition Testing（狀態轉移測試）** · FL-4.2.4 K3 | 依題目數「狀態」、「有效轉移」或「有效＋無效轉移」。全轉移覆蓋須嘗試無效轉移，通常每個測案只嘗試一個，以免缺陷互相遮蔽。 |
| **Statement／Branch Coverage（敘述／分支覆蓋）** | 分母分別是可執行敘述／控制流程中的分支（含有條件與無條件）。100% Branch ⇒ 100% Statement；反向不成立，也不代表涵蓋所有路徑。 |

**黑箱小例：**

- **EP／BVA**：規格接受整數 `1–100`。EP 有 `≤0`、`1–100`、`≥101` 三區，可測 `0, 50, 101`。2-value BVA：`0, 1, 100, 101`；3-value BVA：`-1, 0, 1, 2, 99, 100, 101, 102`。
- **Decision Table**：只有會員且滿額才免運。完整表有 4 個可行規則；若合併兩個非會員規則（滿額與否不影響結果），簡化表有 3 欄。作答以題目指定的表為準。
- **State Transition**：未登入可登入，已登入可登出。從未登入開始，只做「登入」已走訪 2/2 個狀態，但只覆蓋 1/2 條有效轉移；再做「登出」才有 100% 有效轉移覆蓋。若要測「未登入時登出」這個無效轉移，需另從未登入狀態嘗試。

**經驗型與協作型：** Error Guessing 靠以往缺陷與經驗；Exploratory Testing 同步學習、設計、執行與評估（可用 charter 定方向）；Checklist-Based Testing 依檢查表的項目測。**User Story 的 3 Cs**：Card、Conversation、Confirmation。**Acceptance Criteria（驗收準則）** 定義故事的通過條件；**ATDD（FL-4.5.3 K3）** 由業務、開發、測試共同在實作前寫驗收測案。例如「折扣前小計滿 500 元免運」：購物車已有商品（前置），小計 500 元後結帳（輸入／動作），運費為 0（預期）；再測 499 元應收運費。規則沒交代費率時，先記為待確認，不自訂金額。

## 5. Managing the Test Activities／管理測試活動

| 易混考點 | 快記 |
| --- | --- |
| **Entry／Exit Criteria** | 開始需要什麼？何時可宣告完成？分別例如環境可用、指定覆蓋目標已達。 |
| **估算（FL-5.1.4 K3）** | Ratio 用歷史比例；Extrapolation 用本專案資料；Wideband Delphi 由專家獨立估算、討論再估（Planning Poker 是變體）；Three-point：`E = (a + 4m + b) / 6`、`SD = (b − a) / 6`，a／m／b 是樂觀／最可能／悲觀。例：`2, 5, 14` ⇒ `6 ± 2` 人時。 |
| **排序（FL-5.1.5 K3）** | Risk-based 先測最高風險；Requirements-based 先測最重要需求；Coverage-based 先測覆蓋最多的案例，若題目指定 Additional Coverage，每輪重算「尚未覆蓋」的新增量。依賴是硬限制：被依賴的低優先測案仍須先跑。 |
| **Project Risk／Product Risk** | 專案風險威脅時程、資源或交付；產品風險威脅產品品質，例如結帳金額算錯。風險等級由 Likelihood（可能性）和 Impact（影響）決定；量化時可用 `可能性 × 影響`。 |
| **Monitoring／Control／Completion** | Monitoring 量測並比對計畫；Control 做調整；Completion 做總結、保留 testware 並記錄經驗。進行中看 Progress Report；階段或專案結束看 Completion Report。 |
| **Configuration／Defect Management** | 組態管理用版本與基線支援重現。缺陷報告（FL-5.5.1 K3）含摘要、環境／版本、重現步驟與資料、預期／實際結果及佐證；**Severity** 是影響程度，**Priority** 是修正優先順序。 |

**Test Pyramid**：底層通常是大量、小而快且隔離性高的測試；上層較少、範圍較大。**Testing Quadrants**：Q1 技術面／支援團隊（元件測試）；Q2 業務面／支援團隊（功能、故事測試）；Q3 業務面／評估產品（探索、可用性、驗收測試）；Q4 技術面／評估產品（效能、負載、安全性測試）。

## 6. Test Tools／測試工具

- 依需求選工具：管理工具追蹤測試與缺陷；靜態分析工具檢查工作產物；執行與覆蓋工具跑測試、量覆蓋；CI/CD 工具將測試納入交付流程。
- **Automation 的效益**：減少重複手工作業、提高一致性、加快回饋。**風險**：低估導入與維護成本、過度依賴工具、工具不相容或無法持續支援。能自動重跑不代表測案設計就正確。

## 60-Second Recall／最後一分鐘自測

1. 重測原本的失敗案例通過，還要驗證這次改動有沒有弄壞別處。這兩個動作分別是哪種測試？
2. 一份簡化後的決策表有 5 欄，其中 1 欄不可行，已測到 3 個不同的可行欄。覆蓋率是多少？
3. A、B、C 分別覆蓋 `{1, 2, 3}`、`{1, 2}`、`{4}`。沒有依賴時，按 Additional Coverage 要怎麼排序？

<details>
<summary>查看答案</summary>

1. Confirmation Testing；Regression Testing。
2. `3 ÷ (5 − 1) = 75%`。
3. A → C → B。A 先覆蓋三項；C 新增一項，B 沒有新增覆蓋。

</details>
