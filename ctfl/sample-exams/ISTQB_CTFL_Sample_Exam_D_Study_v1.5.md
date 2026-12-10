# CTFL Set D（v1.5）逐題解析

來源：ISTQB® 官方[題本](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf)與[解答](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf)。題目與選項保留英文，詳解為繁體中文機器翻譯；需要看圖的題目附有原始題本的 PDF 頁碼連結。

## 第 1 題（1 Point）

原始題本：[p. 6](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=6)

### 題目

Which of the following is a typical test objective?

### 選項

- **A. Finding and fixing defects in the test object**
- **B. Maintaining effective communications with developers**
- **C. Validating that legal requirements have been met**
- **D. Building confidence in the quality of the test object**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-1.1.1` · 原始解答：[p. 7](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=7)

- **a)** 不正確。發現和修復測試對象的缺陷不是典型的測試目標，因為雖然識別缺陷是測試的目標，但修復缺陷不是測試活動
- **b)** 不正確。保持與開發者的有效溝通並不是一個典型的測試目標，儘管這有助於實現其他測試目標，例如向利害關係人提供使其能夠作出知情決定的資訊。 這不是進行測試的主要原因
- **c)** 不正確。驗證法律要求是否得到滿足並不是一個典型的測試目標，因為 validation 負責檢查該系統是否滿足使用者和其他利益相關者在其業務環境中的需要。 檢查是否符合法律要求是 verification 的一種形式
- **d)** 正確。透過執行透過的測試，實現對測試對象品質的信心

## 第 2 題（1 Point）

原始題本：[p. 6](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=6)

### 題目

A designer documents a design for a user interface that does not suitably address disabled users because the designer is tired. The programmer implements the user interface in line with the design but as they are working under severe time pressure, they do not include suitable exception handling in their program code for bonus calculations. When the operational system is used, complaints are made by some disabled users about the interface and the company is subsequently fined by the relevant regulatory authority. No one notices that bonus calculations are sometimes incorrect.

Which of the following statements is CORRECT?

### 選項

- **A. The miscalculation of bonuses is a defect that occasionally occurs**
- **B. The fine received for failing to address some disabled users is a failure**
- **C. The programmer working under severe time pressure is a root cause**
- **D. The design of the user interface includes a designer error**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-1.2.3` · 原始解答：[p. 7](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=7)、[p. 8](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=8)

- **a)** 不正確。獎金的誤算是系統失誤，不是缺陷
- **b)** 不正確。系統不適當地支援殘疾使用者是失敗，最終導致罰款，但罰款本身並非失敗(似乎是管理制度的正確運作)
- **c)** 正確。錯誤由程式設計師出錯，這個錯誤是由他們在嚴重時間壓力下工作造成的，這是後來缺陷的根本原因。
- **d)** 不正確。使用者介面設計不善，無法適當解決被禁用使用者，是設計師出錯造成的設計缺陷。 因此，使用者介面的設計包括設計缺陷而不是設計師出錯

## 第 3 題（1 Point）

原始題本：[p. 6](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=6)

### 題目

Test conditions are being used by testers to generate test cases and execute tests. Even though the test conditions remain the same, the test cases are varied each time. Which of the following ‘principles of testing’ is being addressed through the variation of test cases?

### 選項

- **A. Tests wear out**
- **B. Absence-of-defects fallacy**
- **C. Early testing saves time and money**
- **D. Defects cluster together**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-1.3.1` · 原始解答：[p. 8](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=8)、[p. 9](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=9)

- **a)** 正確。`測試失效 ' 原則涉及的觀點是，對未更改程式碼重複相同的測試不大可能發現新的缺陷，因此修改測試可能是必不可少的。 透過每次利用測試條件產生新的測試，測試將不完全相同，並降低測試被淘汰的風險
- **b)** 不正確。`缺陷缺失 ' 原則涉及確保使用者的需求得到滿足，即使進行了大量測試，也不存在缺陷(即 validation 也是必要的)。 利用試驗條件產生測試案例和執行試驗沒有直接解決這一關切
- **c)** 不正確。" 早期測試節省了時間和金錢 " 原則涉及及早確定缺陷，以防止衍生工作產品隨後出現缺陷，從而降低成本和失敗的可能性。 這通常透過儘早開始測試(靜態和動態)來解決，但是沒有透過使用測試條件生成測試案例並進行測試來解決。
- **d)** 不正確。`共同缺陷 ' 原則涉及系統缺陷的分佈，通常遵循Pareto分佈。 使用測試條件生成測試案例和執行測試並不能解決這一關切，這一問題通常透過基於風險的測試來解決

## 第 4 題（1 Point）

原始題本：[p. 7](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=7)

### 題目

Given the following test tasks:

1. Derive test cases from test conditions
2. Identify reusable testware
3. Organize test cases into test procedures
4. Evaluate the test basis and the test object

And the following test activities:

- **A.** Test analysis
- **B.** Test design
- **C.** Test implementation
- **D.** Test completion

Which of the following BEST matches the tasks with the activities?

### 選項

- **A. 1B, 2A, 3D, 4C**
- **B. 1B, 2D, 3C, 4A**
- **C. 1C, 2A, 3B, 4D**
- **D. 1C, 2D, 3A, 4B**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-1.4.1` · 原始解答：[p. 9](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=9)、[p. 10](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=10)

考慮到所列各項試驗活動及其任務: A. 試驗分析 -- -- 為了確定需要試驗的特徵，對試驗基礎進行分析並界定為試驗條件，然後與相關風險一起確定優先次序。 在本次測試分析中，測試基礎的缺陷一般被發現，測試對象的可測試性也可能被評估。 (任務4) B. 測試設計 - 利用測試條件建立測試案例和其他必要的 testware,例如 exploratory testing 的測試資料要求和測試章程。 (任務1) C. 測試實施 - 測試程式，如人工和自動化測試指令碼，由測試案例建立，可被組裝為測試套件。 測試程式按優先順序排列，並按測試執行時間表安排。 (任務3) D. 測試完成 - 專案里程碑上的情況，如釋出，迭代結束或測試層級結束等。  Testware 被確定並存檔或交給適當的團隊再利用，測試環境被關閉，測試活動被分析，以吸取教訓並改進未來。 (任務2)

因此:

- **a)** 不正確。
- **b)** 正確。校對對手是:1B,2D,3C,4A
- **c)** 不正確。
- **d)** 不正確。

## 第 5 題（1 Point）

原始題本：[p. 7](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=7)

### 題目

Given the following testware:

- **i.** Test completion report
- **ii.** Data held in a database used for test inputs and expected results
- **iii.** The list of elements needed to build the test environment
- **iv.** Documented sequences of test cases in execution order
- **v.** Test cases

Which of the following BEST shows the testware produced as a result of performing test implementation?

### 選項

- **A. ii, iv**
- **B. iii, v**
- **C. i, ii, v**
- **D. i, iii, iv**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-1.4.3` · 原始解答：[p. 10](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=10)、[p. 11](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=11)

