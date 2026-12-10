# CTFL Set B（v1.7）逐題解析

來源：ISTQB® 官方[題本](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf)與[解答](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf)。題目與選項保留英文，詳解為繁體中文機器翻譯；需要看圖的題目附有原始題本的 PDF 頁碼連結。

## 第 1 題（1 Point）

原始題本：[p. 6](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=6)

### 題目

Which of the following is an example of why testing is necessary?

### 選項

- **A. Dynamic testing increases quality by causing test objects to fail in ways that could never be achieved by the users**
- **B. Static testing is used by developers to identify failures in their code earlier than can be achieved through dynamic testing**
- **C. Static analysis provides evidence to customers that the elements of the system that provide no outputs are fit for release**
- **D. Reviews increase the quality of requirements specifications and lead to fewer changes being needed in derived work products**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-1.2.1` · 原始解答：[p. 7](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=7)、[p. 8](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=8)

- **a)** 不正確。動態測試可以透過故障注入等方式，觸發一般使用者無法觸發的失效。但如果真實使用情境根本不會出現這種失效，花時間測試它的價值有限。
- **b)** 不正確。靜態分析可以比動態測試更早發現程式碼中的缺陷（defects）。失效（failures）則是執行程式時由動態測試觀察到的，因此選項使用 failures 不正確。
- **c)** 不正確。靜態分析直接找出程式碼中的缺陷，這類資訊通常是提供給開發者的。
- **d)** 正確。審查是靜態測試的一種，可以從開發生命週期初期就開始。及早發現並修正需求缺陷，可避免後續在錯誤需求上投入設計與實作，等問題暴露才回頭修改需求。

## 第 2 題（1 Point）

原始題本：[p. 6](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=6)

### 題目

Which of the following statements about quality assurance (QA) and/or quality control (QC) is correct?

### 選項

- **A. QA is performed as part of testing**
- **B. Testing is performed as part of QC**
- **C. Testing is another term for QC**
- **D. Testing is performed as part of QA**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-1.2.2` · 原始解答：[p. 8](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=8)

- **a)** 不正確。品質保證側重於流程的改進和執行，採用預防方法來避免出錯和缺陷，而測試則是用於檢測缺陷的品質控制的一種形式。
- **b)** 正確。品質控制的目的是透過注重發現和糾正產品缺陷，達到適當的品質水平。 測試是品質控制的重要組成部分，有助於發現這些缺陷。
- **c)** 不正確。雖然測試是品質控制的重要組成部分，有助於發現缺陷，但在品質控制中使用的其他(非測試)技術包括模型檢查和正確性證明等正式方法，以及模擬和原型
- **d)** 不正確。品質保證側重於流程的改進和執行，採用預防方法來避免出錯和缺陷，而測試則是用於檢測缺陷的品質控制的一種形式。

## 第 3 題（1 Point）

原始題本：[p. 6](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=6)

### 題目

One of the ‘principles of testing’ states that exhaustive testing is impossible. Which of the following is an example of addressing this principle in practice?

### 選項

- **A. Creating test cases that cover every possible specified output**
- **B. Documenting all possible test input variations and prioritizing these based on importance**
- **C. Starting testing as early as possible with reviews and other static testing approaches**
- **D. Using equivalence partitioning and boundary value analysis to generate test cases**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-1.3.1` · 原始解答：[p. 9](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=9)、[p. 10](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=10)

「徹底測試是不可能的」原則涉及這樣一個事實，即在除微不足道的情況外的所有不同情況下測試投入的每一種可能的變化是不可行的。 相反，測試利用測試技術、測試案例的優先次序和基於風險的測試，從各種可能性和重點測試努力中抽取樣本。

- **a)** 不正確。這項原則指出，除了微不足道的情況外，檢驗一切情況是不可行的。 測試一切將需要測試所有不同情況下投入的每一種可能的變異，這一般是行不通的，因為幾乎會有無限的可能性。 測試每一個可能的預期結果都不會解決這個問題，因為投入和預期結果之間的關係對於每個試驗物件來說可能不同。 有時可能存在幾乎無限數量的預期結果(例如，有數個變數代表實際數字),而有時可能只有兩個預期結果，例如，一個變數可以是真實的，也可以是虛假的。
- **b)** 不正確。該原則指出，不可能在所有不同情況下測試投入的每一種可能的變化。 這是因為對於非三角系統來說，數量幾乎是無限的。 因此，在實踐中，記錄所有可能的輸入變化是不切實際的，因為需要無限時間
- **c)** 不正確。透過審查和其他靜態測試方法儘早開始測試不會解決可能發生太多測試案例的問題。 " 早期測試節省了時間和金錢 " 原則涉及及早確定缺陷，以防止衍生工作產品隨後出現缺陷，從而降低成本和失敗的可能性。
- **d)** 正確。使用 equivalence partitioning 和 boundary value analysis 生成測試案例是解決這一原則的一個方法，因為這些測試技術提供了一種系統的方法，可以得出所有可能測試案例的有限子集

## 第 4 題（1 Point）

原始題本：[p. 6](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=6)

### 題目

Which test activity involves working with test data requirements, test conditions, test environment requirements and test cases?

### 選項

- **A. Test design**
- **B. Test execution**
- **C. Test analysis**
- **D. Test implementation**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-1.4.1` · 原始解答：[p. 10](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=10)、[p. 11](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=11)

- **a)** 正確。測試設計涉及利用測試條件來建立測試案例和其他必要的 testware,例如 exploratory testing 的測試資料要求和測試章程。 還規定了測試環境要求，包括必要的基礎設施和工具
- **b)** 不正確。測試執行涉及執行測試案例(作為測試程式的一部分),但並不直接涵蓋問題中提到的其他 testware,如測試資料要求，測試環境要求和測試條件。
- **c)** 不正確。測試分析用於識別需要測試的特徵。 測試基礎被分析並定義為測試條件，然後與相關風險一起優先排序。 雖然這項活動涉及在試驗條件下工作，但它不包括問題中提到的其他 testware,例如試驗資料要求、試驗環境要求和測試案例。
- **d)** 不正確。測試實施包括生成測試程式，如手動和自動測試指令碼，這些指令碼由測試案例建立，可以被組裝為測試套件。 測試程式按優先順序排列，並按測試執行時間表安排。 建立測試資料，建立測試環境，其設定經過核實。 雖然這項活動明確涉及處理測試案例，並可能利用測試資料要求和測試環境要求來建立測試資料和測試環境，但並不涵蓋測試條件

## 第 5 題（1 Point）

原始題本：[p. 7](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=7)

### 題目

Which of the following is MOST likely to impact how testing is performed for a given test object?

### 選項

