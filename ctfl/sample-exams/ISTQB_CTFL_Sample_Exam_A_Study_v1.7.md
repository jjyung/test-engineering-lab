# CTFL Set A（v1.7）逐題解析

來源：ISTQB® 官方[題本](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf)與[解答](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf)。題目與選項保留英文，詳解為繁體中文機器翻譯；需要看圖的題目附有原始題本的 PDF 頁碼連結。

## 第 1 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=8)

### 題目

Which of the following statements describe a valid test objective?

### 選項

- **A. To prove that there are no unfixed defects in the system under test**
- **B. To prove that there will be no failures after the implementation of the system into production**
- **C. To reduce the risk level of the test object and to build confidence in the quality level**
- **D. To verify that there are no untested combinations of inputs**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-1.1.1` · 原始解答：[p. 8](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=8)

- **a)** 不正確。無法證明正在測試的系統已不存在缺陷。 見測試原則1
- **b)** 不正確。見檢驗原則7
- **c)** 正確。測試發現缺陷和故障，降低了風險水平，同時提高了對測試對象品質水平的信心
- **d)** 不正確。無法測試所有輸入的組合(見測試原則2)

## 第 2 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=8)

### 題目

Which of the following options shows an example of test activities that contribute to success?

### 選項

- **A. Having testers involved during various software development lifecycle (SDLC) activities will help to detect defects in work products**
- **B. Testers try not to disturb the developers while coding, so that the developers write better code**
- **C. Testers collaborating with end users help to improve the quality of defect reports during component integration and system testing**
- **D. Certified testers will design much better test cases than non-certified testers**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-1.2.1` · 原始解答：[p. 8](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=8)、[p. 9](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=9)

- **a)** 正確。重要的是測試者從軟體開發生命週期( SDLC )一開始就參與其中。 它將增進對設計決定的理解並及早發現缺陷。
- **b)** 不正確。開發者和測試者將更加了解對方的工作產品以及如何測試程式碼
- **c)** 不正確。終端使用者不會幫助測試者提高缺陷報告的品質;此外，使用者通常不會參與整合測試等低水平的測試層級。
- **d)** 不正確。認證並不意味著測試者在測試設計上會更好

## 第 3 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=8)

### 題目

You have been assigned as a tester to a team producing a new system incrementally. You have noticed that no changes have been made to the existing regression test cases for several iterations and no new regression defects were identified. Your manager is happy, but you are not. Which testing principle explains your skepticism?

### 選項

- **A. Tests wear out**
- **B. Absence-of-defects fallacy**
- **C. Defects cluster together**
- **D. Exhaustive testing is impossible**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-1.3.1` · 原始解答：[p. 9](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=9)

- **a)** 正確。這一原則意味著，如果同樣的測試反覆重複，最終這些測試不再發現任何新的缺陷。 這可能是為什麼 測試都透過 在這個釋出
- **b)** 不正確。這一原則提到一種錯誤的信念，即只要發現和糾正大量的缺陷，就能確保一個系統的成功。
- **c)** 不正確。這一原則說，少量元件通常包含大部分缺陷
- **d)** 不正確。這一原則規定，測試所有投入和先決條件的組合是不可行的。

## 第 4 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=9)

### 題目

You work in a team that develops a mobile application for food ordering. In the current iteration the team decided to implement the payment functionality.

Which of the following activities is a part of test analysis?

### 選項

- **A. Estimating that testing the integration with the payment service will take 8 person-days**
- **B. Deciding that the team should test if it is possible to properly share payment between many users**
- **C. Using boundary value analysis (BVA) to derive the test data for the test cases that check the correct payment processing for the minimum allowed amount to be paid**
- **D. Analyzing the discrepancy between the actual result and expected result after executing a test case that checks the process of payment with a credit card, and reporting a defect**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-1.4.1` · 原始解答：[p. 9](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=9)、[p. 10](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=10)

- **a)** 不正確。估計測試工作是測試規劃的一部分
- **b)** 正確。這是確定測試條件的一個例子 這是測試分析的一部分
- **c)** 不正確。利用測試技術獲取覆蓋專案是測試設計的一部分
- **d)** 不正確。動態測試過程中發現的報告缺陷是測試執行的一部分

## 第 5 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=9)

### 題目

Which of the following factors have a SIGNIFICANT influence on the test approach?

- **i.** The SDLC
- **ii.** The number of defects detected in previous projects
- **iii.** The identified product risks
- **iv.** New regulatory requirements forcing formal white-box testing
- **v.** The test environment setup

### 選項

- **A. i, ii have significant influence**
- **B. i, iii, iv have significant influence**
- **C. ii, iv, v have significant influence**
- **D. iii, v have significant influence**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-1.4.2` · 原始解答：[p. 10](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=10)

- **i.** 沒錯  SDLC 對測試方法有影響
- **ii.** 這是虛假的。 以往專案中發現的缺陷數目可能具有一定影響，但這不如一、三和四大。
- **iii.** 沒錯 已查明的產品風險是影響測試方法的最重要因素之一
- **iv.** 沒錯 監管要求是影響測試方法的重要因素
- **v.** 這是虛假的。 試驗環境對試驗方法沒有重大影響

因此:

- **a)** 不正確。
- **b)** 正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 6 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=9)

### 題目

Which TWO of the following tasks belong MAINLY to a testing role?

### 選項

- **A. Configure test environments**
- **B. Maintain the product backlog**
- **C. Design solutions to new requirements**
- **D. Create the test plan**
- **E. Analyze the test basis**

Select TWO options.

### 答案詳解

**正確答案：A, E** · Learning Objective：`FL-1.4.5` · 原始解答：[p. 10](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=10)、[p. 11](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=11)

- **a)** 正確。由測試者完成
- **b)** 不正確。產品積壓由產品所有人建造和維護
- **c)** 不正確。由開發團隊完成
- **d)** 不正確。這是一個管理角色
- **e)** 正確。這項工作由試驗者完成，因為技術任務是作為試驗分析的一部分。

## 第 7 題（1 Point）

原始題本：[p. 10](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=10)

### 題目

Which of the following skills (i-v) are the MOST important skills of a tester?

- **i.** Having domain knowledge
- **ii.** Creating a product vision
- **iii.** Being a good team player
- **iv.** Planning and organizing the work of the team
- **v.** Critical thinking

### 選項

- **A. ii and iv are important**
- **B. i, iii and v are important**
- **C. i, ii and v are important**
- **D. iii and iv are important**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-1.5.1` · 原始解答：[p. 11](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=11)

- **i.** 沒錯 擁有域名知識是一個重要的測試技能
- **ii.** 這是虛假的。 這是企業分析師和企業代表的任務
- **iii.** 沒錯 做一個好球員是一個重要的技能
- **iv.** 這是虛假的。 規劃並組織團隊的工作是測試經理的任務，或者主要是在Agile軟體開發專案中，是整個團隊，而不僅僅是測試者的任務。
- **v.** 沒錯 關鍵思維是測試者最重要的技能之一

因此:

- **a)** 不正確。
- **b)** 正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 8 題（1 Point）

原始題本：[p. 10](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=10)

### 題目

How is the whole team approach present in the interactions between testers and business representatives?

### 選項

- **A. Business representatives decide on test automation approaches**
- **B. Testers help business representatives to define a test strategy**
- **C. Business representatives are not part of the whole team approach**
- **D. Testers help business representatives to create suitable acceptance tests**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-1.5.2` · 原始解答：[p. 11](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=11)

- **a)** 不正確。測試自動化方法由測試者在開發者和企業代表的幫助下定義
- **b)** 不正確。測試策略是與開發者合作決定的
- **c)** 不正確。測試者、開發者和商業代表是整個團隊辦法的一部分
- **d)** 正確。測試者將與企業代表密切合作，確保達到預期的品質水平。 這包括支援和與它們合作，幫助它們建立適當的接受測試。

## 第 9 題（1 Point）

原始題本：[p. 10](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=10)

### 題目

Consider the following rule: “for every SDLC activity there is a corresponding test activity”. In which SDLC models does this rule hold?

### 選項

- **A. Only in sequential development models**
- **B. Only in iterative development models**
- **C. Only in iterative and incremental development models**
- **D. In sequential, incremental, and iterative development models**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-2.1.2` · 原始解答：[p. 11](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=11)、[p. 12](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=12)

- **a)** 不正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 正確。此規則適用於所有  SDLC  型號

## 第 10 題（1 Point）