考慮到所列每一 testware 及其產生的試驗活性:

- **i.** 測試完成報告是測試完成的產出
- **ii.** 輸入資料庫中的資料，預期結果為測試資料----測試執行的產出
- **iii.** 建設試驗環境所需元素列表為試驗環境要求-試驗設計產出。
- **iv.** 按執行順序記錄的測試案例序列是測試程式 - 測試執行的產出
- **v.** 測試案例 - 測試設計的輸出

測試執行產生以下產出:測試程式(四),自動化測試指令碼，測試套件，測試資料(二),測試執行時間表，以及測試環境元素如stubs,驅動程式，模擬器，和服務虛擬化。

因此:

- **a)** 正確。清單上的二和四項是執行試驗的結果
- **b)** 不正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 6 題（1 Point）

原始題本：[p. 7](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=7)

### 題目

Which of the following is MOST likely to describe a task performed by someone in a test management role?

### 選項

- **A. Evaluate the test basis and the test object**
- **B. Define test environment requirements**
- **C. Assess testability of the test object**
- **D. Create the test completion report**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-1.4.5` · 原始解答：[p. 11](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=11)、[p. 12](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=12)

- **a)** 不正確。測試角色主要負責測試的技術與工程方面，如測試分析，測試設計，測試實施，以及測試執行等。 評價缺陷的測試基礎和測試對象的可測試性是作為測試分析的一部分所完成的任務，因此很可能是測試角色所完成的任務。
- **b)** 不正確。測試角色主要負責測試的技術與工程方面，如測試分析，測試設計，測試實施，以及測試執行等。 確定測試環境要求是作為測試設計的一部分所完成的任務，因此很可能是測試角色所完成的任務。
- **c)** 不正確。測試角色主要負責測試的技術與工程方面，如測試分析，測試設計，測試實施，以及測試執行等。 評估測試對象的可測試性是作為測試分析的一部分完成的任務，因此很可能是測試角色完成的任務。
- **d)** 正確。測試管理作用主要涉及與測試規劃、測試監測和測試控制以及測試完成有關的活動。 因此，製作測試完成報告是測試完成後的主要產出，很可能是測試管理角色完成的任務。

## 第 7 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=8)

### 題目

Which of the following is an advantage of the whole team approach?

### 選項

- **A. Improved communication between team members**
- **B. Decreased individual accountability for quality**
- **C. Faster deployment of deliverables to the end users**
- **D. Reduced collaboration with external business users**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-1.5.2` · 原始解答：[p. 12](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=12)、[p. 13](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=13)

- **a)** 正確。整個團隊辦法促進團隊成員之間強有力的溝通與合作
- **b)** 不正確。雖然整個團隊方法優先注重品質的集體問責制，但每個團隊成員仍同樣對品質負責
- **c)** 不正確。整個團隊的方法是關於團隊如何合作，目的是提高交付品質，但不一定導致更快地部署到終端使用者。
- **d)** 不正確。在使用整個團隊方法時，測試者會與企業代表合作建立驗收測試。 沒有建議認為這一辦法會減少與外部商業使用者的協作

## 第 8 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=8)

### 題目

Given the following benefits and drawbacks of the independence of testing:

- **i.** The testers work in a different location from the developers
- **ii.** Testers question the assumptions programmers make while writing code
- **iii.** A confrontational dynamic has been established between testers and developers
- **iv.** Developers have convinced themselves that testers are mostly accountable for quality
- **v.** Testers have different biases than those held by the developers

Which are MOST likely to be considered benefits?

### 選項

- **A. i, iv**
- **B. ii, v**
- **C. i, iii, iv**
- **D. ii, iii, v**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-1.5.3` · 原始解答：[p. 13](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=13)、[p. 14](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=14)

考慮到所列各項測試獨立性的利弊:

- **i.** 理想的情況是，我們希望測試者與開發者之間的密切合作，這種協作不會因孤立而增加。 因此，這是一個缺點
- **ii.** 測試者和開發者的背景、技術觀點和潛在偏見各不相同，使測試者能夠有效地質疑利益攸關方在系統規格和實施過程中所作的假設。 因此，這是一個優勢
- **iii.** 測試獨立性的主要缺點是測試者可能從開發團隊中被隔離出，導致溝通問題，缺乏協作，以及潛在的對抗關係，測試者被指責為釋出過程中的拖延和瓶頸。 因此，這是一個缺點
- **iv.** 測試獨立性的缺點之一是測試者可能會被隔離出開發團隊，導致開發者對品質感到不太負責。 因此，這是一個缺點
- **v.** 測試獨立的主要好處是，與開發人員相比，測試人員更有可能發現不同型別的故障和缺陷，因為他們的背景、技術觀點和潛在的偏見，包括認知偏差。

因此:

- **a)** 不正確。
- **b)** 正確。顯示好處的列表條目為 ii和 v
- **c)** 不正確。
- **d)** 不正確。

## 第 9 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=8)

### 題目

Which of the following is a good testing practice that applies to all software development lifecycles?

### 選項

- **A. Each test level has specific and distinct test objectives**
- **B. Test implementation and execution for a given test level should start during the corresponding development phase**
- **C. Testers should start test design as soon as drafts of the relevant work products become available**
- **D. Every dynamic testing activity has a corresponding static testing activity**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-2.1.2` · 原始解答：[p. 14](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=14)

- **a)** 正確。每個測試級別都有具體而獨特的測試目標，因為測試對象的不同形式(例如單一元件和完整的系統)在每個測試級別上進行測試，而重疊的測試目標會導致不必要的重複。
- **b)** 不正確。特定測試層級的測試分析和測試設計應當在相應的開發階段開始，以方便早期測試(例如，接受測試分析和測試設計應當在需求分析期間開始). 測試執行一般在稍後開始，測試執行在測試階段開始
- **c)** 不正確。特定測試層級的測試設計應在相應的開發階段開始，以方便早期測試，然而測試設計(如測試案例生成)需要基於商定的測試基礎，而不是早期的草案，否則可能會浪費大量測試努力，為日後修改的設計建立測試案例。
- **d)** 不正確。品質控制適用於所有開發活動，即每個軟體開發活動都有相應的測試活動。 然而，同樣的對稱並不適用於動態測試和靜態測試。 有些靜態測試活動(如靜態分析)沒有明顯對應的動態測試活動。

## 第 10 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=8)

### 題目

Which of the following is an example of a test-first approach to development?

### 選項