- **A. The average level of experience of the organization’s marketing team**
- **B. The knowledge of users that a new system is being developed for them**
- **C. The number of years’ experience of the members of the test team**
- **D. The end user’s organizational structure for a commercial music streaming application**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-1.4.2` · 原始解答：[p. 11](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=11)、[p. 12](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=12)

- **a)** 不正確。該組織的營銷團隊不太可能進行很多測試(儘管在一些組織中他們可能參與驗收測試),因此他們的平均經驗水平(大部分是營銷)不太可能影響特定測試對象的測試方式。
- **b)** 不正確。使用者對正在為他們建立一個新系統的瞭解程度不大可能影響測試方式。 任何可能影響如何進行測試的使用者參與，都更有可能是由於測試者、客戶和專案管理人作出的決定
- **c)** 正確。業績效率測試小組成員的年數將有助於確定小組成員在測試時將適用的能力和知識(例如不同工具和缺陷型別)
- **d)** 不正確。不同終端使用者的組織結構(可能有所不同)將在使用者之間發生變化。 因此，在測試應用程式時甚至可能還不知道，因此終端使用者的組織結構對測試如何進行的影響很小

## 第 6 題（1 Point）

原始題本：[p. 7](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=7)

### 題目

Which of the following statements is a CORRECT example of the value of traceability?

### 選項

- **A. Traceability between the mitigated risks and test cases that passed provides a means of determining the level of residual risk**
- **B. Traceability between user requirements and test results provides a means of measuring project progress against business goals**
- **C. Traceability between testers and test cases that failed provides a means of determining the skill level of the testers**
- **D. Traceability between the identified risks and written test conditions provides a means of determining which risks are worth testing**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-1.4.4` · 原始解答：[p. 12](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=12)、[p. 13](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=13)

- **a)** 不正確。減輕風險和透過測試案例之間的可追蹤性幾乎沒有提供資訊，因為(透過測試)減輕風險需要有一個相應的測試案例。 為了能夠評估殘餘風險，需要提供所有風險和測試結果之間的可追溯性，以便能夠將沒有相應透過測試的風險確定為殘餘風險
- **b)** 正確。使用者要求與測試結果之間的可追蹤性表明測試了哪些使用者要求，從而提供了衡量(在測試範圍內)專案進度與業務目標的手段
- **c)** 不正確。不清楚的是，不及格的測試案例是否比過去的測試案例更能說明測試者的技能。 這部分取決於測試目標(例如建立信任或造成失敗)。 此外，根據透過和失敗的測試案例對測試者進行這種測量可能適得其反，因為這可能導致測試者根據該度量而不是測試目標最佳化測試。
- **d)** 不正確。查明的風險與書面測試條件之間的可追蹤性提供了一種確定哪些進一步測試條件需要書寫的手段。 確定哪些風險值得測試是風險管理的一部分，特別是風險緩解

## 第 7 題（1 Point）

原始題本：[p. 7](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=7)

### 題目

Which of the following is MOST likely to be an example of a tester using a generic skill when testing?

### 選項

- **A. The tester’s deep knowledge of a variety of computer games meant that they got on well with one of the developers who was also into gaming**
- **B. The tester was a former pilot and was better able to understand the acceptance criteria for the helicopter control system**
- **C. The tester previously worked as a programmer and used their skills in this area to better communicate with the business analysts**
- **D. The tester was very careful not to make mistakes when they methodically generated test cases prior to starting their exploratory testing session**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-1.5.1` · 原始解答：[p. 13](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=13)、[p. 14](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=14)

- **a)** 不正確。強大的交流技能、積極的傾聽和團隊精神能力使測試者能夠與所有利益攸關方有效互動，然而，對各種計算機遊戲的深入瞭解使他們能夠與一個開發者相處良好，並不是對測試者有用的通用技能的例子
- **b)** 正確。可用於理解和與終端使用者和企業代表溝通的領域知識，是測試者所需的通用技能之一。 一個具有飛行員經驗的測試員將使他們能夠更好地瞭解直升機控制系統的接受標準
- **c)** 不正確。雖然方案擬訂技能可被視為技術知識，在使用一些測試工具時可以提高效率，但這些技能不太可能改善與企業分析員的溝通
- **d)** 不正確。雖然對於測試者來說，徹底性、對細節的注意、好奇心和找出難以發現的缺陷的方法都是有用的通用技能，但懷疑他們在啟動 exploratory testing 之前會產生測試案例。 這是因為 exploratory testing 的主要原則之一是測試案例是在測試過程中生成的，而不是事先指令碼。

## 第 8 題（1 Point）

原始題本：[p. 7](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=7)

### 題目

Which of the following is an advantage of the whole-team approach?

### 選項

- **A. It allows team members to take on any role at any time**
- **B. It only needs a single team to support the complete development project**
- **C. It embeds business representatives alongside developers in the same team**
- **D. It generates a team synergy that benefits the entire project**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-1.5.2` · 原始解答：[p. 14](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=14)、[p. 15](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=15)

- **a)** 不正確。全隊辦法允許任何具備必要技能和知識的團隊成員承擔任何任務，但這並不意味著團隊成員可隨時承擔任何角色。 通常情況下，他們只承擔自己勝任的角色，沒有建議每個團隊成員可以擔當每個角色。
- **b)** 不正確。全隊辦法適用於單一團隊(通常在Agile軟體開發中)的運作方式;不涵蓋多個團隊在較大專案上的工作方式，也不表示一個完整的專案只需要一個 " 全隊 " 團隊
- **c)** 不正確。全隊辦法並不期望每個隊員都參與每個重要決定。 例如，企業代表(即產品所有人)不必參與任何不影響企業結果的技術決定，實施這種做法將不必要地減緩團隊的進展。
- **d)** 正確。透過最有效地利用每個團隊成員的各種技能組合，全團隊辦法促進團隊的強勢發展，促進強有力的溝通與合作，併產生有利於整個專案的團隊協同作用

## 第 9 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=8)

### 題目

Which of the following statements about the chosen software development lifecycle is CORRECT?

### 選項

- **A. If agile software development is used, automation of system tests replaces the need for regression testing**
- **B. If a sequential development model is used, then the dynamic testing is typically restricted to later in the lifecycle**
- **C. If an iterative development model is used, then component testing is typically performed manually by developers**
- **D. If an incremental development model is used, then static testing is done in early increments and dynamic testing in later increments**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-2.1.1` · 原始解答：[p. 15](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=15)、[p. 16](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=16)

- **a)** 不正確。在敏捷的軟體開發中，每個迭代都會產生可交付產品，而頻繁提供增量則需要大量的 regression testing. 雖然這個 regression testing 的一些(或全部)可能是自動化的，但 regression testing (自動化或不自動化)不能被系統測試自動化所取代。
- **b)** 正確。如果使用相繼的開發模式，那麼在軟體開發生命週期的早期，沒有程式碼可供執行，因此在此期間進行靜態測試(如審查). 在生命週期的後期，當程式碼可供執行時，動態測試是可能的。 但請注意，在任何軟體開發生命週期中，動態測試的準備工作往往會提前進行。
- **c)** 不正確。如果像敏捷軟體開發一樣使用迭代開發模型，那麼元件測試就很可能用於每個迭代的 regression testing. 在這種情況下，這些元件測試的自動化有很強的理由，這些測試必須經常執行，開發者手動進行這些元件測試不太可能有很強的理由。
- **d)** 不正確。在大多數增量發展模型中，每個增量都會產生可交付成果，需要在所有測試級別對每個增量進行靜態測試和動態測試

## 第 10 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=8)

### 題目

Which of the following is a good testing practice that applies to all software development lifecycles?

### 選項

- **A. Testers should review work products as part of the next development phase**
- **B. Testers should review work products as soon as drafts are available**
- **C. Testers should review work products before test analysis and test design begin**
- **D. Testers should review work products immediately after they are published**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-2.1.2` · 原始解答：[p. 16](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=16)