原始題本：[p. 11](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=11)

### 題目

Which of the following statements BEST describes the acceptance test-driven development (ATDD) approach?

### 選項

- **A. In ATDD, acceptance criteria are typically created based on the given/when/then format**
- **B. In ATDD, test cases are mainly created at component testing and are code-oriented**
- **C. In ATDD, tests are created, based on acceptance criteria to drive the development of the related software**
- **D. in ATDD, tests are based on the desired behavior of the software, which makes it easier for team members to understand them**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-2.1.3` · 原始解答：[p. 12](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=12)

- **a)** 不正確。它更常被用於行為驅動的發展( BDD )中。
- **b)** 不正確。這是對試驗驅動開發( TDD )的描述。
- **c)** 正確。在 acceptance test-driven development ( ATDD )測試中，從驗收標準中寫入作為設計過程的一部分。
- **d)** 不正確。用於 BDD

## 第 11 題（1 Point）

原始題本：[p. 11](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=11)

### 題目

Which of the following is NOT an example of the shift-left approach?

### 選項

- **A. Reviewing the user requirements before they are formally accepted by the stakeholders**
- **B. Writing a component test before the corresponding code is written**
- **C. Executing a performance efficiency test for a component during component testing**
- **D. Writing a test script before setting up the configuration management process**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-2.1.5` · 原始解答：[p. 12](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=12)

- **a)** 不正確。早期審查是左轉辦法的一個例子
- **b)** 不正確。TDD 是左轉方法的例子
- **c)** 不正確。早期非功能測試是左轉方法的一例
- **d)** 正確。測試指令碼應服從配置管理，因此在建立此程序之前建立測試指令碼毫無意義

## 第 12 題（1 Point）

原始題本：[p. 11](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=11)

### 題目

Which of the arguments below would you use to convince your manager to organize retrospectives at the end of each release cycle?

### 選項

- **A. Retrospectives are very popular these days and clients would appreciate it if we added them to our processes**
- **B. Organizing retrospectives will save the organization money because without them end user representatives do not provide immediate feedback about the product**
- **C. Process weaknesses identified during the retrospective can be analyzed and serve as a to do list for the organization’s continuous process improvement program**
- **D. Retrospectives embrace five values including courage and respect, which are crucial to maintain continuous improvement in the organization**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-2.1.6` · 原始解答：[p. 12](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=12)、[p. 13](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=13)

- **a)** 不正確。追溯對查明改進機會更有用，對客戶沒有多大意義
- **b)** 不正確。反省的目的不是收集產品反饋，而是收集過程反饋。 此外，回顧是小組的內部活動，不應包括終端使用者代表
- **c)** 正確。在適當開展後續活動時，定期進行追溯，對不斷改進發展和測試至關重要
- **d)** 不正確。勇氣和尊重是極端方案擬訂的價值，與回顧無關

## 第 13 題（1 Point）

原始題本：[p. 12](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=12)

### 題目

Which types of failures (1-4) fit which test levels (A-D) BEST?

1. Failures in system behavior as it deviates from the user’s business needs
2. Failures in communication between components
3. Failures in logic in the code
4. Failures in not correctly implemented business rules

- **A.** Component testing
- **B.** Component integration testing
- **C.** System testing
- **D.** Acceptance testing

### 選項

- **A. 1D, 2B, 3A, 4C**
- **B. 1D, 2B, 3C, 4A**
- **C. 1B, 2A, 3D, 4C**
- **D. 1C, 2B, 3A, 4D**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-2.2.1` · 原始解答：[p. 13](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=13)

考慮到:

- **項目：** 驗收測試的測試依據是使用者的業務需要(1D)
- **項目：** 在元件整合測試中測試元件之間的通訊(2B)
- **項目：** 在元件測試( 3A) 中可發現邏輯失敗
- **項目：** 業務規則是系統測試(4C)的測試基礎。

因此:

- **a)** 正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 14 題（1 Point）

原始題本：[p. 12](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=12)

### 題目

You are testing a user story with three acceptance criteria: AC1, AC2 and AC3. AC1 is covered by test case TC1, AC2 by TC2, and AC3 by TC3. The test execution history had three test runs on three consecutive versions of the software as follows:

| Test case | Execution 1 | Execution 2 | Execution 3 |
| --- | --- | --- | --- |
| TC1 | (1) Failed | (4) Passed | (7) Passed |
| TC2 | (2) Passed | (5) Failed | (8) Passed |
| TC3 | (3) Failed | (6) Failed | (9) Passed |

Tests are repeated once you are informed that all defects found in the test run are corrected and a new version of the software is available.

Which of the above tests are executed as regression tests?

### 選項

- **A. Only 4, 7, 8, 9**
- **B. Only 5, 7**
- **C. Only 4, 6, 8, 9**
- **D. Only 5, 6**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-2.2.3` · 原始解答：[p. 13](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=13)、[p. 14](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=14)

因為TC1和TC3在執行1中失敗了(即測試(1)和測試(3)),測試(4)和測試(6)是確認測試。 由於TC2和TC3在執行2(即測試(5)和(6))中失敗，測試(8)和測試(9)也是確認測試。 TC2在"執行一"(即測試(2))中透過，因此測試(5)是一種回歸測試。 TC1在"執行2"(即測試(4))中被透過，因此測試(7)也是一個回歸測試。

因此:

- **a)** 不正確。
- **b)** 正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 15 題（1 Point）

原始題本：[p. 13](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=13)

### 題目

Which of the following is NOT a benefit of static testing?

### 選項

- **A. Having less expensive defect management due to the ease of detecting defects later in the SDLC**
- **B. Fixing defects found during static testing is generally much less expensive than fixing defects found during dynamic testing**
- **C. Finding coding defects that might not have been found by only performing dynamic testing**
- **D. Detecting gaps and inconsistencies in requirements**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-3.1.2` · 原始解答：[p. 14](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=14)

- **a)** 正確。缺陷管理不減成本。 稍後在 SDLC 中發現並修復缺陷的成本更高
- **b)** 不正確。這是靜態測試的好處
- **c)** 不正確。這是靜態測試的好處
- **d)** 不正確。這是靜態測試的好處

## 第 16 題（1 Point）

原始題本：[p. 13](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=13)

### 題目

Which of the following is a benefit of early and frequent feedback?

### 選項

- **A. It improves the test process for future projects**
- **B. It forces customers to prioritize their requirements based on agreed risks**
- **C. It provides a measure for the quality of changes**
- **D. It helps avoid requirements misunderstandings**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-3.2.1` · 原始解答：[p. 14](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=14)、[p. 15](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=15)

- **a)** 不正確。反饋可以改進測試過程，但如果人們只想改進未來的專案，反饋就不必提前或頻繁提出
- **b)** 不正確。反饋不用於確定要求的優先次序
- **c)** 不正確。沒有任何衡量變化品質的建議方法。 此外，這不是第3.2.1節提到的及早反饋的好處之一。
- **d)** 正確。及早和經常反饋可以防止對要求的誤解

## 第 17 題（1 Point）

原始題本：[p. 13](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=13)

### 題目

The reviews being used in your organization have the following attributes:

- There is the role of a scribe
- The main purpose is to evaluate quality
- The meeting is led by the author of the work product
- There is individual preparation
- A review report is produced

Which of the following review types is MOST likely being used?

### 選項

- **A. Informal review**
- **B. Walkthrough**
- **C. Technical review**
- **D. Inspection**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-3.2.4` · 原始解答：[p. 15](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=15)

考慮到屬性:

- **項目：** 指定進行走過、技術審查和檢查;因此，正在進行的審查不能是非正式審查
- **項目：** 評估品質是走出去最重要的目標之一
- **項目：** 這不允許進行檢查，通常在技術審查中也不允許。 行走過程中需要一名主持人，並允許進行非正式審查
- **項目：** 所有型別的審評可包括單獨的準備(甚至非正式審評)
- **項目：** 所有型別的審評都可以產生審評報告，儘管非正式審評不需要檔案

因此:

- **a)** 不正確。
- **b)** 正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 18 題（1 Point）

原始題本：[p. 13](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=13)

### 題目

Which of these statements is NOT a factor that contributes to successful reviews?

### 選項