- **A. Behavior-Driven Development**
- **B. Test Level Driven Development**
- **C. Function-Driven Development**
- **D. Performance-Driven Development**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-2.1.3` · 原始解答：[p. 14](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=14)、[p. 15](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=15)

- **a)** 正確。行為驅動發展(C BDD )是試驗第一發展方法的著名例子。
- **b)** 不正確。測試層級驅動開發不是測試第一發展方法的正確例子
- **c)** 不正確。D. 發展並不是首先試驗發展辦法的正確例子
- **d)** 不正確。以業績驅動的發展並不是首先試驗發展辦法的正確例子

## 第 11 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=9)

### 題目

Which of the following is MOST likely to be a challenge encountered when implementing DevOps?

### 選項

- **A. Making sure that non-functional quality characteristics are not overlooked**
- **B. Managing continuously changing test environments**
- **C. The need for more manual testers with suitable experience**
- **D. Setting up the test automation as part of the delivery pipeline**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-2.1.4` · 原始解答：[p. 15](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=15)、[p. 16](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=16)

- **a)** 不正確。DevOps 一般提高不起作用的品質特性的能見度，例如效能和可靠性。
- **b)** 不正確。DevOps 中使用的連續整合/連續提供( CI/CD )等自動化流程為穩定的測試環境提供方便。
- **c)** 不正確。DevOps 中使用的 CI/CD 等自動化程式一般會減少人工測試的需要。
- **d)** 正確。DevOps 的實施可帶來若干風險和挑戰，包括需要界定和建立交付管道，引進和維護 CI/CD 工具，以及建立和維護測試自動化

## 第 12 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=9)

### 題目

Which of the following BEST describes retrospectives?

### 選項

- **A. Retrospectives allow team members to identify other team members who did not fully contribute to achieving quality as required by the whole team approach**
- **B. Retrospectives give testers an opportunity to identify activities that were successful so that these are retained when potential improvements are made in the future**
- **C. Retrospectives are where agile team members are allowed to voice their concerns about management and customers in a blameless environment**
- **D. Retrospectives give agile team members a forum where they focus on discussing the plan and technical decisions for the next iteration**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-2.1.6` · 原始解答：[p. 16](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=16)、[p. 17](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=17)

- **a)** 不正確。追溯經驗的好處包括團隊聯絡和學習分享問題，以及透過審查和改進工作做法改善開發者和測試者之間的協作。 指出一個小組成員可能認為沒有按照整個小組辦法的要求為實現品質作出充分貢獻的個人，無助於小組的團結與合作
- **b)** 正確。在回顧期間，小組討論了專案哪些方面是成功的，應當保留，以及可以改進的領域，以及如何加以改進。
- **c)** 不正確。追溯評估的好處在於透過改程序序提高效力和效率;它們不是放任和批評管理層和客戶的機會。 此外，測試結果通常記錄在測試完成報告中，因此會議中的任何內容都可以由其他利益攸關方閱讀。
- **d)** 不正確。回顧是通常在迭代結束時舉行的會議，小組成員將集中討論當前迭代中出現的與品質有關的問題。 它們不用於為下一次迭代作出計劃或技術決定;這將在下一次迭代開始時的迭代規劃會議上進行。

## 第 13 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=9)

### 題目

Which of the following tests is MOST likely to be performed as part of functional testing?

### 選項

- **A. The test checks that the sort function puts the elements of the list or array in ascending order**
- **B. The test checks whether the sort function completes sorting within one second of starting**
- **C. The test checks how easily the sort function can be changed from sorting ascending to sorting descending**
- **D. The test checks that the sort function still functions correctly when moved from a 32-bit to a 64-bit architecture**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-2.2.2` · 原始解答：[p. 17](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=17)、[p. 18](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=18)

- **a)** 正確。檢查排序函式將列表或陣列的元素按上升順序排列，是評估排序函式的功能正確性，這是功能測試的一部分
- **b)** 不正確。評估排序功能是否符合在一秒內完成的非功能要求，是測試其效能效率的一部分，這是非功能測試的一部分
- **c)** 不正確。評估排序函式從分級到分級的易用性是測試其可移動性，一種非功能可維護性測試形式，它是非功能測試的一部分
- **d)** 不正確。評估排序函式在從32位移到64位架構時仍然正確執行，是測試其可移植性測試的一種形式，它是非功能測試的一部分

## 第 14 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=9)

### 題目

Which of the following is MOST likely to be a trigger that leads to maintenance testing of a currency exchange system?

### 選項

- **A. The developers reported that changing the currency exchange system was difficult and the testers decided to check if this was true**
- **B. The refund option of the currency exchange system was removed as it did not always repay the correct amount to customers**
- **C. The agile team has started developing a user story that adds a new customer loyalty feature to the currency exchange system**
- **D. The language support option of the currency exchange system was used to enable both English and local language currency transactions**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-2.3.1` · 原始解答：[p. 18](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=18)、[p. 19](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=19)

- **a)** 不正確。假設測試者可以檢查貨幣兌換系統的易變性，那麼透過可維持性測試而不是維護測試來實現，所以這不是維護測試的觸發器。
- **b)** 正確。系統修改(如固定或增強)是啟動維護測試的例子。 取消貨幣兌換系統的退款選擇是導致維修測試的固定辦法
- **c)** 不正確。如果敏捷團隊已經開始開發一個使用者故事，在貨幣兌換系統上新增新的客戶忠誠特性，那麼這將導致他們測試新的特性，然後他們將表演 regression testing. 在這種情況下不需要進行維修測試
- **d)** 不正確。重新配置貨幣兌換系統以支援當地語言和英語貨幣交易，不是系統修改，改變操作環境，也不是系統退休，這是維護測試的三個觸發點。

## 第 15 題（1 Point）

原始題本：[p. 10](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=10)

### 題目

Which of the following CANNOT be examined by static testing?

### 選項

- **A. Contract**
- **B. Test plan**
- **C. Encrypted code**
- **D. Test charter**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-3.1.1` · 原始解答：[p. 19](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=19)

- **a)** 不正確。大多數工作產品可以使用某種形式的靜態測試進行檢驗，合同必須由人類解釋，因此可以審查，這是一種靜態測試的形式。
- **b)** 不正確。大多數工作產品可以使用某種形式的靜態測試進行檢驗，測試計劃必須由人類來解釋，因此可以審查，這是一種靜態測試形式。
- **c)** 正確。大多數工作產品可以使用某種形式的靜態測試來檢查;然而，它不適合工作產品過於複雜，難以被人類解釋，不應被工具分析，加密程式碼對於人類來說過於複雜，如果被正確加密，大多數工具都無法分析。
- **d)** 不正確。大部分工作產品可以使用某種形式的靜態測試來檢查，測試章程必須由人類來解釋，因此可以審查，這是靜態測試的一種形式。

## 第 16 題（1 Point）

原始題本：[p. 10](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=10)

### 題目

Which of the following statements about the value of static testing is CORRECT?

### 選項