- **a)** 不正確。測試者應在獲得草稿後立即審查工作產品，以便能夠作為左轉方法的一部分進行早期測試。 如果他們等到下一個開發階段，就可以開始對未經審查的有缺陷的工作產品進行不必要的開發(和測試)工作
- **b)** 正確。測試人員一旦有草稿，就應立即審查工作產品，以便能夠作為左轉方法的一部分進行早期測試
- **c)** 不正確。測試者通常在測試分析和測試設計之前審查構成測試基礎的工作產品。
- **d)** 不正確。測試者應在獲得草稿後立即對工作產品進行審查，以便能夠作為左轉方法的一部分進行早期測試。 等待發表意味著透過測試者審查可能發現的任何缺陷都將出現在已發表的檔案中

## 第 11 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=8)

### 題目

Which of the following is an example of a test-first approach to development?

### 選項

- **A. Test-Driven Development**
- **B. Coverage-Driven Development**
- **C. Quality-Driven Development**
- **D. Feature-Driven Development**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-2.1.3` · 原始解答：[p. 16](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=16)、[p. 17](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=17)

- **a)** 正確。試驗驅動開發( TDD )是試驗首發發展方法的出名例子。
- **b)** 不正確。B. 試點發展辦法的正確例子
- **c)** 不正確。品質驅動發展不是試驗第一發展方法的正確例子
- **d)** 不正確。Feature-Driven Development並不是測試-第一個開發方法的例子，而是圍繞交付功能(而不是Scrum中的使用者故事)的靈活軟體開發方法

## 第 12 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=8)

### 題目

Which of the following statements about DevOps is CORRECT?

### 選項

- **A. To speed up releases, continuous integration is used to encourage developers to submit code quickly without the need to complete component testing**
- **B. To be able to update and release systems on a more frequent basis, many automated regression tests are required to reduce the risk of regression**
- **C. To treat both developers and operations equally, the testers will allocate more effort to release testing by operations using a shift-right approach**
- **D. To create increased synergy between testers, developers and operations, the testing must become fully automated with no manual testing**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-2.1.4` · 原始解答：[p. 17](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=17)、[p. 18](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=18)

- **a)** 不正確。DevOps 透過多種方式加強測試，如提供程式碼品質的快速反饋，可將回歸風險降至最低的自動化 regression testing,並推廣有高品質程式碼提交和元件測試的轉向左取法。 這主要透過持續整合提供，開發者在其中提交元件(單位)測試時會使用他們的新程式碼，這些程式碼必須經過才能被接受到構建中。 因此，開發者確實需要完成元件測試
- **b)** 正確。DevOps 以多種方式加強測試，如提供快速的程式碼品質反饋，可將回歸風險降至最低的自動化 regression testing,並推廣有高品質程式碼提交和元件測試的左移方法。
- **c)** 不正確。DevOps 透過多種方式加強測試，如提供程式碼品質的快速反饋，可將回歸風險降至最低的自動化 regression testing,並推廣有高品質程式碼提交和元件測試的轉向左取法。 測試者並不試圖透過在釋出測試上花費更多時間來平等對待開發者和操作者，儘管對測試(生產中的測試)完全可以採用右移方法
- **d)** 不正確。DevOps 中的連續整合/連續交付( CI/CD )等自動化流程有利於穩定的測試環境並減少人工測試的需求，但是，存在忽略人工測試重要性的風險，特別是從使用者的角度來看。

## 第 13 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=9)

### 題目

Which of the following is MOST likely to be performed as part of system testing?

### 選項

- **A. Security testing of a credit management system by an independent test team**
- **B. Testing the interface of a currency exchange system with an external banking system**
- **C. Beta testing of a remote learning system by courseware developers**
- **D. Testing interactions between the user interface and database of a human resources system**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-2.2.1` · 原始解答：[p. 18](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=18)

- **a)** 正確。系統測試檢查整個系統的行為和能力，涵蓋品質特徵的非功能測試，其中包括安全測試。 這種型別的測試往往由基於系統規格的獨立測試團隊進行。
- **b)** 不正確。系統整合測試檢查與其他系統和外部服務的介面
- **c)** 不正確。Beta測試是開發組織之外的角色在外部地點進行的一種接受測試。
- **d)** 不正確。元件整合測試涉及測試系統各組成部分之間的(互動和)互動，例如使用者介面和資料庫

## 第 14 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=9)

### 題目

Which of the following statements is CORRECT?

### 選項

- **A. Regression tests increase in number as the project progresses, whereas the number of confirmation tests decreases as the project progresses**
- **B. Regression tests are created and run when the test object is fixed, whereas confirmation tests are run whenever the test object is enhanced**
- **C. Regression testing is concerned with checking that the operational environment remains unchanged, whereas confirmation testing is concerned with testing changes to the test object**
- **D. Regression testing is concerned with adverse effects in unchanged code, whereas confirmation testing is concerned with testing changed code**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-2.2.3` · 原始解答：[p. 18](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=18)、[p. 19](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=19)

- **a)** 不正確。隨著專案的進展，通常需要隨著系統的改變而進行新的回歸測試，回歸測試的數量就會增加。 同樣，隨著專案的進展，確認測試的次數也通常會增加，因為對一個系統所作的每一固定裝置都需要新的確認測試
- **b)** 不正確。反之亦然。 在測試對象被固定時建立並執行確認測試，每當測試對象被增強時都會(理想地)執行回歸測試(已更改)
- **c)** 不正確。Confirmation testing 驗證一個缺陷被正確修復，因此關注測試對象的測試變化。 然而, regression testing 確保變化(包括操作環境的變化)不會對沒有變化的軟體產生消極影響，因此不會檢查操作環境是否保持不變。
- **d)** 正確。Regression testing 確保更改不會對不變軟體產生消極影響。  Confirmation testing  驗證缺陷已經修復 — — 並且關注更改程式碼

## 第 15 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=9)

### 題目

Which of the following is an example of a defect that can be found by static testing but NOT by dynamic testing?

### 選項

- **A. Lack of usability provided through the user interface**
- **B. Code with no path that reaches it**
- **C. Poor response times for most of the expected users**
- **D. Required features that are not implemented in the code**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-3.1.3` · 原始解答：[p. 19](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=19)、[p. 20](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=20)

- **a)** 不正確。透過使用者介面提供的不可用性可以透過使用合適的核對表的審查來檢測出，但也可以透過讓幾個典型的使用者動態測試使用者介面並提供關於其可用性反饋來識別不可用性。
- **b)** 正確。程式碼審查可以檢測到任何路徑都達不到的程式碼，然而動態測試只能執行可達到的程式碼，不能確定不執行所有可能的輸入和輸入狀態組合就無法達到的程式碼，這對真實程式碼是不切實際的
- **c)** 不正確。大多數預期使用者的反應時間差，如果不執行程式碼(即透過靜態測試)就很難確定，因此在這種情況下，動態測試可以找到缺陷，但靜態測試不太可能找到。
- **d)** 不正確。瞭解所需特性的人對程式碼的審查可以發現，所需特性沒有在程式碼中被實施，動態測試也可以用來確定這些所需特性沒有被實施

## 第 16 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=9)

### 題目

Which of the following is a benefit of early and frequent stakeholder feedback?

### 選項

- **A. Managers are aware of which developers are less productive**
- **B. It allows project managers to prioritize their stakeholder interactions**
- **C. It facilitates early communication of potential quality issues**
- **D. End users better understand why the delivery of the work product is delayed**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-3.2.1` · 原始解答：[p. 20](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=20)、[p. 21](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=21)