- **A. Participants should dedicate adequate time for the review**
- **B. Splitting large work products into small parts to make the required effort less intense**
- **C. Participants should avoid behaviors that might indicate boredom, exasperation, or hostility to other participants**
- **D. Failures found should be acknowledged, appreciated, and handled objectively**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-3.2.5` · 原始解答：[p. 15](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=15)、[p. 16](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=16)

- **a)** 不正確。個人時間充足是一個成功因素
- **b)** 不正確。將工作產品分成小部分是一個成功因素
- **c)** 不正確。避免可能表明無聊、憤怒等行為是成功因素
- **d)** 正確。在審查期間，人們可以發現缺陷，而不是失敗

## 第 19 題（1 Point）

原始題本：[p. 14](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=14)

### 題目

Which of the following is a characteristic of experience-based test techniques?

### 選項

- **A. Test cases are created based on detailed design information**
- **B. Items tested within the interface code section are used to measure coverage**
- **C. The test techniques heavily rely on the tester’s knowledge of the software and the business domain**
- **D. The test cases are used to identify deviations from the requirements**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-4.1.1` · 原始解答：[p. 16](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=16)、[p. 17](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=17)

- **a)** 不正確。這是白盒測試技術的共同特徵。 測試條件，測試案例，測試資料來源於可能包括程式碼，軟體架構，詳細設計，或軟體結構的任何其他資訊來源的測試基礎。
- **b)** 不正確。這是白盒測試技術的共同特徵。 覆蓋範圍根據選定結構內測試的專案和測試技術進行衡量
- **c)** 正確。這是基於經驗的測試技術的共同特徵。 這種知識和經驗包括軟體的預期使用、其環境、可能的缺陷以及這些缺陷的分佈，用以界定測試
- **d)** 不正確。這是黑盒測試技術的共同特徵。 測試案例可用於發現要求內的差距和要求的執行情況，以及偏離要求的情況

## 第 20 題（1 Point）

原始題本：[p. 14](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=14)

### 題目

You are testing a simplified apartment search form which has only two search criteria:

- floor (with three possible options: ground floor; first floor; second or higher floor)
- garden type (with three possible options: no garden; small garden; large garden)

Each of the apartment on the ground floor has a garden, apartments on higher floors don’t. The form has a built-in validation mechanism that will not allow you to use the search criteria which violate this rule.

Each test has two input values: floor and garden type. You want to apply equivalence partitioning (EP) to cover each floor and each garden type in your tests.

What is the minimal number of test cases to achieve 100% EP coverage for valid partitions?

### 選項

- **A. 3**
- **B. 4**
- **C. 5**
- **D. 6**

Select ONE option

### 答案詳解

**正確答案：B** · Learning Objective：`FL-4.2.1` · 原始解答：[p. 17](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=17)、[p. 18](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=18)

提綱中將問題所述情況稱為“每一選擇”涵蓋範圍。

“小花園”和“大花園”只能是“地上樓”,所以我們需要兩個“地上樓”的試驗箱，它覆蓋這兩個“花園型別”分割槽。 我們需要另外兩個測試案例，以涵蓋另外兩個“地上”分割槽。 其餘的“花園型別”的“無花園”分割槽由這些試驗所覆蓋。 共需要4個試驗病例: TC1(地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上地上

因此:

- **a)** 不正確。
- **b)** 正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 21 題（1 Point）

原始題本：[p. 15](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=15)

### 題目

You are testing a system that calculates the final course grade for a given student.

The final grade is assigned based on the final result, according to the following rules:

- 0 – 50 points: failed
- 51 – 60 points: fair
- 61 – 70 points: satisfactory
- 71 – 80 points: good
- 81 – 90 points: very good
- 91 – 100 points: excellent

You have prepared the following set of test cases:

| Test case | Final result | Final grade |
| --- | --- | --- |
| TC1 | 91 | excellent |
| TC2 | 50 | failed |
| TC3 | 81 | very good |
| TC4 | 60 | fair |
| TC5 | 70 | satisfactory |
| TC6 | 80 | good |

What is the 2-value boundary value analysis (BVA) coverage for the final result that is achieved with the existing test cases?

### 選項

- **A. 50%**
- **B. 60%**
- **C. 33.3%**
- **D. 100%**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-4.2.2` · 原始解答：[p. 18](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=18)

最終結果值有12個邊界值:0,50,51,60,61,70,71,80,81,90,91和100. 試驗病例包括其中6個(TC1–91,TC2–50,TC3–81,TC4–60,TC5–70和TC7–51). 因此，測試案例涵蓋6/12=50%。

因此:

- **a)** 正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 22 題（1 Point）

原始題本：[p. 16](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=16)

### 題目

Your favorite bicycle daily rental store has just introduced a new Customer Relationship Management system and asked you, one of their most loyal members, to test it.

The implemented features are as follows:

- Anyone can rent a bicycle, but members receive a 20% discount
- However, if the return deadline is missed, the discount is no longer available
- After 15 rentals, members get a gift: a T-Shirt

Decision table describing the implemented features looks as follows:

| Conditions | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Being a member | T | T | T | T | F | F | F | F |
| Missed deadline | T | F | T | F | T | F | F | T |
| 15th rental | F | F | T | T | F | F | T | T |
| **Actions** |  |  |  |  |  |  |  |  |
| 20% discount |  | X |  | X |  |  |  |  |
| Gift T-Shirt |  |  | X | X |  |  |  | X |

Based ONLY on the feature description of the Customer Relationship Management system, which of the above rules describes an impossible situation?

### 選項

- **A. R4**
- **B. R2**
- **C. R6**
- **D. R8**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.2.3` · 原始解答：[p. 18](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=18)、[p. 19](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=19)

- **a)** 不正確。15輛腳踏車租了之後，沒有錯過最後期限的成員可以得到折扣和禮物T-Shirt
- **b)** 不正確。沒有錯過最後期限的會員可以得到折扣，但是沒有禮物T-Shirt,直到他們租了腳踏車15次
- **c)** 不正確。非成員國即使沒有錯過最後期限，也不能得到折扣
- **d)** 正確。作為同樣錯過了最後期限的非會員，沒有折扣，但只有會員才能得到禮物T-Shirt. 因此，這一行動是不正確的

## 第 23 題（1 Point）

原始題本：[p. 16](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=16)

### 題目

You test a system whose lifecycle is modeled by the state transition diagram shown below. The system starts in the INIT state and ends its operation in the OFF state.

[查看題圖（原始題本）](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=16)

What is the MINIMAL number of test cases to achieve valid transitions coverage?

### 選項

- **A. 4**
- **B. 2**
- **C. 7**
- **D. 3**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.2.4` · 原始解答：[p. 19](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=19)

“試驗”和“錯誤”過渡不能在一個試驗情況下發生。 兩者的“平穩”過渡也不能實現。 這意味著我們至少需要三個測試案例來實現過渡覆蓋。 例如:TC1:測試，完成TC2:執行，出錯，完成TC3:執行，暫停，恢復，暫停，完成

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 正確。

## 第 24 題（1 Point）

原始題本：[p. 17](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=17)

### 題目

Your test suite achieved 100% statement coverage. What is the consequence of this fact?

### 選項

- **A. Each instruction in the code that contains a defect has been executed at least once**
- **B. Any test suite containing more test cases than your test suite will also achieve 100% statement coverage**
- **C. Each path in the code has been executed at least once**
- **D. Every combination of input values has been tested at least once**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-4.3.1` · 原始解答：[p. 19](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=19)、[p. 20](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=20)

- **a)** 正確。由於實現了100%的 statement coverage,每個報表，包括有缺陷的報表，必須至少執行和評估一次
- **b)** 不正確。覆蓋範圍取決於測試的內容，而不是測試病例的數量。 例如，對於程式碼"if (x==0)y=1",一個測試案例(x=0)實現100%的 statement coverage,但兩個測試案例(x=1)和(x=2)加在一起只實現50%的 statement coverage
- **c)** 不正確。如果程式碼中存在迴圈，可能存在無限數量的可能路徑，所以不可能執行程式碼中所有可能的路徑。
- **d)** 不正確。疲勞測試是不可能的(見教學大綱中七個測試原則部分). 例如，對於程式碼“ 輸入x; 列印x”, 任意x 的任何單一測試都實現100%  statement coverage, 但包含一個輸入值

## 第 25 題（1 Point）

原始題本：[p. 17](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=17)

### 題目

Which of the following is NOT true for white-box testing?

### 選項