- **A. The defect types found by static testing are different from the defect types that can be found by dynamic testing**
- **B. Dynamic testing can detect the defect types that can be found by static testing plus some additional defect types**
- **C. Dynamic testing can identify some of the defects that can be found by static testing but not all of them**
- **D. Static testing can identify the defect types that can be found by dynamic testing as well as some extra defect types**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-3.1.2` · 原始解答：[p. 19](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=19)、[p. 20](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=20)

某些缺陷型別只能透過靜態測試來檢測出，如無法到達的程式碼，設計模式沒有如願以償，以及無法執行的工作產品存在缺陷等。 一些既可以透過靜態測試又可以透過動態測試找到的缺陷型別，例如程式設計缺陷可以在程式碼審查中被審查者觀察到，並且在動態測試中導致可觀察到的失敗。 而一些缺陷型別只能透過動態測試來檢測出，例如效能問題或記憶體問題只有在執行程式碼或系統時才能被觀察到。

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 正確。
- **d)** 不正確。

## 第 17 題（1 Point）

原始題本：[p. 10](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=10)

### 題目

Given the following descriptions of review activities:

1. Detected anomalies are deliberated upon, and determinations are reached regarding their status, ownership, and any further steps needed
2. Defects are recorded, and any needed updates are addressed prior to the acceptance of the work product
3. Reviewers employ techniques to come up with suggestions and questions about the work product and to spot anomalies
4. The objective of the review and its schedule are established to ensure a focused and efficient review
5. Participants are provided with access to the item being reviewed

Which of the following is the CORRECT sequence in the review process of the activities that correspond to the descriptions?

### 選項

- **A. 4–3–5–2–1**
- **B. 4–5–3–1–2**
- **C. 5–4–1–3–2**
- **D. 5–4–3–2–1**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-3.2.2` · 原始解答：[p. 20](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=20)、[p. 21](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=21)

所列五項說明和相應的審查程式活動是:

- **1.** 這描述了 " 交流和分析 " 活動的一部分
- **2.** 這描述了 " 固定和報告 " 活動的一部分
- **3.** 這描述了 " 個人審查 " 活動的一部分
- **4.** 這描述了 " 規劃 " 活動的一部分
- **5.** 這描述了 " 審查啟動 " 活動的一部分

大綱中概述的ISO/IEC 20246的通用審查程式包括了這一邏輯順序的下列活動:

- **項目：** 規劃(4)
- **項目：** 審查啟動(5)
- **項目：** 個別審查(3)
- **項目：** 交流和分析(1)
- **項目：** 修復和報告(2)

因此:

- **a)** 不正確。
- **b)** 正確。正確的活動順序是:4–5–3–1–2
- **c)** 不正確。
- **d)** 不正確。

## 第 18 題（1 Point）

原始題本：[p. 11](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=11)

### 題目

Which participant in the review process is responsible for ensuring that the review meetings run effectively and that everyone at the meetings can voice their opinions freely?

### 選項

- **A. Manager**
- **B. Moderator**
- **C. Chairperson**
- **D. Review Leader**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-3.2.3` · 原始解答：[p. 21](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=21)

- **a)** 不正確。管理人員負責決定需要審查哪些事項，併為審查分配工作人員和時間等資源。
- **b)** 正確。主持人(或主持人)負責確保審查會議的有效運作，包括管理時間，調解討論，並創造一個人人都能自由發表意見的安全環境。
- **c)** 不正確。主席不是公認的審查角色
- **d)** 不正確。審查負責人負責監督審查過程，例如挑選審查小組成員，安排審查會議，並確保審查順利完成

## 第 19 題（1 Point）

原始題本：[p. 11](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=11)

### 題目

You perform system testing of an e-commerce web application and are provided with the following requirement:

> REQ 05-017. If the total cost of purchases exceeds \$100, the customer gets a 5% discount on subsequent purchases. Otherwise, the customer does not receive a discount.

Which test techniques will be MOST helpful in designing test cases based on this requirement?

### 選項

- **A. White-box test techniques**
- **B. Black-box test techniques**
- **C. Experience-based test techniques**
- **D. Risk-based test techniques**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-4.1.1` · 原始解答：[p. 21](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=21)、[p. 22](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=22)

- **a)** 不正確。文件沒有提及被測試對象的內部結構，而是指定了被測試對象所期望的行為。 因此，白盒測試技術無助於設計測試案例
- **b)** 正確。文件是規定測試對象所期望的行為的要求。 因此，在這種情況下最合適的測試技術是黑盒測試技術(例如 Boundary Value Analysis 或 Decision Table 測試).
- **c)** 不正確。雖然基於經驗的測試技術可以用來設計基於此文件的測試案例，但黑盒測試技術將更合適。 檔案描述了精確的商業規則，此外"超額100美元"等措辭暗示存在重要的 equivalence partition 邊界，應當使用 Boundary Value Analysis 等黑盒測試技術進行測試。
- **d)** 不正確。基於風險的測試技術不是公認的測試技術型別

## 第 20 題（1 Point）

原始題本：[p. 12](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=12)

### 題目

The system for selling cinema tickets calculates the discount type based on the client’s birth year (BY) and on the current year (CY) as follows:

Let D be the difference between CY and BY, that is, D = CY – BY

- If D < 0 then print the error message “birth year cannot be greater than current year”
- If 0 ≤ D < 18 then apply the student discount
- If 18 ≤ D < 65 then apply no discount
- If D ≥ 65 then apply the pensioner discount

Your test suite already contains two test cases:

- BY = 1990, CY = 2020, expected result: no discount
- BY = 2030, CY = 2029, expected result: print the error message

Which of the following test data sets should be added to achieve full valid equivalence partitioning coverage for the discount type?

### 選項

- **A. BY = 2001, CY = 2065**
- **B. BY = 1900, CY = 1965**
- **C. BY = 1965, CY = 1900**
- **D. BY = 2011, CY = 2029**
- **E. BY = 2000, CY = 2000**

Select TWO options.

### 答案詳解

**正確答案：B, E** · Learning Objective：`FL-4.2.1` · 原始解答：[p. 22](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=22)

有兩個 equivalence partitions 尚未包括在內，相當於“學生折扣”和“養卹金領取者折扣”。

- **a)** 不正確。CY – By = 64,因此這些投入對應已經覆蓋的"無折扣"分割槽。
- **b)** 正確。CY = 65,因此這些投入相當於尚未涵蓋的分割槽(“養卹金領取者折扣”)
- **c)** 不正確。CY – By = – 65,因此這些輸入與已經覆蓋的"錯誤資訊"分割槽對應。
- **d)** 不正確。CY – By = 18,因此這些投入對應已經覆蓋的"不折扣"分割槽。
- **e)** 正確。CY – By = 0,因此這些輸入對應尚未覆蓋的分割槽 ("學生折扣")

## 第 21 題（1 Point）