- **a)** 不正確。反饋來自利益攸關方(如企業代表和終端使用者),而不是開發商，因此，這種反饋不大可能告知管理者哪些開發商或多或少具有生產力。
- **b)** 不正確。專案管理人員沒有利用利益攸關方的早期和頻繁反饋來確定他們如何與不同利益攸關方互動的優先次序
- **c)** 正確。在軟體開發過程中儘早獲得利益攸關方的反饋可能非常有益，因為它能促進儘早溝通潛在的品質問題，防止對要求的誤解，並確保更早地理解和落實利益攸關方要求的任何變化
- **d)** 不正確。早期和頻繁的反饋可以阻止一種不能滿足利益攸關方需要的產品的發展，並導致費用高昂的再工作並錯過最後期限，因此，理想的情況是不應拖延。 此外，反饋來自利益相關者(而不是他們),其中包括終端使用者，因此提供反饋的終端使用者不會幫助終端使用者理解

## 第 17 題（1 Point）

原始題本：[p. 10](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=10)

### 題目

Given the following task descriptions:

1. The quality characteristics to be evaluated and the exit criteria are selected
2. Everyone has access to the work product
3. Anomalies are identified in the work product
4. Anomalies are discussed

And the following review activities

- **A.** Individual review
- **B.** Review initiation
- **C.** Planning
- **D.** Communication and analysis

Which of the following BEST matches the task descriptions and activities?

### 選項

- **A. 1B, 2C, 3D, 4A**
- **B. 1B, 2D, 3C, 4A**
- **C. 1C, 2A, 3B, 4D**
- **D. 1C, 2B, 3A, 4D**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-3.2.2` · 原始解答：[p. 21](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=21)、[p. 22](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=22)

考慮到所列各項任務說明:

- **1.** 選擇評價的品質特點和退出標準(規劃(C): 界定審查範圍，目的，所要審查的工作產品，評價的品質特點，重點領域，退出標準，標準，努力，時限等輔助資訊。 )
- **2.** 人人都能獲得工作產品----(審查啟動(B):確保所有參與者都能獲得工作產品和必要的資源，並明確他們的作用和責任。 )
- **3.** 異常因素在工作產品中被確定----(單獨審查(A): 利用基於清單的審查和基於情景的審查等審查技術，評估工作產品的品質，查明並記錄異常情況、建議和問題。 )
- **4.** 對異常現象進行分析和討論----(交流和分析(D):分析和討論每一個異常現象，確定其地位、所有權和所需行動，並作出審查決定，通常是在一次會議上。 這包括確定是否需要進行後續審查。 )

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 正確。正確的匹配是:1C,2B,3A,4D

## 第 18 題（1 Point）

原始題本：[p. 10](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=10)

### 題目

Given the following roles in reviews:

1. Scribe
2. Review leader
3. Facilitator
4. Manager

And the following responsibilities in reviews:

- **A.** Ensures the effective running of review meetings and the setting up a safe review environment
- **B.** Records review information, such as decisions and new anomalies found during the review meeting
- **C.** Decides what is to be reviewed and provides resources, such as staff and time for the review
- **D.** Takes overall responsibility for the review such as organizing when and where the review will take place

Which of the following BEST matches the roles and responsibilities?

### 選項

- **A. 1A, 2B, 3D, 4C**
- **B. 1A, 2C, 3B, 4D**
- **C. 1B, 2D, 3A, 4C**
- **D. 1B, 2D, 3C, 4A**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-3.2.3` · 原始解答：[p. 22](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=22)、[p. 23](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=23)

考慮到所列每個角色:

- **1.** Scribe(或記錄器) -- -- 負責收集審查者的反饋並記錄審查資訊，如作出的決定，以及審查會議期間發現的任何新的異常情況。 (記錄審查資訊，如決定和審查會議期間發現的新異常-B)
- **2.** 審評長----負責監督審評程序，例如挑選審評組成員，安排審評會議，並確保審評工作順利完成。 (全面負責審評工作，如安排審評的時間和地點----D)
- **3.** 主持人(或主持人) -- -- 負責確保審查會議的有效運作，包括管理時間、調解討論，並創造一個人人都能自由發表意見的安全環境。 (確保有效舉行審查會議並建立一個安全審評環境-A)
- **4.** 管理人員 -- -- 負責決定需要審查哪些事項，併為審查分配資源，如工作人員和時間。 (決定審查的內容並提供資源，如工作人員和審查時間-C)

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 正確。正確的匹配是:1B,2D,3A,4C
- **d)** 不正確。

## 第 19 題（1 Point）

原始題本：[p. 11](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=11)

### 題目

Which of the following statements BEST describes the difference between decision table testing and branch testing?

### 選項

- **A. In decision table testing, the test cases are derived from the decision statements in the code. In branch testing, the test cases are derived from knowledge of the control flow of the test object.**
- **B. In decision table testing, the test cases are derived from the specification that describes the business logic. In branch testing the test cases are based on anticipation of potential defects in the source code.**
- **C. In decision table testing, the test cases are derived from knowledge of the control flow of the test object. In branch testing, test cases are derived from the specification that describes the business logic.**
- **D. In decision table testing, the test cases are independent of how the software is implemented. In branch testing, test cases can be created only after the design or implementation of the code.**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.1.1` · 原始解答：[p. 23](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=23)、[p. 24](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=24)

- **a)** 不正確。Decision table 測試是一種黑盒測試技術，不是白盒測試技術 – 測試案例並非基於原始碼中的決定。 在分支測試中，測試案例來源於對測試對象的控制流的瞭解。
- **b)** 不正確。對潛在缺陷的預測被 error guessing (一種基於經驗的測試技術)所使用，而不是用於分支測試(一種白盒測試技術). 在 decision table 測試中，測試案例來源於描述業務邏輯的規格。
- **c)** 不正確。如果一個測試案例是基於對測試對象的控制流的瞭解，那就是白盒測試技術。  Decision table 測試通常基於對業務邏輯的分析，因此是一種黑盒測試技術。 在分支測試中，測試案例不是從規格中衍生出來的 — — 這將使它成為一種黑盒測試技術。 分支測試是一種白盒測試技術，根據原始碼結構推匯出測試案例
- **d)** 正確。Decision table 測試是一種黑匣子測試技術，因此它基於對測試對象特定行為的分析而無需參考其內部結構。 因此，測試案例與軟體的實施方式無關。 分支測試是一種白箱測試技術，因此測試案例是基於對測試對象的內部結構和處理的分析。 由於測試案例取決於軟體的設計和編碼方式，只能在測試對象的設計或實施之後才能建立。

## 第 20 題（1 Point）

原始題本：[p. 11](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=11)

### 題目

Customers of the TestWash car wash chain have cards with a record of the number of washes they have bought so far. The initial value is 0. After entering the car wash, the system increases the number on the card by one. This value represents the number of the current wash. Based on this number the system decides what discount the customer is entitled to.

For every tenth wash the system gives a 10% discount, and for every twentieth wash, the system gives a further 40% discount (i.e., a 50% discount in total).

Which of the following sets of input data (understood as the numbers of the current wash) achieves the highest equivalence partition coverage?

### 選項

- **A. 19, 20, 30**
- **B. 11, 12, 20**
- **C. 1, 10, 50**
- **D. 10, 29, 30, 31**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-4.2.1` · 原始解答：[p. 24](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=24)、[p. 25](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=25)