- **A. During white-box testing the entire software implementation is considered**
- **B. White-box coverage metrics can help identify additional tests to increase code coverage**
- **C. White-box test techniques can be used in static testing**
- **D. White-box testing can help identify gaps in requirements implementation**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.3.3` · 原始解答：[p. 20](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=20)

- **a)** 不正確。白盒測試技術的基本優點是測試時會考慮整個軟體的應用。
- **b)** 不正確。白盒覆蓋措施為覆蓋提供了客觀尺度，並提供了必要的資訊，以便進行更多的測試，擴大覆蓋範圍
- **c)** 不正確。白盒測試技術可用於進行評審(靜態測試).
- **d)** 正確。這就是白盒測試技術的弱點。 它們無法識別缺失的實現，因為它們完全基於測試對象結構，而不是要求規格

## 第 26 題（1 Point）

原始題本：[p. 17](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=17)

### 題目

Which of the following BEST describes the concept behind error guessing?

### 選項

- **A. Error guessing involves using your knowledge and experience of defects found in the past and typical errors made by developers**
- **B. Error guessing involves using your personal experience of development and the errors you made as a developer**
- **C. Error guessing requires you to imagine that you are the user of the test object and to guess errors the user could make interacting with it**
- **D. Error guessing requires you to rapidly duplicate the development task to identify the sort of errors a developer might make**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-4.4.1` · 原始解答：[p. 20](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=20)、[p. 21](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=21)

- **a)** 正確。error guessing 背後的基本概念是測試者試圖根據過去的經驗(有時還有核對表)猜測開發者可能犯了什麼錯誤以及測試對象可能有什麼缺陷。
- **b)** 不正確。雖然曾經是開發者的測試者在進行 error guessing 時可能利用個人經驗幫助他們，但測試技術並非基於之前的發展知識。
- **c)** 不正確。Error guessing  不是用來猜測使用者如何無法與測試對象互動的可用技術
- **d)** 不正確。分散開發任務有多個缺陷，使其不切實際，例如測試者擁有與開發者相當的技能，以及進行開發的時間等。 這不是 error guessing

## 第 27 題（1 Point）

原始題本：[p. 17](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=17)

### 題目

In your project there has been a delay in the release of a brand-new application and test execution started late, but you have very detailed domain knowledge and good analytical skills. The full list of requirements has not yet been shared with the team, but management is asking for some test results to be presented.

Which test technique fits BEST in this situation?

### 選項

- **A. Checklist-based testing**
- **B. Error guessing**
- **C. Exploratory testing**
- **D. Branch testing**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-4.4.2` · 原始解答：[p. 21](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=21)

- **a)** 不正確。這是新產品 您可能還沒有核對表，由於缺少要求，測試條件可能不明
- **b)** 不正確。這是新產品 您可能沒有足夠的資訊來作出正確的錯誤猜測
- **c)** 正確。當已知的規格很少和(或)測試時間緊迫時, Exploratory testing 最有用
- **d)** 不正確。部門測試很耗時，你的管理層正在詢問一些測試結果。 而且，分支測試不涉及域知識

## 第 28 題（1 Point）

原始題本：[p. 18](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=18)

### 題目

Which of the following BEST describes the way acceptance criteria can be documented?

### 選項

- **A. Performing retrospectives to determine the actual needs of the stakeholders regarding a given user story**
- **B. Using the given/when/then format to describe an example test condition related to a given user story**
- **C. Using verbal communication to reduce the risk of misunderstanding the acceptance criteria by others**
- **D. Documenting risks related to a given user story in a test plan to facilitate the risk-based testing of a given user story**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-4.5.2` · 原始解答：[p. 21](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=21)

- **a)** 不正確。追溯法用於總結經驗教訓並改進開發和測試過程，而不是記錄接受標準
- **b)** 正確。這是檔案接受標準的標準
- **c)** 不正確。口頭交流不允許將接受標準作為使用者故事(3C模式中的 " 卡 " 方面)的一部分進行實際記錄
- **d)** 不正確。接受標準與使用者的故事有關，而不是測試計劃。 另外，接受標準是決定使用者故事是否完整所必須滿足的條件。 風險不是這種情況

## 第 29 題（1 Point）

原始題本：[p. 18](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=18)

### 題目

Consider the following user story:

> As an Editor\
> I want to review content before it is published\
> so that I can ensure the grammar is correct

and its acceptance criteria:

- The user can log in to the content management system with "Editor" role
- The editor can view existing content pages
- The editor can edit the page content
- The editor can add markup comments
- The editor can save changes
- The editor can reassign to the "content owner" role to make updates

Which of the following is the BEST example of an ATDD test for this user story?

### 選項

- **A. Test if the editor can save the document after edit the page content**
- **B. Test if the content owner can log in and make updates to the content**
- **C. Test if the editor can schedule the edited content for publication**
- **D. Test if the editor can reassign to another editor to make updates**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-4.5.3` · 原始解答：[p. 21](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=21)、[p. 22](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=22)

- **a)** 正確。這個測試包括兩個接受標準:一個是關於編輯文件，另一個是關於儲存更改
- **b)** 不正確。接受標準包括編輯活動，而不是內容所有者活動
- **c)** 不正確。將編輯後的內容安排在出版物上可能是一個很好的特點，但它沒有包括在接受標準中
- **d)** 不正確。接受標準說明將編輯器重新分配給內容所有者而不是另一個編輯器

## 第 30 題（1 Point）

原始題本：[p. 18](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=18)

### 題目

How do testers add value to iteration and release planning?

### 選項

- **A. Testers determine the priority of the user stories to be developed**
- **B. Testers focus only on the functional aspects of the system to be tested**
- **C. Testers participate in the detailed risk identification and risk assessment of user stories**
- **D. Testers guarantee the release of high-quality software through early test design during the release planning**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-5.1.2` · 原始解答：[p. 22](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=22)

- **a)** 不正確。使用者故事的優先事項由企業代表與發展團隊共同確定
- **b)** 不正確。測試者注重待測試系統的功能和非功能方面
- **c)** 正確。根據教學大綱，這是測試者增加重複和釋放計劃價值的方法之一
- **d)** 不正確。早期的測試設計不是釋出計劃的一部分。 早期測試設計不會自動保證品質軟體的釋出

## 第 31 題（1 Point）

原始題本：[p. 19](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=19)

### 題目

Which TWO of the following options are the exit criteria for testing a system?

### 選項

- **A. Test environment readiness**
- **B. The ability to log in to the test object by the tester**
- **C. Estimated defect density is reached**
- **D. Requirements are translated into given/when/then format**
- **E. Regression tests are automated**

Select TWO options.

### 答案詳解

**正確答案：C, E** · Learning Objective：`FL-5.1.3` · 原始解答：[p. 22](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=22)

- **a)** 不正確。測試環境準備狀態是一項資源可用性標準;因此屬於進入標準
- **b)** 不正確。這是一個資源可用性標準;因此屬於入項標準
- **c)** 正確。估計缺陷密度是衡量勤勉程度的一種尺度，因此屬於退出標準。
- **d)** 不正確。將要求轉換成特定格式後產生可檢驗的要求;因此屬於入項標準
- **e)** 正確。回歸測試自動化是一項完成標準;因此屬於退出標準

## 第 32 題（1 Point）

原始題本：[p. 19](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=19)

### 題目

Your team uses the three-point estimation technique to estimate the test effort for a new high-risk feature. The following estimates were made:

- Most optimistic estimation: 2 person-hours
- Most likely estimation: 11 person-hours
- Most pessimistic estimation: 14 person-hours

What is the final estimate?

### 選項

- **A. 9 person-hours**
- **B. 14 person-hours**
- **C. 11 person-hours**
- **D. 10 person-hours**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-5.1.4` · 原始解答：[p. 22](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=22)、[p. 23](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=23)

在三分估計技術中:E=(樂觀+4*最可能+悲觀)/6 E=(2+(4*11)+14)/6=10

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 正確。

## 第 33 題（1 Point）

原始題本：[p. 19](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=19)

### 題目

You are testing a mobile application that allows users to find a nearby restaurant based on the type of food they want to eat. Consider the following list of test cases, priorities (i.e., a smaller number means a higher priority), and dependencies:

| Test case number | Test condition covered | Priority | Logical dependency |
| --- | --- | --- | --- |
| TC 001 | Select type of food | 3 | none |
| TC 002 | Select restaurant | 2 | TC 001 |
| TC 003 | Get direction | 1 | TC 002 |
| TC 004 | Call restaurant | 2 | TC 002 |
| TC 005 | Make reservation | 3 | TC 002 |

Which of the following test cases should be executed as the third one?

### 選項

- **A. TC 003**
- **B. TC 005**
- **C. TC 002**
- **D. TC 001**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-5.1.5` · 原始解答：[p. 23](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=23)