原始題本：[p. 12](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=12)

### 題目

You are testing a temperature control system for a horticultural cold storage facility. The system receives the temperature (in full degrees Celsius) as the input. If the temperature is between 0 and 2 degrees inclusive, the system displays the message “temperature OK”. For lower temperatures, the system displays the message "temperature too low" and for higher temperatures it displays the message “temperature too high”.

Using two-value boundary value analysis, which of the following sets of test inputs provides the highest level of boundary value coverage?

### 選項

- **A. –1, 3**
- **B. 0, 2**
- **C. –1, 0, 2, 3**
- **D. –2, 0, 2, 4**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-4.2.2` · 原始解答：[p. 22](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=22)、[p. 23](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=23)

有三種等同分割槽:{.,-2,-1},{0, 1, 2},{3, 4,.} 對於2-值的BVA,所有等價類別的所有邊界值必須覆蓋。 邊界值為-1( " 溫度過低 " 分割槽)、0、2( " 溫度確定 " 分割槽)和3( " 溫度過高 " 分割槽)。

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 正確。正確的選項是:
- **d)** 不正確。

## 第 22 題（1 Point）

原始題本：[p. 13](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=13)

### 題目

You are designing test cases based on the following decision table.

| Condition / result | R1 | R2 | R3 | R4 | R5 | R6 | R7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C1: Age | 0-18 | 19-65 | 19-65 | >65 | 0-18 | 19-65 | >65 |
| C2: Experience | - | 0-4 | >4 | - | - | - | - |
| C3: Registered? | NO | NO | NO | NO | YES | YES | YES |
| Category | A | A | B | B | B | D | C |

So far you have designed the following test cases:

- TC1: 19-year-old, unregistered man with no experience; expected result: category A
- TC2: 65-year-old, unregistered woman with 5 years of experience; expected result: category B
- TC3: 66-year-old, registered man with no experience; expected result: category C
- TC4: 65-year-old, registered woman with 4 years of experience; expected result: category D

Which of the following test cases, when added to the existing set of test cases, will increase the decision table coverage?

### 選項

- **A. 66-year-old, unregistered man with no experience; expected result: category B**
- **B. 55-year-old, unregistered woman with 2 years of experience; expected result: category A**
- **C. 19-year-old, registered woman with 5 years of experience; expected result: category D**
- **D. No additional test case can increase the already achieved decision table coverage**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-4.2.3` · 原始解答：[p. 23](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=23)、[p. 24](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=24)

測試案例TC1,TC2,TC3和TC4分別涵蓋了 decision table 規則R2,R3,R7和R6.

- **a)** 正確。" 66歲 "、 " 未登記 " 和 " 無經驗 " 的條件與規則R4相匹配，而現行測試案例沒有涵蓋該規則，因此，在新增這一測試案例之後, decision table 的覆蓋範圍將增加。
- **b)** 不正確。" 55歲 "、 " 未登記 " 和 " 兩年經驗 " 的條件與第1培訓規則R2相符。 所以，加上這個測試例 不會增加覆蓋範圍
- **c)** 不正確。" 19歲 "、 " 登記 " 和 " 5年經驗 " 的條件與第四次培訓規則R6相符。 所以，加上這個測試例 不會增加覆蓋範圍
- **d)** 不正確。現有測試案例只涵蓋決定表7欄中的4個。 可透過增加覆蓋尚未發現的列，即R1、R4和R5的試驗病例來擴大覆蓋範圍。

## 第 23 題（1 Point）

原始題本：[p. 14](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=14)

### 題目

You are applying state transition testing to the hotel room reservation system modeled by the following state transition table, with 4 states and 5 different events:

| State | Available | NotAvailable | ChangeRoom | Cancel | Pay |
| --- | --- | --- | --- | --- | --- |
| S1: Requesting | S2 | S3 |  |  |  |
| S2: Confirmed |  |  | S1 | S4 | S4 |
| S3: Waiting list | S2 |  |  | S4 |  |
| S4: End |  |  |  |  |  |

Assuming all test cases start in the ‘Requesting’ state, which of the following test cases, represented as sequences of events, achieves the highest valid transitions coverage?

### 選項

- **A. NotAvailable, Available, ChangeRoom, NotAvailable, Cancel**
- **B. Available, ChangeRoom, NotAvailable, Available, Pay**
- **C. Available, ChangeRoom, Available, ChangeRoom, NotAvailable**
- **D. NotAvailable, Cancel, ChangeRoom, Available, Pay**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-4.2.4` · 原始解答：[p. 24](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=24)、[p. 25](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=25)

- **a)** 不正確。這個由5個事件組成的順序涵蓋了4個不同的有效過渡(兩個"不可侵犯"事件都對應同S1和S3之間的過渡). 測試案例涵蓋7個有效過渡中的4個
- **b)** 正確。這個由5個事件組成的序列涵蓋5個不同的過渡(第一個"可活"事件對應S1到S2的過渡，第二個"可活"事件對應S3到S2的過渡，因此涵蓋兩個不同的過渡). 此測試案例涵蓋7個有效過渡中的5個，並實現最高有效過渡覆蓋率
- **c)** 不正確。這個由5個事件組成的順序包括3個不同的過渡(兩個"易碎"事件都對應從S1到S2的相同過渡;兩個"易碎"事件都對應從S2到S1的相同過渡。 此測試案例涵蓋7個有效過渡中的3個
- **d)** 不正確。這個由五個事件組成的序列並不代表一個可行的測試案例，因為在“取消”之後，系統最終會處於結束狀態，並且無法執行進一步的有效過渡

## 第 24 題（1 Point）

原始題本：[p. 14](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=14)

### 題目

Your test suite S for a program P achieves 100% statement coverage. It consists of three test cases, each of which achieves 50% statement coverage.

Which of the following statements is CORRECT?

### 選項

- **A. Executing S will cause all possible failures in P**
- **B. S achieves 100% branch coverage for P**
- **C. Every executable statement in P containing a defect has been run at least once during the execution of S**
- **D. After removing one test case from S, the remaining two test cases will still achieve 100% statement coverage**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-4.3.1` · 原始解答：[p. 25](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=25)、[p. 26](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=26)

- **a)** 不正確。有瑕疵的語句，被執行時，不必造成失敗。 例如，一個語句x:=y / z只有在z等於0時才會導致失敗。
- **b)** 不正確。100%的 statement coverage 不保證100%的 branch coverage. 例如，一個程式碼用 x=0 的測試例
- **1.** IF (x=0) 然後
- **2.** A類;
- **3.** ENDIF實現100%的語句覆蓋，但不覆蓋1至3個分支
- **c)** 正確。100%  statement coverage  表示每個可執行語句至少執行一次
- **d)** 不正確。被刪除的測試案例可能涵蓋其他兩個測試案例中任何一個沒有涵蓋的一些陳述，在這種情況下，其餘兩個測試案例加在一起不會實現100%的 statement coverage