- **a)** 正確。19涉及“不折扣”分割槽,20涉及“50%折扣”分割槽,30涉及“10%折扣”分割槽。 這三種值覆蓋了所有三個有效的  equivalence partitions
- **b)** 不正確。11和12涵蓋“不折扣”分割槽，而20涵蓋“50%折扣”分割槽，因此涵蓋三個有效的 equivalence partitions 中的兩個
- **c)** 不正確。1包括“不折扣”分割槽,10和50包括“10%折扣”分割槽。 “50%折扣”分割槽沒有涵蓋，因此，三個有效的 equivalence partitions 中共有兩個分割槽涵蓋
- **d)** 不正確。29和31涵蓋“不折扣”分割槽，而10和30涵蓋“10%折扣”分割槽。 “50%折扣”分割槽沒有涵蓋，因此，三個有效的 equivalence partitions 中共有兩個分割槽涵蓋

## 第 21 題（1 Point）

原始題本：[p. 12](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=12)

### 題目

You are testing a form that verifies the correctness of the length of the password given as input. The form accepts a password with the correct length and rejects a password that is too short or too long. The password length is correct if it has between 6 and 12 characters inclusive. Otherwise, it is considered incorrect.

At first, the form is empty (password length = 0). You apply boundary value analysis to the “password length” variable.

Your set of test cases achieves 100% 2-value boundary value coverage. The team decided that due to the high risk of this component, test cases should be added to ensure 100% 3-value boundary value coverage.

Which additional password lengths should be tested to achieve this?

### 選項

- **A. 4, 5, 13, 14**
- **B. 7, 11**
- **C. 1, 5, 13**
- **D. 1, 4, 7, 11, 14**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.2.2` · 原始解答：[p. 25](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=25)、[p. 26](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=26)

密碼長度的域有3個 equivalence partitions :

- **項目：** 密碼太短{0, 1,..., 4, 5}
- **項目：** 密碼 OK{6、7、...、11、12}
- **項目：** 密碼太長了{13, 14,...}

為了實現3個值的BVA的全覆蓋，我們需要測試以下值:0,1,4,5,6,7,11,12,13,14.

由於2-值BVA已經覆蓋，這意味著我們已經測試了長度的密碼:0,5,6,12和13.

這意味著從2等值到3等值需要覆蓋的額外長度為:1,4,7,11和14.

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 正確。

## 第 22 題（1 Point）

原始題本：[p. 13](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=13)

### 題目

The following decision table contains the rules for determining the risk of atherosclerosis.

| Conditions | Rule 1 | Rule 2 | Rule 3 | Rule 4 | Rule 5 |
| --- | --- | --- | --- | --- | --- |
| Cholesterol (mg/dl) | ≤ 124 | ≤ 124 | 125 – 200 | 125 – 200 | ≥ 201 |
| Blood pressure (mm Hg) | ≤ 140 | > 140 | ≤ 140 | > 140 | – |
| **Action** |  |  |  |  |  |
| Risk level | very low | low | medium | high | very high |

You designed the test cases with the following input data:

| Test case | Cholesterol (mg/dl) | Blood pressure (mm Hg) |
| --- | --- | --- |
| TC1 | 125 | 141 |
| TC2 | 200 | 201 |
| TC3 | 124 | 201 |
| TC4 | 109 | 200 |
| TC5 | 201 | 140 |

What is the decision table coverage achieved by these test cases?

### 選項

- **A. 40%**
- **B. 60%**
- **C. 80%**
- **D. 100%**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-4.2.3` · 原始解答：[p. 26](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=26)

decision table 中有5個欄目。 每個測試案例都涵蓋其中之一。 TC1和TC2均涵蓋規則4 TC3和TC4均涵蓋規則2 TC5涵蓋規則5。 因此，這5個測試案例涵蓋5個欄中的3個，覆蓋率達到(3/5)*100%=60%。 因此，備選案文(b)是 " 共贏 " 方案。

因此:

- **a)** 不正確。
- **b)** 正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 23 題（1 Point）

原始題本：[p. 14](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=14)

### 題目

A storage system can store up to three elements and is modeled by the following state transition diagram. The variable N represents the number of currently stored elements.

[查看題圖（原始題本）](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=14)

Which of the following test cases, represented as sequences of events, achieves the highest level of valid transitions coverage?

### 選項

- **A. Add, Remove, Add, Add, Add**
- **B. Add, Add, Add, Add, Remove, Remove**
- **C. Add, Add, Add, Remove, Remove**
- **D. Add, Add, Add, Remove, Add**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-4.2.4` · 原始解答：[p. 27](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=27)、[p. 28](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=28)

讓我們參考圖中E1、E5的過渡。 變數N表示當前儲存的元素數量。 每個“新增”事件增加1個，每個“移動”事件減少1個。 通知，當“新增”事件發生在不完全狀態時，只有當N=2時，該狀態才改為完全狀態。 如果 N<2, 系統會停留在 NOT FLL 狀態中。 如果 N=0,則不可能採取“撤回”行動。 同樣，如果N=3,則不可能採取“Add”行動。 測試a)可被寫為E1,E3,E3,E2,E4(因此涵蓋5個有效過渡中的4個，實現80%的有效過渡覆蓋). 測試(b)不可行，因為在前三項“新增”行動之後，系統處於全能狀態,“新增”事件引發的全能L沒有有效的過渡。 在前三次過渡之後，只有60%的有效過渡覆蓋率得以實現。 測試c)可以被寫為E1,E2,E4,E5,E3(因此涵蓋5個有效過渡中的5個，實現100%的有效過渡覆蓋). 測試d)可以被寫作E1,E2,E4,E5,E4(因此涵蓋5個有效過渡中的4個，實現80%的有效過渡覆蓋).

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 正確。
- **d)** 不正確。

## 第 24 題（1 Point）

原始題本：[p. 14](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=14)

### 題目

You run two test cases, T1 and T2, on the same code. Test T1 achieved 40% statement coverage and test T2 achieved 65% statement coverage.

Which of the following sentences must be necessarily true?

### 選項

- **A. The test suite composed of tests T1 and T2 achieves 105% statement coverage**
- **B. There exists at least one statement that must have been executed by both T1 and T2**
- **C. At least 5% of the statements in the code that was tested are non-executable**
- **D. The test suite composed of tests T1 and T2 achieves full branch coverage**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-4.3.1` · 原始解答：[p. 28](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=28)、[p. 29](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=29)