測試TC 001必須先來，然後是TC 002,以滿足依賴性。 之後,TC 003滿足優先順序，再接TC 004,再接TC 005.

因此:

- **a)** 正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 34 題（1 Point）

原始題本：[p. 20](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=20)

### 題目

Consider the following test categories (1-4) and agile testing quadrants (A-D):

1. Usability testing
2. Component testing
3. Functional testing
4. Reliability testing

- **A.** Agile testing quadrant Q1: technology facing, supporting the development team
- **B.** Agile testing quadrant Q2: business facing, supporting the development team
- **C.** Agile testing quadrant Q3: business facing, critique the product
- **D.** Agile testing quadrant Q4: technology facing, critique the product

How do the following test categories map onto the agile testing quadrants?

### 選項

- **A. 1C, 2A, 3B, 4D**
- **B. 1D, 2A, 3C, 4B**
- **C. 1C, 2B, 3D, 4A**
- **D. 1D, 2B, 3C, 4A**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-5.1.7` · 原始解答：[p. 23](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=23)

考慮到:

- **項目：** 可使用性測試在Q3(1-C)中
- **項目：** 元件測試在Q1(2-A)中
- **項目：** 功能測試在Q2(3-B)中
- **項目：** 可靠性測試在Q4(4-D)中

因此:

- **a)** 正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 35 題（1 Point）

原始題本：[p. 20](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=20)

### 題目

During a risk analysis the following risk was identified and assessed:

- Risk: Response time is too long to generate a report
- Risk likelihood: medium; risk impact: high
- Response to risk:
  - An independent test team performs performance efficiency testing during system testing
  - A selected sample of end users performs alpha testing and beta testing before the release

What measure is proposed to be taken in response to this analyzed risk?

### 選項

- **A. Risk acceptance**
- **B. Contingency plan**
- **C. Risk mitigation**
- **D. Risk transfer**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-5.2.4` · 原始解答：[p. 23](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=23)、[p. 24](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=24)

- **a)** 不正確。我們不接受風險;建議採取具體行動
- **b)** 不正確。未提出應急計劃
- **c)** 正確。建議的行動與測試有關，測試是一種減少風險的形式
- **d)** 不正確。風險沒有轉移而是減輕

## 第 36 題（1 Point）

原始題本：[p. 21](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=21)

### 題目

Which work product can be used by an agile team to show the amount of work that has been completed and the amount of total work remaining for a given iteration?

### 選項

- **A. Acceptance criteria**
- **B. Defect report**
- **C. Test completion report**
- **D. Burndown chart**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-5.3.3` · 原始解答：[p. 24](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=24)

- **a)** 不正確。接受標準是用來決定使用者故事是否準備好的條件。 他們不能顯示工作進展
- **b)** 不正確。缺陷報告告知缺陷。 他們沒有顯示工作進展
- **c)** 不正確。測試完成報告可以在迭代完成後建立，這樣它不會在迭代中連續顯示進度
- **d)** 正確。被燒燬的圖表是有待完成的工作和剩餘時間的圖形化體現。 每天更新，以便不斷顯示工作進展

## 第 37 題（1 Point）

原始題本：[p. 21](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=21)

### 題目

You need to update one of the automated test scripts to be in line with a new requirement. Which process indicates that you create a new version of the test script in the test repository?

### 選項

- **A. Traceability management**
- **B. Maintenance testing**
- **C. Configuration management**
- **D. Requirements engineering**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-5.4.1` · 原始解答：[p. 24](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=24)、[p. 25](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=25)

- **a)** 不正確。可追蹤性是兩種或多種工作產品之間的關係，而不是同一工作產品不同版本之間的關係。
- **b)** 不正確。維護測試涉及測試更改;它與改版無關
- **c)** 正確。為支援測試，配置管理可能涉及對所有測試專案的版本控制
- **d)** 不正確。要求工程是要求的引出、記錄和管理;它與測試指令碼的改版沒有密切聯絡

## 第 38 題（1 Point）

原始題本：[p. 21](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=21)

### 題目

You received the following defect report from the developers stating that the anomaly described in this test report is not reproducible.

> **Application hangs up**
>
> 2022-May-03 – John Doe – Rejected
>
> The application hangs up after entering “Test input: \$ä” in the Name field on the new user creation screen. Tried to log off, log in with test_admin01 account, same issue. Tried with other test admin accounts, same issue. No error message received; log (see attached) contains fatal error notification. Based on the test case TC-1305, the application should accept the provided input and create the user. Please fix with high priority, this feature is related to REQ-0012, which is a critical new business requirement.

What critical information is MISSING from this test report that would have been useful for the developers?

### 選項

- **A. Expected result and actual result**
- **B. References and defect status**
- **C. Test environment and test item**
- **D. Priority and severity**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-5.5.1` · 原始解答：[p. 25](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=25)

- **a)** 不正確。預期的結果是“應用程式應接受所提供的投入並建立使用者”。 實際結果是“申請在輸入“測試輸入額後”掛起”。
- **b)** 不正確。提到了測試案件和相關要求，並指出缺陷被駁回。 而且，缺陷狀態對開發者也沒什麼幫助
- **c)** 正確。我們不知道在哪個試驗環境中發現了異常點，我們也不知道哪個應用(及其版本)受到影響。
- **d)** 不正確。缺陷報告指出，異常情況是緊迫的，這是一個全球性問題(即，許多(如果不是全部)測試管理賬戶受到影響),對商業利益攸關方的影響很大。

## 第 39 題（1 Point）

原始題本：[p. 22](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=22)

### 題目

Which test activity does a data preparation tool support?

### 選項

- **A. Test monitoring and test control**
- **B. Test analysis**
- **C. Test design and test implementation**
- **D. Test completion**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-6.1.1` · 原始解答：[p. 25](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=25)、[p. 26](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=26)

- **a)** 不正確。測試監測包括不斷檢查所有活動，並對照測試計劃比較實際進展。 試驗控制包括採取必要行動，實現試驗計劃的試驗目標。 在這些活動中沒有編制測試資料。
- **b)** 不正確。測試分析包括對測試基礎的分析，以識別測試條件並確定其優先順序。 在這一活動期間沒有編制測試資料。
- **c)** 正確。測試的設計和實施既可以包括識別，建立或獲取測試執行所必需的 testware (如測試資料).
- **d)** 不正確。測試完成活動發生在專案里程碑上(如釋出，迭代結束，測試層級完成),因此準備測試資料為時已晚。

## 第 40 題（1 Point）

原始題本：[p. 22](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=22)

### 題目

Which item correctly identifies a potential risk of performing test automation?

### 選項

- **A. It may introduce unknown regressions in production**
- **B. Sufficient efforts to maintain testware may not be properly allocated**
- **C. Testing tools and associated testware may not be sufficiently relied upon**
- **D. It may reduce the time allocated for manual testing**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-6.2.1` · 原始解答：[p. 26](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=26)

- **a)** 不正確。測試自動化不會在生產中引入未知的迴歸
- **b)** 正確。維持 testware 的努力分配不當是一個風險
- **c)** 不正確。必須選擇測試工具，使其及其 testware 能夠依賴
- **d)** 不正確。測試自動化的首要目標是減少人工測試。 所以，這是一個好處，不是風險

## 第 A1 題（1 Point）

原始題本：[p. 23](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=23)

### 題目

You were given a task to analyze and fix causes of failures in a new system to be released.

Which activity are you performing?

### 選項

- **A. Debugging**
- **B. Software testing**
- **C. Requirement elicitation**
- **D. Defect management**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-1.1.2` · 原始解答：[p. 28](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=28)、[p. 29](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=29)

- **a)** 正確。除錯是查詢、分析和去除元件或系統故障原因的過程
- **b)** 不正確。測試是規劃、編制和評價某一部件或系統及相關工作產品的過程，以確定它們是否滿足特定要求，證明它們適合目的並發現缺陷。 它與確定失敗的原因無關
- **c)** 不正確。需求誘導是收集、捕獲和綜合現有來源的需求的過程。 它與確定失敗的原因無關
- **d)** 不正確。缺陷管理是指識別，記錄，分類，調查，解決，處置缺陷的過程。 它與確定失敗的原因無關

## 第 A2 題（1 Point）

原始題本：[p. 23](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=23)

### 題目

In many software organizations the test department is called the Quality Assurance (QA) department. Is this sentence correct or not and why?