## 第 25 題（1 Point）

原始題本：[p. 14](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=14)

### 題目

Why does white-box testing facilitate defect detection even when the software specification is vague, outdated or incomplete?

### 選項

- **A. Test cases are designed based on the structure of the test object rather than the specification**
- **B. For each white-box test technique the coverage can be well-defined and easily measured**
- **C. White-box test techniques are very well designed to detect omissions in the requirements**
- **D. White-box test techniques can be used in both static testing and dynamic testing**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-4.3.3` · 原始解答：[p. 26](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=26)

- **a)** 正確。所有白盒測試技術共享的一個基本優點是測試時會考慮整個軟體的應用，這即使在軟體規格模糊，過時或不完整的情況下也能便利缺陷檢測。 這意味著白盒測試可以發現一些缺陷，比如在程式碼中新增了額外的功能(無論是意外的還是故意的),本來不應該存在，而黑盒測試無法檢測到這些缺陷。
- **b)** 不正確。保險範圍可以精確界定這一事實並不是正確的理由。 所達到的覆蓋水平將比衡量覆蓋程度的可能性產生更大的影響。
- **c)** 不正確。如果軟體沒有執行一項或多項要求，白盒測試不太可能發現由此產生的遺漏缺陷
- **d)** 不正確。雖然這是真的，但這不是一個正確的答案，因為靜態測試和動態測試中所使用的能力與所謂白盒測試有利於檢測缺陷且規格不高的說法之間沒有關聯。

## 第 26 題（1 Point）

原始題本：[p. 15](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=15)

### 題目

Which of the following is NOT anticipated by the tester while applying error guessing?

### 選項

- **A. The developer misunderstood the formula in the user story for calculating the interest**
- **B. The developer wrote “FA = A\*(1+IR^N)” instead of “FA = A\*(1+IR)^N” in the source code**
- **C. The developer missed the seminar on new compound interest rate legislation**
- **D. The accuracy of the interest calculated by the system is not precise enough**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-4.4.1` · 原始解答：[p. 26](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=26)、[p. 27](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=27)

Error guessing 基於測試者的知識來預測錯誤、缺陷和失敗。

- **a)** 不正確。這是預測開發者錯誤的例子
- **b)** 不正確。這是預測缺陷的例子
- **c)** 正確。這是缺陷潛在根本原因的例子，它既不是錯誤，缺陷也不是失敗，測試者難以預料。
- **d)** 不正確。這是一個預測失敗的例子，也許基於本應用領域以往系統的經驗

## 第 27 題（1 Point）

原始題本：[p. 15](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=15)

### 題目

Which of the following is true about exploratory testing?

### 選項

- **A. Test cases are designed before the exploratory testing session starts**
- **B. The tester can perform test execution, but cannot perform test design**
- **C. Exploratory testing results are good predictors of the number of remaining defects**
- **D. During exploratory testing the tester may use black-box test techniques**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.4.2` · 原始解答：[p. 27](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=27)

- **a)** 不正確。在 exploratory testing 中，測試案例通常在 exploratory testing 會話期間被建立，同時進行測試分析，測試執行和測試執行。
- **b)** 不正確。在 exploratory testing 中，測試在測試者學習測試對象的同時，被同時設計，執行和評價。
- **c)** 不正確。探索性測試結果在很大程度上取決於測試者的經驗。 因此，即使 exploratory testing 的測試結果可以作為風險的預測器，並用來評估是否與之前的 exploratory testing 會話相比，存在更少或更多的缺陷，它們也不是可靠的缺陷預測模型的好例子，能夠預測所剩缺陷的數量。
- **d)** 正確。在 exploratory testing 期間，測試者可以使用他們認為有用的任何測試技術

## 第 28 題（1 Point）

原始題本：[p. 15](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=15)

### 題目

Which collaborative user story writing practice enables the team to achieve a collective understanding of what needs to be delivered?

### 選項

- **A. Planning poker, so that a team can achieve consensus on the effort needed to implement a user story**
- **B. Reviews, so that a team can detect inconsistencies and contradictions in a user story**
- **C. Iteration planning, so that user stories with the highest business value for a customer can be prioritized for implementation**
- **D. Conversation, so that team members can understand how the software will be used**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.5.1` · 原始解答：[p. 27](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=27)、[p. 28](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=28)

- **a)** 不正確。計劃撲克可以估計一個已經寫好的使用者故事的花費。 這無助於理解應該交付什麼
- **b)** 不正確。評論不是合作的使用者故事寫作實踐
- **c)** 不正確。重複規劃是一種與專案有關的做法，用於規劃工作，而不是理解需要交付什麼
- **d)** 正確。對話解釋軟體將如何使用，並經常使團隊能夠界定有意義的接受標準，從而獲得對應交付內容的共同願景

## 第 29 題（1 Point）

原始題本：[p. 16](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=16)

### 題目

You have just started designing test cases for the following user story.

> As a customer, I want to be able to filter search results by price range, so that I can find products within my budget more easily.

Acceptance criteria:

1. The filter should work for all versions of the application from version 3.0 upwards
2. The filter should allow the customer to set a price range with a minimum and a maximum price
3. The search results should update dynamically as the customer adjusts the price range filter

In all test cases the precondition is as follows: there are only two products available, products A and B. Product A costs \$100 and product B costs \$110.

Which of the following is the BEST example of a test case for this user story?

### 選項