- **a)** 不正確。涵蓋範圍始終被定義為涵蓋要素的百分比。 因此，不能超過100%
- **b)** 正確。如果T1和T2執行的語句是脫節的，那麼測試套件{T1,T2}的覆蓋範圍會是105%,這是不可能的(見答覆a). 因此，至少5%的可執行語句必須同時被T1和T2執行
- **c)** 不正確。Statement coverage  沒有告訴我們程式碼中無法執行的語句的數量
- **d)** 不正確。即使測試套件實現完全的  statement coverage,這並不意味著實現完全的  branch coverage

## 第 25 題（1 Point）

原始題本：[p. 15](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=15)

### 題目

Let the branch coverage metric be defined as `BCov = (X / Y) * 100%`.

What do X and Y represent in this formula?

### 選項

- **A. X = number of decision outcomes exercised by the test cases Y = total number of decision outcomes in the code**
- **B. X = number of conditional branches exercised by the test cases Y = total number of branches in the code**
- **C. X = number of branches exercised by the test cases Y = total number of branches in the code**
- **D. X = number of conditional branches exercised by the test cases Y = total number of decision outcomes in the code**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-4.3.2` · 原始解答：[p. 29](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=29)、[p. 30](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=30)

分支測試是一種白盒測試技術，其中覆蓋專案為分支。 一個分支是控制流圖中兩個節點之間的控制轉移，它顯示了在測試對象中執行原始碼宣告的可能序列。 每次控制權的轉讓可以是無條件的(即直線程式碼),也可以是有條件的(即決定結果). 覆蓋範圍以測試案例行使的分支數量除以分支總數來計量，並用百分比來表示。

因此:

- **a)** 不正確。決定結果是一個有條件的分支。 就分支測試而言, X 不僅算有條件的分支，也算無條件的分支
- **b)** 不正確。Branch coverage  不僅計算有條件，而且計算無條件的分支
- **c)** 正確。Branch coverage 是按測試案例行使的分支數量除以分支總數來衡量的，以百分比表示
- **d)** 不正確。X和Y都只計算有條件的分枝，不考慮無條件分枝

## 第 26 題（1 Point）

原始題本：[p. 15](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=15)

### 題目

Which TWO of the following statements provide the BEST rationale for using exploratory testing?

### 選項

- **A. Testers have not been allocated enough time for test design and test execution**
- **B. The existing test strategy requires that testers use formal, black-box test techniques**
- **C. The specification is written in a formal language that can be processed by a tool**
- **D. Testers are the members of an agile team and have good programming skills**
- **E. Testers are experienced in the business domain and have good analytical skills**

Select TWO options.

### 答案詳解

**正確答案：A, E** · Learning Objective：`FL-4.4.2` · 原始解答：[p. 30](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=30)、[p. 31](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=31)

如果規格很少或不足，或試驗時間壓力很大, Exploratory testing 就很有用。  Exploratory testing 對補充其他更正式的測試技術也有用。  Exploratory testing 如果測試者經驗豐富，擁有域內知識並具有高度的基本技能，如分析技能，好奇心和創造力，將更加有效。

因此:

- **a)** 正確。當規格很少或不足或測試時間壓力很大時, Exploratory testing 是有用的
- **b)** 不正確。Exploratory testing  不是黑盒測試技術
- **c)** 不正確。當規格寫得不好時,  Exploratory testing  有用
- **d)** 不正確。程式設計技能原則上與 exploratory testing 無關
- **e)** 正確。Exploratory testing 如果測試者經驗豐富，擁有域內知識並具有高度的基本技能，如分析技能，好奇心和創造力，將會更加有效。

## 第 27 題（1 Point）

原始題本：[p. 15](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=15)

### 題目

Which of the following BEST fits as an element of the checklist used in checklist-based testing?

### 選項

- **A. “The developer made an error when implementing the code”**
- **B. “The achieved statement coverage exceeds 85%”**
- **C. “The program works correctly regarding functional and non-functional requirements”**
- **D. “The error messages are written in language that the user can understand”**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.4.3` · 原始解答：[p. 31](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=31)

- **a)** 不正確。核對表應當有需要核查的檢驗條件。 這是出錯的例子，不是測試條件;即使測試者能夠從出錯的例子中推斷出一些潛在的測試條件，這個出錯描述過於籠統。
- **b)** 不正確。核對清單不應載有更適合作為退出標準的專案。 這是退出標準的例子
- **c)** 不正確。核對清單不應載有過於籠統的專案。 這是一個非常一般性的專案，它實際上描述了一個測試目標
- **d)** 正確。這是檢驗條件的例子 人類可以檢查

## 第 28 題（1 Point）

原始題本：[p. 16](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=16)

### 題目

Consider the following acceptance criteria for a user story written from the perspective of an online store owner.

> Given that the user is logged in and on the homepage,\
> When the user clicks on the "Add Item" button,\
> Then the "Create Item" form should appear,\
> And the user should be able to input a name and price for the new item.

In what format is this acceptance criteria written?

### 選項

- **A. Rule-oriented**
- **B. Scenario-oriented**
- **C. Product-oriented**
- **D. Process-oriented**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-4.5.2` · 原始解答：[p. 31](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=31)

- **a)** 不正確。面向規則的格式包括彈出點 verification 列表或輸入輸出對映的列表形式等格式，明確顯示所遵循的規則。 Given/When/然後是一個面向情景的格式，因為它描述了有待核實的情景
- **b)** 正確。這是一種面向情景的格式
- **c)** 不正確。沒有“面向產品”的接受標準格式
- **d)** 不正確。沒有“面向程序”的接受標準格式

## 第 29 題（1 Point）

原始題本：[p. 16](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=16)

### 題目

Your team analyzes the following user story in order to define the acceptance criteria:

> As a registered customer, I want to be able to view my previous orders on the company's website, so that I can keep track of my purchases.

Which of the following test cases will NOT be relevant for this user story?

### 選項

- **A. Input: the customer logs into their account on the website and clicks the “see order history” button Expected result: the system shows a list of all the customer’s previous orders, including the date, order number, and total cost**
- **B. Input: the customer clicks on an order from the order list Expected result: the system displays the individual items purchased, along with their prices and quantities**
- **C. Input: the customer clicks “Sort ascending” button on the order history screen Expected result: the system shows the order history sorted by order number in ascending order**
- **D. Input: an unregistered customer registers as a new customer with a valid e-mail address that does not already exist in the customer database Expected result: the system accepts the registration and creates the account**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.5.3` · 原始解答：[p. 31](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=31)、[p. 32](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=32)

- **a)** 不正確。測試案例與在訂單歷史中檢視之前的訂單有關
- **b)** 不正確。測試案例與檢視之前的訂單有關
- **c)** 不正確。測試案例與在訂單歷史中檢視之前的訂單有關
- **d)** 正確。測試案例與註冊過程有關，使用者故事中沒有對此進行討論。 使用者故事是關於檢視之前的命令