### 選項

- **A. It is correct. Testing and QA mean exactly the same thing**
- **B. It is correct. These names can be used interchangeably because both testing and QA focus their activities on the same quality issues**
- **C. It is not correct. Testing is something more; testing includes all activities with regard to quality. QA focuses on quality-related processes**
- **D. It is not correct. QA is focused on quality-related processes while testing concentrates on demonstrating that a component or system is fit for purpose and to detect defects**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-1.2.2` · 原始解答：[p. 29](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=29)

考慮:測試和品質保證不同。 測試是由所有軟體開發生命週期( SDLC )活動組成的過程，包括靜態和動態活動，涉及一個部件或系統和相關工作產品的規劃，準備和評價，以確定它們滿足了特定要求，證明它們適合目的並發現缺陷。 品質保證的重點是建立、引入、監測、改進和堅持與品質有關的程序。

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 正確。

## 第 A3 題（1 Point）

原始題本：[p. 23](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=23)

### 題目

A phone ringing in a neighboring cubicle distracts a programmer causing him to improperly program the logic that checks the upper boundary of an input variable. Later, during system testing, a tester notices that this input field accepts invalid input values.

Which of the following correctly describes an incorrectly coded upper bound?

### 選項

- **A. The root cause**
- **B. A failure**
- **C. An error**
- **D. A defect**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-1.2.3` · 原始解答：[p. 29](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=29)

- **a)** 不正確。其根本原因在於程式設計師在程式設計時所經歷的分心
- **b)** 不正確。接受無效輸入是失敗
- **c)** 不正確。將缺陷放入程式碼的想法錯誤
- **d)** 正確。程式碼中的問題是一個缺陷

## 第 A4 題（1 Point）

原始題本：[p. 24](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=24)

### 題目

Consider the following testware.

| Test Charter #04.018 | Session time: 1h |
| --- | --- |
| Explore | Registration page |
| With | Different sets of incorrect input data |
| To discover | Defects related to accepting the registration process with the incorrect input |

Which test activity produces this testware as an output?

### 選項

- **A. Test planning**
- **B. Test monitoring and test control**
- **C. Test analysis**
- **D. Test design**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-1.4.3` · 原始解答：[p. 29](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=29)、[p. 30](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=30)

考慮中的 testware 是測試包機 測試包機是測試設計的產出

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 正確。

## 第 A5 題（1 Point）

原始題本：[p. 24](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=24)

### 題目

Which of the following is the BEST example of how traceability supports testing?

### 選項

- **A. Performing the impact analysis of a change will give information about the completion of the tests**
- **B. Analyzing the traceability between test cases and test results will give information about the estimated level of residual risk**
- **C. Performing the impact analysis of a change will help selecting the right test cases for regression testing**
- **D. Analyzing the traceability between the test basis, the test objects and the test cases will help in selecting test data to achieve the assumed coverage of the test object**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-1.4.4` · 原始解答：[p. 30](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=30)

- **a)** 不正確。進行撞擊分析不會提供關於測試完整性的資訊。 分析變化的影響分析將有助於選擇合適的測試案例來執行
- **b)** 不正確。如果測試案例不能追溯到風險，可追蹤性不會說明殘餘風險的估計水平
- **c)** 正確。進行變化的影響分析有助於選擇回歸測試的測試案例
- **d)** 不正確。分析試驗基礎、試驗物件和測試案例之間的可追溯性無助於選擇試驗資料實現試驗物件的假定覆蓋範圍。 選擇測試資料更多與測試分析和測試實施有關，而非可追溯性

## 第 A6 題（1 Point）

原始題本：[p. 24](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=24)

### 題目

Which of the following BEST explains a benefit of independence of testing?

### 選項

- **A. The use of an independent test team allows project management to assign responsibility for the quality of the final deliverable to the test team**
- **B. If a test team external to the organization can be afforded, then there are distinct benefits in terms of this external team not being so easily swayed by the delivery concerns of project management and the need to meet strict delivery deadlines**
- **C. An independent test team can work separately from the developers, need not be distracted with project requirement changes, and can restrict communication with the developers to defect reporting through the defect management system**
- **D. When specifications contain ambiguities and inconsistencies, assumptions are made on their interpretation, and an independent tester can be useful in questioning those assumptions and the interpretation made by the developer**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-1.5.3` · 原始解答：[p. 30](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=30)、[p. 31](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=31)

- **a)** 不正確。品質應當是每個在專案中工作的人的責任，而不是測試小組的全部責任
- **b)** 不正確。首先，如果一個外部測試團隊沒有遵守交貨期限，那就沒有什麼好處;其次，沒有理由相信外部測試團隊會覺得他們不必遵守嚴格的交貨期限。
- **c)** 不正確。測試組完全孤立地工作是壞做法，我們期望一個外部測試組會關注改變專案要求，並與開發者溝通良好。
- **d)** 正確。規格永遠不完美，意味著假設必須由開發者做出。 獨立的測試器是有用的，因為它可以質疑和驗證開發者所作的假設和隨後的解釋

## 第 A7 題（1 Point）

原始題本：[p. 25](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=25)

### 題目

You are working as a tester in the team that follows the V-model. Which of the following activities CAN be performed in the initial phases of the SDLC?

### 選項

- **A. Dynamic test execution**
- **B. Static testing**
- **C. Test planning**
- **D. Acceptance test execution**
- **E. Maintenance testing**

Select TWO options.

### 答案詳解

**正確答案：B, C** · Learning Objective：`FL-2.1.1` · 原始解答：[p. 31](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=31)

- **a)** 不正確。可執行程式碼通常在後期建立，因此動態測試執行無法在 SDLC 早期進行。
- **b)** 正確。在相繼發展模式中，在初始階段，測試者參與要求審查，這是靜態測試的一種。
- **c)** 正確。在試驗專案與試驗分析和試驗設計同時開始之前，可以在 SDLC 進行試驗規劃。
- **d)** 不正確。在有工作成果的情況下，可以進行驗收。 在相繼的 SDLC 模型中，工作產品通常在 SDLC 的後期交付。
- **e)** 不正確。在有工作及部署的產品時進行維護測試，在任何 SDLC 的早期階段都沒有進行。

## 第 A8 題（1 Point）

原始題本：[p. 25](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=25)

### 題目

Which of the following are advantages of DevOps?

- **i.** Faster product release and faster time to market
- **ii.** Increases the need for repetitive manual testing
- **iii.** Constant availability of executable software
- **iv.** Reduction in the number of regression tests associated with code refactoring
- **v.** Setting up the test automation framework is inexpensive since everything is automated

### 選項

- **A. i, ii, iv are advantages**
- **B. iii, v are advantages**
- **C. i, iii are advantages**
- **D. ii, iv, v are advantages**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-2.1.4` · 原始解答：[p. 31](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=31)、[p. 32](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=32)

考慮:

- **i.** 沒錯 更快的產品釋出和更快的市場時間是 DevOps 的優勢。
- **ii.** 這是虛假的。 通常情況下，由於使用測試自動化技術，手動測試需要更少的努力。
- **iii.** 沒錯 可執行軟體的不斷提供是一個優勢
- **iv.** 這是虛假的。 需要更多的回歸測試
- **v.** 這是虛假的。 不是一切都是自動化的 安裝一個測試自動化框架很貴

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 沒錯
- **d)** 不正確。

## 第 A9 題（1 Point）

原始題本：[p. 25](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=25)

### 題目

You work as a tester on a project on a mobile application for food ordering for one of your clients. The client sent you a list of requirements. One of them, with high priority, says

> “The order must be processed in less than 10 seconds in 95% of the cases”.

You created a set of test cases in which a number of random orders were made, the processing time measured, and the test results were checked against the requirements.

What test type did you perform?

### 選項