- **A. Enter webpage and set filter to show prices between $90 and $100. Expected result: results show product A only. Set maximum price to $110. Expected result: results now include both products A and B**
- **B. Enter webpage. Expected result: the default minimum and maximum prices are $100 and $110 respectively. Add product C to stock, with price $120. Refresh the client’s webpage. Expected result: the default maximum price changes to $120**
- **C. Enter webpage and set filter to show prices between $90 and $115. Expected result: results show both products A and B. Change currency from USD to EUR. Expected result: the filter range changes correctly to EUR values, according to the current exchange rate**
- **D. Enter webpage with three different browsers: Edge, Chrome and Opera. In each browser set filter between $90 and $110. Expected result: results include both products A and B and the results layout is the same in all three browsers**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-4.5.3` · 原始解答：[p. 28](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=28)

- **a)** 正確。這個測試案例與接受標準2和3有關，因為我們檢查是否能夠設定價格範圍(接受標準2),以及是否在調整價格範圍過濾器(接受標準3)後動態更新結果。
- **b)** 不正確。這一測試案例與任何接受標準無關。 它檢查過濾器是否動態設定了預設的最低和最高價格範圍，而不是客戶能夠做到這一點
- **c)** 不正確。這一測試案例與任何接受標準無關。 它檢查貨幣兌換特性，這個使用者故事裡沒有討論這個特性
- **d)** 不正確。這一測試案例與任何接受標準無關。 它檢查應用程式與不同瀏覽器的相容性，此使用者故事中沒有討論

## 第 30 題（1 Point）

原始題本：[p. 16](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=16)

### 題目

Which of the following BEST define EXIT criteria in a testing project?

### 選項

- **A. Budget is approved**
- **B. Budget runs out**
- **C. Test basis is available**
- **D. Test cases achieved at least 80% statement coverage**
- **E. All test analysts are ISTQB certified at the Foundation Level**

Select TWO options.

### 答案詳解

**正確答案：B, D** · Learning Objective：`FL-5.1.3` · 原始解答：[p. 28](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=28)、[p. 29](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=29)

- **a)** 不正確。預算的批准是一個入門標準的例子。 批准已經開展的一些活動的預算是毫無意義的。
- **b)** 正確。預算支出可視為有效的退出標準
- **c)** 不正確。是否有資源是測試的入門標準的例子
- **d)** 沒錯 覆蓋是衡量徹底性的尺度，所以是典型的退出標準
- **e)** 不正確。這是輸入標準的例子，在專案開始前檢查

## 第 31 題（1 Point）

原始題本：[p. 17](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=17)

### 題目

The team wants to estimate the time needed for one tester to execute four test cases for a software component. The team has gathered the following measures of the effort used to execute a single test case:

- Best-case scenario: 1 hour
- Worst-case scenario: 8 hours
- Most likely scenario: 3 hours

Given that the three-point estimation technique is being used, what is the final estimate of the time needed to execute all four test cases?

### 選項

- **A. 14 hours**
- **B. 3.5 hours**
- **C. 16 hours**
- **D. 12 hours**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-5.1.4` · 原始解答：[p. 29](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=29)

使用三分估計技術，最後估計(E)被計算為: E = (a + 4*m + b) / 6,其中a為最樂觀的估計,m為最可能的估計,b為最悲觀的估計。

因此:

- **a)** 正確。在這種情況下，執行單一測試案例的估計數為:E=(1h+4*3h+8h)/6=3.5小時。 因此，測試者執行4個測試病例所需的總時間是:3.5h * 4 = 14小時
- **b)** 不正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 32 題（1 Point）

原始題本：[p. 17](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=17)

### 題目

The table shows the traceability matrix from test cases to requirements. “X” means that a given test case covers the corresponding requirement.

| Test case | Req1 | Req2 | Req3 | Req4 | Req5 | Req6 | Req7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC1 | X |  | X | X |  |  | X |
| TC2 | X |  |  |  | X |  | X |
| TC3 |  |  |  |  | X | X |  |
| TC4 |  | X |  |  |  |  |  |

You want to prioritize the test cases following the additional coverage prioritization technique.

You execute all four test cases.

Which test case should be executed as the LAST one?

### 選項

- **A. TC1**
- **B. TC2**
- **C. TC3**
- **D. TC4**

Select ONE options.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-5.1.5` · 原始解答：[p. 29](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=29)、[p. 30](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=30)

TC1實現了最高覆蓋率(4/7 – Req1,Req3,Req4和Req7),因此應先被執行。 Req2,Req5和Req6仍未覆蓋。 實現其餘要求最高額外覆蓋的下一個測試案例是TC3,涵蓋這3個要求中的2個(Req5和Req6)。 因此,TC3應該作為第二個執行。 現在唯一尚未滿足的要求是雷克2,這是TC4所覆蓋的。 因此,TC4應當作為第三個測試案例被執行。 因此，最後一個執行的測試案例將是TC2.

因此:

- **a)** 不正確。
- **b)** 正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 33 題（1 Point）

原始題本：[p. 18](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=18)

### 題目

How can the testing quadrants be beneficial for testing?

### 選項

- **A. They help in test planning by dividing the test process into four phases, corresponding to the four basic test levels: component, integration, system, and acceptance testing**
- **B. They help in assessing the high-level coverage (e.g., requirements coverage) based on low-level coverage (e.g., code coverage)**
- **C. They help non-technical stakeholders to understand the different test types and that some test types are more relevant to certain test levels than others**
- **D. They help agile teams to develop a communication strategy based on classifying people according to four basic psychological types, and on modelling the relations between them**

Select ONE options.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-5.1.7` · 原始解答：[p. 30](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=30)

- **a)** 不正確。測試二次曲線與描述測試級別之間的關係無關
- **b)** 不正確。測試二次曲線無法幫助評估任何型別的覆蓋
- **c)** 正確。測試四重奏使管理人員和其他利益攸關方能夠了解測試型別、它們支援的活動(團隊支援或產品批評)以及它們所關注的觀點(企業或技術的形成)之間的關係
- **d)** 不正確。測試二次曲線不是心理模型

## 第 34 題（1 Point）

原始題本：[p. 18](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=18)

### 題目

For a given risk, its risk level is \$1,000 and its risk likelihood is estimated as 50%.

What is the risk impact?

### 選項

- **A. $500**
- **B. $2,000**
- **C. $50,000**
- **D. $200**

Select ONE options.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-5.2.1` · 原始解答：[p. 30](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=30)、[p. 31](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=31)

風險評估可以採用定量或定性方法，也可以採用混合方法。 在定量方法中，風險水平被計算為風險可能性和風險影響的倍增。 因此,"風險水平"="風險可能性"="風險影響"後,"風險影響"="風險水平"/"風險可能性". 就我們而言，風險影響=1 000美元/50%=1 000美元/0.5美元=2 000美元。

因此:

- **a)** 不正確。
- **b)** 正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 35 題（1 Point）

原始題本：[p. 18](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=18)

### 題目

Which of the following are product risks?

### 選項

- **A. Scope creep**
- **B. Poor architecture**
- **C. Cost-cutting**
- **D. Poor tool support**
- **E. Too long response time**

Select TWO options.

### 答案詳解

**正確答案：B, E** · Learning Objective：`FL-5.2.2` · 原始解答：[p. 31](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=31)

- **a)** 不正確。範圍爬升是一個與技術問題有關的專案風險的例子
- **b)** 正確。建築結構差是產品風險的例子，因為它是指產品特性
- **c)** 不正確。削減費用是涉及組織問題的專案風險例項
- **d)** 不正確。工具支援不足是涉及技術問題的專案風險例項
- **e)** 正確。反應時間過長是產品風險的例子，因為它是指產品特性

## 第 36 題（1 Point）

原始題本：[p. 18](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=18)

### 題目

Which of the following is NOT a valid purpose for a test report?

### 選項

- **A. Tracking test progress and identifying areas that require further attention**
- **B. Providing information on the tests executed, their results, and defects found**
- **C. Providing information about each defect, such as the steps to reproduce it**
- **D. Providing information on testing planned for the next period**

Select ONE options.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-5.3.2` · 原始解答：[p. 31](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=31)、[p. 32](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=32)