## 第 30 題（1 Point）

原始題本：[p. 17](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=17)

### 題目

Your team follows the process that uses the DevOps delivery pipeline. The first three steps of this process are:

- **(1)** Code development
- **(2)** Submit code into a version control system and merge it into the “test” branch
- **(3)** Perform component testing for the submitted code

Which of the following is BEST suited to be the entry criterion for step (2) of this pipeline?

### 選項

- **A. Static analysis returns no high severity warnings for the submitted code**
- **B. System version control reports no conflicts when merging code into the “test” branch**
- **C. Component tests are compiled and ready to be executed**
- **D. Statement coverage is at least 80%**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-5.1.3` · 原始解答：[p. 32](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=32)

- **a)** 正確。這是在程式碼提交到版本控制之前可以(並且應該)檢查的東西
- **b)** 不正確。這是第(2)步完成後可以檢查的東西，因為合併衝突報告可以在程式碼提交併合併後完成
- **c)** 不正確。這更適合作為步驟(3)的入職標準
- **d)** 不正確。這更適合作為步驟(3)的退出標準

## 第 31 題（1 Point）

原始題本：[p. 17](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=17)

### 題目

You want to estimate the test effort for the new project using estimation based on ratios. You calculate the test-to-development effort ratio using averaged data for both development effort and test effort from four historical projects similar to the new one. The table shows this historical data.

| Project | Development effort ($) | Test effort ($) |
| --- | --- | --- |
| P1 | 800,000 | 40,000 |
| P2 | 1,200,000 | 130,000 |
| P3 | 600,000 | 70,000 |
| P4 | 1,000,000 | 120,000 |

The estimated development effort for the new project is \$800,000. What is your estimate of the test effort in this project?

### 選項

- **A. $40,000**
- **B. $80,000**
- **C. $81,250**
- **D. $82,500**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-5.1.4` · 原始解答：[p. 32](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=32)、[p. 33](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=33)

平均發展努力為90萬美元，平均試驗努力為90 000美元(從四個專案計算出)。 測試與發展努力的平均比率為1:10 (90,000美元:900,000美元),這意味著在歷史上，測試工作平均佔發展努力的10%。 因此，如果估計開發工作為80萬美元，估計測試工作為:10%*80萬美元=0.1美元*80萬美元=80萬美元。

因此:

- **a)** 不正確。
- **b)** 正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 32 題（1 Point）

原始題本：[p. 18](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=18)

### 題目

You are testing a web application that allows users to SEARCH for products, VIEW product details, ADD products to a shopping cart, and place an ORDER.

You have prepared the following seven test cases, all of which you want to execute. The tests should be executed in the best order, based on test priority.

| Test case | Test | Priority (1 = higher priority) |
| --- | --- | --- |
| TC1 | SEARCH for product A | 4 |
| TC2 | SEARCH for product B | 4 |
| TC3 | VIEW product A details | 3 |
| TC4 | VIEW product B details | 2 |
| TC5 | ADD product A to a shopping cart | 3 |
| TC6 | ADD product B to a shopping cart | 1 |
| TC7 | place an ORDER | 5 |

You also identified the following logical dependencies between test cases:

- SEARCH functionality must be tested before VIEW functionality can be tested.
- VIEW functionality must be tested before ADD functionality.
- ADD functionality must be tested before ORDER functionality.

Which test case should be executed as the fourth one?

### 選項

- **A. TC3**
- **B. TC1**
- **C. TC7**
- **D. TC2**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-5.1.5` · 原始解答：[p. 33](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=33)

邏輯上的依賴性意味著，在執行訂單前，每種產品都必須執行SEARCH → VEW → ADD. 在執行命令DER之前，您可以新增更多產品(使用相同的流量). 據此,TC1或TC2必須先被執行，否則無法取得進展。 首先應優先考慮VIEW和ADD產品B,因為它的測試案例(TC6,TC4)被賦予了更高的優先權。 因此，執行的前三個測試是TC2 - > TC4 - > 技術合作6

現在我們需要考慮是執行TC7,然後是產品A的全部流量，還是先執行產品A的TC. 如果TC7的優先權低於其他測試，應先進行測試。 因此，整個流量應為: TC2 - > TC4 - > TC6 - > TC1 - > TC3 - > TC5 - > TC7

- **a)** 不正確。TC1 必須在 TC 3 之前執行
- **b)** 正確。
- **c)** 不正確。如上所顯示,TC7是最後一個執行。
- **d)** 不正確。產品B必須在產品A之前執行

## 第 33 題（1 Point）

原始題本：[p. 18](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=18)

### 題目

According to the testing quadrants model, which of the following falls into quadrant Q1 (“technology facing” and “support the team”)?

### 選項

- **A. Usability testing**
- **B. Functional testing**
- **C. User acceptance testing**
- **D. Component integration testing**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-5.1.7` · 原始解答：[p. 33](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=33)、[p. 34](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=34)

- **a)** 不正確。可使用性測試是面臨對產品提出批評的測試的業務(問題3)。
- **b)** 不正確。功能測試是面臨測試的業務(問題2).
- **c)** 不正確。使用者驗收測試是面臨對產品進行批評的測試的業務(問題3).
- **d)** 正確。元件整合測試是面臨測試的技術，支援團隊(指導開發)(Q1).

## 第 34 題（1 Point）

原始題本：[p. 19](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=19)

### 題目

Given the following risks:

1. Ineffective loop implementation causes long system responses
2. Consumers change their preferences
3. Flooding of the server room
4. Patients above a certain age receive inaccurate reports

And the following mitigation activities:

- **A.** Risk acceptance
- **B.** Testing for performance efficiency
- **C.** Using boundary value analysis as the test technique
- **D.** Risk transfer

Which of the following BEST matches the risks with the mitigation activities?

### 選項

- **A. 1C, 2D, 3A, 4B**
- **B. 1B, 2D, 3A, 4C**
- **C. 1B, 2A, 3D, 4C**
- **D. 1C, 2A, 3D, 4B**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-5.2.4` · 原始解答：[p. 34](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=34)

考慮到所列每一種風險及其緩解:

- **1.** 長期系統響應(1)可在效能測試中測試(B).
- **2.** 消費者偏好的變化(2)通常超出我們的控制範圍，所以我們通常接受這種風險(A)
- **3.** 伺服器室被淹(3)會造成重大損失，因此我們應該透過購買保險單(D)等方式轉移風險。
- **4.** 超過一定年齡的病人收到不準確的報告(4起)表明存在潛在的邊界問題，透過BVA(C)等測試技術可以有效檢測到這個問題。

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 正確。風險和緩解的正確組合有:1B、2A、3D和4C。
- **d)** 不正確。

## 第 35 題（1 Point）

原始題本：[p. 19](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=19)

### 題目

Which of the following is a product quality metric?

### 選項

- **A. Mean time to failure**
- **B. Number of defects found**
- **C. Requirements coverage**
- **D. Defect detection percentage**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-5.3.1` · 原始解答：[p. 34](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=34)、[p. 35](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=35)