- **A. Functional, because the test cases cover the user’s business requirement for the system**
- **B. Non-functional, because they measure the system’s performance**
- **C. Functional, because the test cases interact with the user interface**
- **D. White-box, because we need to know the internal structure of the program to measure the order processing time**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-2.2.2` · 原始解答：[p. 32](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=32)

- **a)** 不正確。對系統效能的要求直接出自客戶，而且從業務的角度來看，效能很重要(即高度優先地位),這一事實並不能使這些測試發揮作用，因為它們不檢查系統“什麼”而是“如何”(即處理訂單的速度)
- **b)** 正確。這是效能效率測試的一個例子，是一類不起作用的測試
- **c)** 不正確。從情景來看，我們不知道與使用者介面的互動是否是測試條件的一部分。 但是，即使我們做到了，這些測試的主要目的是檢查效能，而不是可用性
- **d)** 不正確。我們不需要知道程式碼的內部結構來進行效能效率測試。 在沒有結構知識的情況下進行效能效率測試

## 第 A10 題（1 Point）

原始題本：[p. 26](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=26)

### 題目

Your organization’s test strategy suggests that once a system is going to be retired, data migration shall be tested. As part of what test type is this testing MOST likely to be performed?

### 選項

- **A. Maintenance testing**
- **B. Regression testing**
- **C. Reliability testing**
- **D. Integration testing**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-2.3.1` · 原始解答：[p. 32](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=32)、[p. 33](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=33)

- **a)** 正確。當一個系統退役時，可能需要測試資料遷移，這是維護測試的一種形式
- **b)** 不正確。Regression testing  驗證一個修補是否意外影響了程式碼其他部分的行為，但現在我們談論的是資料遷移到一個新的系統
- **c)** 不正確。行動式測試側重於將系統轉移到另一個環境
- **d)** 不正確。整合測試側重於元件和/或系統之間的相互作用，而不是資料遷移。 而且，它不是一個測試型別，而是測試級別。

## 第 A11 題（1 Point）

原始題本：[p. 26](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=26)

### 題目

The following is a list of the work products produced in the SDLC.

- **i.** Business requirements
- **ii.** Schedule
- **iii.** Test budget
- **iv.** Third-party executable code
- **v.** User stories and their acceptance criteria

Which of them can be reviewed?

### 選項

- **A. i and iv can be reviewed**
- **B. i, ii, iii and iv can be reviewed**
- **C. i, ii, iii, and v can be reviewed**
- **D. iii, iv, v can be reviewed**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-3.1.1` · 原始解答：[p. 33](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=33)

只審查第三方可執行程式碼。 因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 沒錯
- **d)** 不正確。

## 第 A12 題（1 Point）

原始題本：[p. 26](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=26)

### 題目

Decide which of the following statements (i-v) are true for static testing.

- **i.** Abnormal external behaviors are easier to identify with this testing
- **ii.** Discrepancies from a coding standard are easier to find with this testing
- **iii.** It identifies failures caused by defects when the software is run
- **iv.** Its test objective is to identify defects as early as possible
- **v.** Missing coverage for critical security requirements is easier to find and fix

### 選項

- **A. i, iv, v are true for static testing**
- **B. i, iii, iv are true for static testing**
- **C. ii, iii are true for static testing**
- **D. ii, iv, v are true for static testing**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-3.1.3` · 原始解答：[p. 33](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=33)

考慮:

- **i.** 在軟體執行期間，這些行為很容易被察覺。 因此，應使用動態測試來識別它們。
- **ii.** 這是一個偏離標準的例子，這是一個典型的缺陷，透過靜態測試更容易發現。
- **iii.** 如果軟體在測試期間被執行，它就是動態測試
- **iv.** 儘早查明缺陷是靜態測試和動態測試的測試目標
- **v.** 這是測試基礎可追溯性或覆蓋性差距的一個例子，這是一個典型缺陷，透過靜態測試更容易發現。

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 正確。

## 第 A13 題（1 Point）

原始題本：[p. 27](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=27)

### 題目

Which of the following statements about formal reviews is TRUE?

### 選項

- **A. Some reviews do not require more than one role**
- **B. The review process has several activities**
- **C. Documentation to be reviewed is not distributed before the review meeting, with the exception of the work product for specific review types**
- **D. Defects found during the review are not reported since they are not found by dynamic testing**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-3.2.2` · 原始解答：[p. 33](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=33)、[p. 34](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=34)

- **a)** 不正確。在所有型別的審查中，都有一個以上的角色，即使在非正式審查中也是如此。
- **b)** 正確。在正式審查過程中開展了若干活動
- **c)** 不正確。應儘早分發有待審查的檔案
- **d)** 不正確。應報告審查期間發現的缺陷

## 第 A14 題（1 Point）

原始題本：[p. 27](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=27)

### 題目

What task may management take on during a formal review?

### 選項

- **A. Taking overall responsibility for the review**
- **B. Deciding what is to be reviewed**
- **C. Ensuring the effective running of review meetings, and moderating, if necessary**
- **D. Recording review information such as review decisions**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-3.2.3` · 原始解答：[p. 34](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=34)

- **a)** 不正確。這是審查負責人的任務
- **b)** 正確。這是管理層正式審查的任務
- **c)** 不正確。這是主持人的任務
- **d)** 不正確。這是文員的任務

## 第 A15 題（1 Point）

原始題本：[p. 27](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=27)

### 題目

A wine storage system uses a control device that measures the wine cell temperature T (measured in °C, rounded to the nearest degree) and alarms the user if it deviates from the optimal value of 12, according to the following rules:

- if T = 12, the system says, “optimal temperature”
- if T < 12, the system says, “temperature is too low!”
- if T > 12, the system says, “temperature is too high!”

You want to use the 3-point boundary value analysis (BVA) to verify the behavior of the control device. A test input is a temperature in °C provided by the device.

What is the MINIMAL set of test inputs that achieves 100% of the desired coverage?

### 選項

- **A. 11, 12, 13**
- **B. 10, 12, 14**
- **C. 10, 11, 12, 13, 14**
- **D. 10, 11, 13, 14**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-4.2.2` · 原始解答：[p. 34](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=34)

有3個 equivalence partitions :{.,10,11},{12}和{13,14,.}. 邊界值為11,12和13. 在每條邊界的三分線 boundary value analysis 中，我們需要測試邊界和它的鄰居，所以:

- **項目：** 11,我們測試10,11,12
- **項目：** 12,我們測試11,12,13
- **項目：** 我們總共需要測試10、11、12、13和14

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 正確。
- **d)** 不正確。

## 第 A16 題（1 Point）

原始題本：[p. 28](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=28)

### 題目

Which of the following statements about branch testing is CORRECT?

### 選項

- **A. If a program includes only unconditional branches, then 100% branch coverage can be achieved without executing any test cases**
- **B. If the test cases exercise all unconditional branches in the code, then 100% branch coverage is achieved**
- **C. If 100% statement coverage is achieved, then 100% branch coverage is also achieved**
- **D. If 100% branch coverage is achieved, then all decision outcomes in each decision statement in the code are exercised**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.3.2` · 原始解答：[p. 34](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=34)、[p. 35](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=35)

- **a)** 不正確。在這種情況下，仍然需要一個測試案例，因為至少有一個(無條件)分支需要涵蓋。
- **b)** 不正確。僅涵蓋無條件分支並不意味著涵蓋所有有條件分支
- **c)** 不正確。100%的分支覆蓋意味著100%的語句覆蓋，而不是其他。 例如，對於一個沒有ELSE的IF決定，一個測試就足以實現100%的語句覆蓋，但只能實現50%的分支覆蓋。
- **d)** 正確。每個決定結果對應一個有條件的分支，因此100%的 branch coverage 意味著100%覆蓋決定結果。

## 第 A17 題（1 Point）

原始題本：[p. 28](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=28)

### 題目

You are testing a mobile application that allows customers to access and manage their bank accounts. You are running a test suite that involves evaluating each screen, and each field on each screen, against a general list of user interface best practices derived from a popular book on the topic that maximizes usability for such applications. Which of the following options BEST categorizes the test technique you are using?

### 選項

- **A. Black-box**
- **B. Exploratory**
- **C. Checklist-based**
- **D. Error guessing**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-4.4.3` · 原始解答：[p. 35](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=35)

- **a)** 不正確。該書提供一般指導，不是正式要求檔案、規格或一套使用案例、使用者故事或業務流程
- **b)** 不正確。雖然您可以將清單視為一套測試章程，但它更接近於需要檢查的測試條件清單
- **c)** 正確。使用者介面最佳做法清單是需要系統檢查的測試條件清單
- **d)** 不正確。測試的重點不是可能發生的故障，而是對使用者重要的知識，即可用性

## 第 A18 題（1 Point）

原始題本：[p. 28](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=28)

### 題目

Which of the following BEST describe the collaborative approach to user story writing?

### 選項

- **A. User stories are created by testers and developers and then accepted by business representatives**
- **B. User stories are created by business representatives, developers, and testers together**
- **C. User stories are created by business representatives and verified by developers and testers**
- **D. User stories are created in a way that they are independent, negotiable, valuable, estimable, small, and testable**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-4.5.1` · 原始解答：[p. 35](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=35)