- **a)** 不正確。跟蹤測試進展並查明需要進一步注意的領域是支援持續控制測試的一個例子。 這是測試報告的目的之一
- **b)** 不正確。提供有關所執行的試驗、其試驗結果和發現的任何缺陷的資料，是總結在特定試驗水平上進行的試驗活動的例子。 這是測試報告的目的之一
- **c)** 正確。提供缺陷資訊是缺陷報告的目的，而不是測試報告
- **d)** 不正確。提供下一階段計劃進行的測試資訊是測試報告的目的之一。

## 第 37 題（1 Point）

原始題本：[p. 19](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=19)

### 題目

The user reported a software failure. An engineer from the support team asked the user for the software version number where the failure was observed. Based on the version number, the team reassembled all the files that made up the release. This later allowed a developer to perform analysis, find the defect, and fix it.

Which of the following enabled the above activity to be performed by the team?

### 選項

- **A. Risk management**
- **B. Test monitoring and control**
- **C. Whole team approach**
- **D. Configuration management**

Select ONE options.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-5.4.1` · 原始解答：[p. 32](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=32)、[p. 33](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=33)

- **a)** 不正確。風險管理包括風險分析和風險控制。 這些活動都支援重新組裝構成釋出檔案的檔案，因為這些活動涉及風險，而不是配置專案
- **b)** 不正確。檢測監測涉及收集檢測資訊。 這些資訊用於評估測試進度並衡量退出標準或與退出標準相關的測試任務是否得到滿足，如達到產品風險覆蓋指標，要求，或其他接受標準等。 測試控制利用測試監測中的資訊，以控制指令為形式提供指南並採取必要的糾正行動來進行最有成效和最有效率的測試。 這些活動均不涉及配置專案的管理
- **c)** 不正確。整個團隊辦法以測試者的技能為基礎，在團隊範圍內有效開展工作並積極為團隊目標出力。 所以，它專注於與團隊有關的問題，而不是配置專案
- **d)** 正確。配置管理為識別、控制和跟蹤工作產品提供了一個學科。 當建立新基線時，配置管理保留了更改配置專案的記錄。 利用配置管理，可以恢復到以前的基線，以複製以前的測試結果

## 第 38 題（1 Point）

原始題本：[p. 19](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=19)

### 題目

Consider the following defect report for a Book Lending System.

- **Defect ID:** 001
- **Title:** Unable to Return a Book
- **Severity:** High
- **Priority:**
- **Environment:** Windows 10, Google Chrome
- **Description:** When attempting to return a book using the Book Return feature, the system does not register the return and the book remains checked out to the user.

Steps to Reproduce:

1. Login to the Book Lending System as a user who has checked out a book.
2. Click on the "Book Return" button for the book that has been checked out.
3. System does not register the return and the book remains checked out.

- **Expected Result:** The book should be returned and no longer appear as checked out to the user.
- **Actual Result:** The book remains checked out to the user and is not registered as returned in the system.
- **Attachments:** [empty list]

Which of the following is MOST likely to help the developer reproduce the failure quickly?

### 選項

- **A. Adding information about which users and which books the failure affects to the “Description” section**
- **B. Filling in the missing value for the “Priority” field**
- **C. Adding memory dumps and database snapshots taken after each step described in the “Steps to Reproduce” section to the “Attachments” section.**
- **D. Repeating the same test case for different environments and writing defect reports for each of them separately**

Select ONE options.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-5.5.1` · 原始解答：[p. 33](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=33)、[p. 34](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=34)

- **a)** 正確。新增此資訊可以讓開發者使用相同的輸入資料，因此更有可能更快地複製出故障並更快地識別出缺陷
- **b)** 不正確。新增優先順序的值無助於複製缺陷本身
- **c)** 不正確。雖然其中一些資訊可能很有價值，但在每個步驟後新增記憶體堆放和資料庫快照會太過份，因為這些手工藝品大多會包含開發者無用的資訊，使缺陷報告更難被讀取。 這也要求開發者花費大量時間分析這些資訊，這將延長修復過程。
- **d)** 不正確。問題在於幫助開發者複製特定環境配置的失敗

## 第 39 題（1 Point）

原始題本：[p. 20](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=20)

### 題目

Given the following test tool categories:

- **i.** Collaboration tools
- **ii.** DevOps tools
- **iii.** Management tools
- **iv.** Non-functional testing tools
- **v.** Test design and implementation tools

Tools from which of the categories are MOST likely to facilitate test execution?

### 選項

- **A. i, v**
- **B. ii, iv**
- **C. i, iii, v**
- **D. ii, iii, iv**

Select ONE options.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-6.1.1` · 原始解答：[p. 34](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=34)、[p. 35](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=35)

考慮到所列工具的每個類別:

- **i.** 協作工具——促進交流。 通訊不包括便利測試執行
- **ii.** DevOps 工具 - 支援 DevOps 送貨管道，工作流程跟蹤，自動化建設流程(s)和 CI/CD. 交付管道和 CI/CD 均包括便利測試執行，例如CI元件測試
- **iii.** 管理工具 – 透過促進 SDLC 的管理，要求，測試，缺陷和配置，提高測試流程效率。 這些專案的管理不包括便利測試執行
- **iv.** 非功能測試工具 – 允許測試者進行手動操作困難或無法操作的非功能測試。 非功能測試可以包括靜態測試和動態測試，包括測試執行。
- **v.** 測試設計與實施工具 — 為生成測試案例，測試資料和測試程式提供便利。 此  testware  的生成不包括為測試執行提供便利

因此:

- **a)** 不正確。
- **b)** 正確。DevOps 工具(二)和不起作用的測試工具(四)都便於測試執行
- **c)** 不正確。
- **d)** 不正確。

## 第 40 題（1 Point）

原始題本：[p. 20](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Questions_v1.5.pdf#page=20)

### 題目

Which of the following is MOST likely to be a risk of test automation?

### 選項

- **A. The detection of additional high-severity defects**
- **B. Providing measures that are too complicated for humans to derive**
- **C. Incompatibility with the development platform**
- **D. Substantially reduced test execution times**

Select ONE options.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-6.2.1` · 原始解答：[p. 35](../materials/sample-exams/set-d/ISTQB_CTFL_Sample_Exam_D_Answers_v1.5.pdf#page=35)

- **a)** 不正確。發現更多的高強度缺陷將有利於測試自動化，而不是風險
- **b)** 不正確。提供過於複雜的措施使人類無法自生自滅，通常被認為是試驗自動化的好處。
- **c)** 正確。如果測試自動化與開發平臺不相容，那麼它將無法整合它們，例如，透過測試輸入到測試對象並接收測試對象的測試結果。
- **d)** 不正確。大大縮短測試執行時間通常被視為透過測試自動化提供的好處