- **a)** 正確。產品品質衡量標準衡量品質特徵。 故障時間測量成熟度 所以它是衡量產品品質的尺度
- **b)** 不正確。這是缺陷衡量標準的例子，而不是產品品質衡量標準
- **c)** 不正確。這是覆蓋面衡量標準的例子，而不是產品品質衡量標準。
- **d)** 不正確。這是缺陷衡量標準的例子，而不是產品品質衡量標準

## 第 36 題（1 Point）

原始題本：[p. 19](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=19)

### 題目

You are a member of a test team located in North America, developing a product for a client located in Europe. The team is agile and follows the DevOps approach and uses a continuous integration/continuous delivery pipeline.

Which of the following is the LEAST effective way to communicate test progress to the customer?

### 選項

- **A. Face-to-face**
- **B. Dashboards**
- **C. Email**
- **D. Video conferencing**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-5.3.3` · 原始解答：[p. 35](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=35)

- **a)** 正確。客戶端位於不同的地點和時區，所以可能很難面對面溝通
- **b)** 不正確。任何使用者在任何時間通常都可以使用Dashboard,因此時區的差異不會像口頭，面對面的交流那樣多地阻礙通訊。
- **c)** 不正確。雖然歐美的時差是幾小時，這可能會造成一些不便，但肯定沒有面對面溝通那麼好。
- **d)** 不正確。視訊會議工具是一種方便的通訊手段。 雖然歐美在工作時間的溝通通常需要一方在很早或很晚的時間內進行接通，但這不像口頭的面對面溝通那樣不便。

## 第 37 題（1 Point）

原始題本：[p. 20](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=20)

### 題目

Which of the following BEST describes an example of how configuration management (CM) supports testing?

### 選項

- **A. Having the version number of the environment, the CM tool can retrieve the version numbers of libraries, stubs and drivers used in that environment**
- **B. Having a record of the values of the inputs, the CM tool can execute the test cases for these configurations and calculate the coverage**
- **C. Having data about the date of purchase of a software license, the CM tool automatically generates information about the fact that the product license is coming to an end**
- **D. Having the version number of the test case, the CM tool can automatically generate test data for this test case**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-5.4.1` · 原始解答：[p. 35](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=35)、[p. 36](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=36)

- **a)** 正確。對於一個複雜的配置專案(例如測試環境),配置管理(CM)記錄它包含的專案，它們的關係，以及版本
- **b)** 不正確。CM 工具不執行測試例，也不計算覆蓋範圍
- **c)** 不正確。CM 工具不是一個許可的管理工具
- **d)** 不正確。CM 工具不生成測試資料

## 第 38 題（1 Point）

原始題本：[p. 20](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=20)

### 題目

You are testing a sort function that gets a set of numbers as input and returns the same set of numbers sorted in ascending order. The log from the test execution looks as follows.

- Environment configuration: sort function build 2.002.2182, test case set: TCS-3, # of TCs: 5
- Test run ID: 736
- Start 12:43:21.003

| Time | Test case | Input | Output | Result |
| --- | --- | --- | --- | --- |
| 12:43:21.003 | TC1 | 3 | 3 | passed |
| 12:43:21.003 | TC2 | 3 11 6 5 | 3 5 6 11 | passed |
| 12:43:21.004 | TC3 | 8 7 3 7 1 | 1 3 7 8 | failed |
| 12:43:21.005 | TC4 | -2 -2 -2 -3 -3 | -3 -2 | failed |
| 12:43:21.005 | TC5 | 0 -2 0 3 4 4 | -2 0 3 4 | failed |

- End 12:43:21.005
- Total time of test cycle: 0:00:00.002

Which of the following provides the BEST description of the failure that can be used in a defect report?

### 選項

- **A. The system fails to sort several sets of numbers. Reference: TC3, TC4, TC5.**
- **B. The system seems to disregard duplicates while sorting. Reference: TC3, TC4, TC5.**
- **C. The system fails to sort negative numbers. Reference: TC4, TC5.**
- **D. TC3, TC4 and TC5 have defects (duplicate input data) and should be corrected.**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-5.5.1` · 原始解答：[p. 36](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=36)

- **a)** 不正確。雖然句子是真的，但並沒有為開發者提供多少價值
- **b)** 正確。從測試結果來看，系統似乎忽略了重複和排序列表忽略了重複。 這也許是TC3,TC4,TC5中失敗的原因。 這類資訊可能有助於開發者找到缺陷並更高效地加以修復
- **c)** 不正確。系統在對負數進行排序時不會失敗。 問題在於忽略重複
- **d)** 不正確。TC3、TC4和TC5測試案例失敗,

## 第 39 題（1 Point）

原始題本：[p. 21](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=21)

### 題目

Given the following descriptions:

1. Support workflow tracking
2. Facilitate communication
3. Virtual machines
4. Support reviews

And the following test tool categories:

- **A.** Static testing tools
- **B.** Tools supporting scalability and deployment standardization
- **C.** DevOps tools
- **D.** Collaboration tools

Which of the following BEST matches the descriptions and categories?

### 選項

- **A. 1A, 2B, 3C, 4D**
- **B. 1B, 2D, 3C, 4A**
- **C. 1C, 2D, 3B, 4A**
- **D. 1D, 2C, 3A, 4B**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-6.1.1` · 原始解答：[p. 36](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=36)、[p. 37](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=37)

考慮到所列工具的每個類別及其說明:A. Static測試工具 - 支援測試者進行審查和靜態分析 (4) B. 支援可伸縮性和部署標準化的工具 - 例如虛擬機器，集裝箱化工具 (3) C.  DevOps 工具 - 支援 DevOps 交付管道，工作流程跟蹤，自動構建流程，連續整合/連續提供( CI/CD ) (1) D. 協作工具 - 為通訊提供便利 (2)

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 正確。正確的匹配是:1C,2D,3B,4A
- **d)** 不正確。

## 第 40 題（1 Point）

原始題本：[p. 21](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Questions_v1.7.pdf#page=21)

### 題目

Which of the following is MOST likely to be a benefit of test automation?

### 選項

- **A. It provides coverage measures that are too complicated for humans to derive**
- **B. It shares responsibility for the testing with the tool vendor**
- **C. It removes the need for critical thinking when analyzing test results**
- **D. It generates test cases from an analysis of the program code**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-6.2.1` · 原始解答：[p. 37](../materials/sample-exams/set-b/ISTQB_CTFL_Sample_Exam_B_Answers_v1.7.pdf#page=37)

- **a)** 正確。測試自動化可以提供過於複雜的措施，人類無法從中獲取，比如白盒測試覆蓋措施，除了最無關緊要的程式碼
- **b)** 不正確。透過使用測試工具，測試的責任不與工具供應商分擔，因為供應商不參與測試，而測試者的責任在於測試者。 唯一可以分配給工具供應商的責任是，該工具未能如預期的那樣發揮作用，並提供了不正確的測試結果
- **c)** 不正確。測試者在分析測試結果中的異常情況時仍然需要運用批判性思維來確定其可能的原因
- **d)** 不正確。無論是測試者還是工具，都無法簡單地透過對程式程式碼的分析生成測試案例，因為程式碼是執行的，並且沒有提供預期結果的資訊，而這需要來自測試基礎的另一部分，例如設計規格。