- **a)** 不正確。合作使用者故事寫作意味著所有利益攸關方合作建立使用者故事，以獲得共同願景
- **b)** 正確。合作使用者故事寫作意味著所有利益攸關方合作建立使用者故事，以獲得共同願景
- **c)** 不正確。合作使用者故事寫作意味著所有利益攸關方合作建立使用者故事，以獲得共同願景
- **d)** 不正確。這是每個使用者故事應該有的屬性列表，而不是基於協作的方法描述

## 第 A19 題（1 Point）

原始題本：[p. 29](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=29)

### 題目

Consider the following part of a test plan.

> Testing will be performed using component testing and component integration testing. The regulations require to demonstrate that 100% branch coverage is achieved for each component classified as critical.

Which part of the test plan does this part belong to?

### 選項

- **A. Communication**
- **B. Risk register**
- **C. Context of testing**
- **D. Test approach**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-5.1.1` · 原始解答：[p. 35](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=35)、[p. 36](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=36)

- **a)** 不正確。該段載有關於測試層級和退出標準的資訊，這是測試方法的一部分
- **b)** 不正確。該段載有關於測試層級和退出標準的資訊，這是測試方法的一部分
- **c)** 不正確。該段載有關於測試層級和退出標準的資訊，這是測試方法的一部分
- **d)** 正確。該段載有關於測試層級和退出標準的資訊，這是測試方法的一部分

## 第 A20 題（1 Point）

原始題本：[p. 29](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=29)

### 題目

Your team uses planning poker to estimate the test effort for a newly required feature. There is a rule in your team that if there is no time to reach full agreement and the variation in the results is small, rules like “accept the number with the most votes” can be applied.

After two rounds, the consensus was not reached, so the third round was initiated. You can see the test estimation results in the table below.

| Round (team members' estimations) | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Round 1 | 21 | 2 | 5 | 34 | 13 | 8 | 2 |
| Round 2 | 13 | 8 | 8 | 34 | 13 | 8 | 5 |
| Round 3 | 13 | 8 | 13 | 13 | 13 | 13 | 8 |

Which of the following is the BEST example of the next step?

### 選項

- **A. The product owner has to step in and make a final decision**
- **B. Accept 13 as the final test estimate as this has most of the votes**
- **C. No further action is needed. Consensus has been reached**
- **D. Remove the new feature from the current release because consensus has not been reached**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-5.1.4` · 原始解答：[p. 36](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=36)

- **a)** 不正確。這應該是團隊活動，不應被團隊一名成員推翻
- **b)** 正確。如果測試估計數不同，但結果的差別不大，可以適用諸如“接受得票最多的數字”的規則。
- **c)** 不正確。還沒有共識，有些人說13,其他人說8
- **d)** 不正確。不應僅僅因為團隊無法就測試估算達成一致而刪除一個特徵

## 第 A21 題（1 Point）

原始題本：[p. 30](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=30)

### 題目

Which of the following is TRUE regarding the test pyramid?

### 選項

- **A. It emphasizes having far more tests at the lower test levels**
- **B. It suggests that each low-level test checks a large part of the functionality**
- **C. It describes distribution of test types across the SDLC**
- **D. It has no impact on the construction of automated tests**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-5.1.6` · 原始解答：[p. 36](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=36)

- **a)** 正確。測試金字塔強調在較低的測試層級進行更多的測試
- **b)** 不正確。低層測試對更大的功能進行測試是不真實的。 試驗更具有原子性 並且以特定的邏輯為導向 所以相反
- **c)** 不正確。測試金字塔顯示測試數量在測試級別之間的分佈
- **d)** 不正確。測試金字塔模型支援團隊進行測試自動化

## 第 A22 題（1 Point）

原始題本：[p. 30](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=30)

### 題目

During risk analysis the team considered the following risk: “The system allows too high a discount for a customer”. The team estimated the risk impact to be very high.

What can one say about the risk likelihood?

### 選項

- **A. It is also very high. High risk impact always implies high risk likelihood**
- **B. It is very low. High risk impact always implies low risk likelihood**
- **C. One cannot say anything about risk likelihood. Risk impact and risk likelihood are independent.**
- **D. Risk likelihood is not important with such a high-risk impact. One does not need to define it.**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-5.2.1` · 原始解答：[p. 36](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=36)、[p. 37](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=37)

- **a)** 不正確。風險影響和風險可能性是獨立的
- **b)** 不正確。風險影響和風險可能性是獨立的
- **c)** 正確。風險影響和風險可能性是獨立的
- **d)** 不正確。我們需要兩個因素來計算風險水平

## 第 A23 題（1 Point）

原始題本：[p. 30](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=30)

### 題目

The following list contains risks that have been identified for a new software product to be developed:

- **i.** Management moves two experienced testers to another project
- **ii.** The system does not comply with security standards
- **iii.** System response time exceeds user requirements
- **iv.** Stakeholders have inaccurate expectations
- **v.** Disabled people have problems when using the system

Which of them are project risks?

### 選項

- **A. i, iv are project risks**
- **B. iv, v are project risks**
- **C. i, iii are project risks**
- **D. ii, v are project risks**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-5.2.2` · 原始解答：[p. 37](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=37)

考慮:

- **i.** 這是專案的風險
- **ii.** 這是產品風險
- **iii.** 這是產品風險
- **iv.** 這是專案的風險
- **v.** 這是產品風險

因此:

- **a)** 正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 A24 題（1 Point）

原始題本：[p. 31](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=31)

### 題目

Which of the following is an example of how product risk analysis influences thoroughness and scope of testing?

### 選項

- **A. The test manager monitors and reports the level of all known risks on a daily basis so the stakeholders can make an informed decision on the release date**
- **B. One of the identified risks was "Lack of support of open-source databases", so the team decided to integrate the system with an open-source database**
- **C. During the quantitative risk analysis, the team estimated the total level of all identified risks and reported it as the total residual risk before testing**
- **D. Risk assessment revealed a very high level of performance risks, so it was decided to perform detailed performance efficiency testing early in the SDLC**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-5.2.3` · 原始解答：[p. 37](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=37)、[p. 38](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=38)

- **a)** 不正確。這是風險監測活動的例子，而不是風險分析
- **b)** 不正確。這是一個建築決定的例子，與測試無關
- **c)** 不正確。這是進行定量風險分析的例子，與測試的徹底性或範圍無關
- **d)** 正確。這表明風險分析如何影響測試的徹底性(即詳細程度)

## 第 A25 題（1 Point）

原始題本：[p. 31](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=31)

### 題目

Which TWO of the following options are common metrics used for reporting on the quality level of the test object?

### 選項

- **A. Number of defects found during system testing**
- **B. Total effort on test design divided by the number of designed test cases**
- **C. Number of executed test procedures**
- **D. Number of defects found divided by the size of a work product**
- **E. Time needed to repair a defect**

Select TWO options.

### 答案詳解

**正確答案：A, D** · Learning Objective：`FL-5.3.1` · 原始解答：[p. 38](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=38)

- **a)** 正確。發現的缺陷數量與測試對象品質有關
- **b)** 不正確。這是測試效率的衡量標準，而不是測試對象的品質
- **c)** 不正確。執行的測試案件數量沒有告訴我們品質;測試結果可能有用
- **d)** 正確。缺陷密度與測試對象品質相關
- **e)** 不正確。修復時間是一個過程度量。 它沒有告訴我們產品的品質

## 第 A26 題（1 Point）

原始題本：[p. 31](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Questions_v1.7.pdf#page=31)

### 題目

Which of the following pieces of information contained in a test progress report is the LEAST useful for business representatives?

### 選項

- **A. Impediments to testing**
- **B. Branch coverage achieved**
- **C. Test progress**
- **D. New risks within the test cycle**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-5.3.2` · 原始解答：[p. 38](../materials/sample-exams/set-a/ISTQB_CTFL_Sample_Exam_A_Answers_v1.7.pdf#page=38)

- **a)** 不正確。測試的障礙可以是高層次的和企業相關的，因此這是企業利益攸關方的重要資訊
- **b)** 正確。分支測試是開發者和技術測試分析師使用的技術度量衡。 商業代表對此不感興趣
- **c)** 不正確。測試進度與專案有關，因此對企業代表可能有用
- **d)** 不正確。風險影響產品品質，因此可能對企業代表有用
