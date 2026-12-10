# CTFL Set C（v1.6）逐題解析

來源：ISTQB® 官方[題本](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf)與[解答](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf)。題目與選項保留英文，詳解為繁體中文機器翻譯；需要看圖的題目附有原始題本的 PDF 頁碼連結。

## 第 1 題（1 Point）

原始題本：[p. 6](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=6)

### 題目

Which of the following is a typical test objective?

### 選項

- **A. Validating that documented requirements are met**
- **B. Causing failures and identifying defects**
- **C. Initiating errors and identifying root causes**
- **D. Verifying the test object meets user expectations**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-1.1.1` · 原始解答：[p. 7](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=7)、[p. 8](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=8)

- **a)** 不正確。Validation 確認產品是否符合使用者的需求與期望；Verification 確認是否符合規格。此選項談的是文件中的需求，因此應用 verifying。
- **b)** 正確。觸發失效（failures）並找出缺陷（defects），是動態測試常見的目的。
- **c)** 不正確。測試人員會嘗試觸發失效，並不會製造人的錯誤（errors）。人的錯誤可能造成缺陷；測試可透過靜態測試直接找出缺陷，或在動態測試中觀察失效後間接找出。找根本原因是除錯工作的一部分。
- **d)** 不正確。此選項談的是使用者期望，因此應用 validating；verifying 用於檢查是否符合明訂的需求。

## 第 2 題（1 Point）

原始題本：[p. 6](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=6)

### 題目

Which of the following statements BEST describes the difference between testing and debugging?

### 選項

- **A. Testing causes failures while debugging fixes failures**
- **B. Testing is a negative activity while debugging is a positive activity**
- **C. Testing determines that defects exist while debugging removes defects**
- **D. Testing finds the cause of defects while debugging fixes the cause of defects**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-1.1.2` · 原始解答：[p. 8](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=8)、[p. 9](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=9)

- **a)** 不正確。動態測試確實會造成故障(從中可以找到並固定缺陷). 然而，除錯涉及查詢缺陷並修復這些缺陷。 因此，除錯不會修復故障
- **b)** 不正確。測試和除錯都有助於提高測試對象的品質，因此兩者都應被積極考慮。 除錯一般被認為是一種積極的活動，因為它正在修復某種東西。 動態測試確實涉及故意使測試對象出故障，這就是為什麼有些人認為這是負面活性，但這是一個非常狹隘的觀點(而不是通常由測試者持有的觀點). 陽性和負向測試案例都是可能的。 正向測試案例檢查測試對象正確執行它應該做的事，而負向測試檢查測試對象沒有做它不應該做的事
- **c)** 正確。測試確定缺陷要麼直接透過對審查中的缺陷的觀察(或透過靜態分析工具)存在，要麼間接地導致動態測試失敗。 除錯是獨立於測試的活動(通常由開發者進行),涉及查詢缺陷(僅用於動態測試)並修復缺陷
- **d)** 不正確。缺陷的原因通常是人為的錯誤。 測試透過靜態測試直接發現缺陷，或者透過導致動態測試失敗間接發現缺陷，並除錯修復缺陷。 因此，測試找不到缺陷的原因，而除錯不能解決缺陷的原因

## 第 3 題（1 Point）

原始題本：[p. 6](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=6)

### 題目

The ‘absence-of-defects fallacy’ is one of the principles of testing. Which of the following is an example of addressing this principle in practice?

### 選項

- **A. Explaining that it is not possible for testing to show the absence of defects**
- **B. Supporting the end users to perform acceptance testing**
- **C. Ensuring that no implementation defects remain in the delivered system**
- **D. Modifying tests that cause no failures to ensure few defects remain**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-1.3.1` · 原始解答：[p. 9](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=9)、[p. 10](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=10)

「缺陷不足謬誤」是一個想法，即確保符合要求的正確性(即核實不存在執行缺陷)不能保證使用者對系統的滿意。 為了解決這一問題，還必須確認該系統滿足了使用者的需求和期望，實現了業務目標，並且超過了相互競爭的系統。

- **a)** 不正確。`試驗表明存在，而不是沒有缺陷 ' 原則解釋說，雖然試驗可以發現試驗物件存在缺陷，但無法證明不存在缺陷，因此無法保證其正確性。 因此，解釋試驗無法證明不存在缺陷，將部分解決這一原則，而不是`不存在缺陷 ' 的謬誤。
- **b)** 正確。透過支援終端使用者進行驗收測試，應當能夠驗證該系統滿足使用者需要和期望
- **c)** 不正確。由於`試驗表明存在缺陷，而不是沒有缺陷 ' 原則，無法確保交付的系統中不存在任何執行缺陷。
- **d)** 不正確。修改不會造成任何缺陷的測試，這一原則涉及這樣一種想法，即重複對未更改程式碼的相同測試不可能發現新的缺陷，因此修改測試可能是必不可少的。 這將無法證實該系統滿足使用者的需要和期望

## 第 4 題（1 Point）

原始題本：[p. 6](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=6)

### 題目

Which of the following test activities are MOST likely to involve the application of boundary value analysis and equivalence partitioning?

### 選項

- **A. Test implementation**
- **B. Test design**
- **C. Test execution**
- **D. Test monitoring**
- **E. Test analysis**

Select TWO options.

### 答案詳解

**正確答案：B, E** · Learning Objective：`FL-1.4.1` · 原始解答：[p. 10](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=10)、[p. 11](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=11)

鑑於對測試分析的以下描述: 為確定需要測試的特徵，對測試基礎進行分析並定義為測試條件，然後與相關風險一起優先進行測試。 系統地確定試驗條件作為覆蓋專案往往涉及在試驗分析期間和作為試驗設計活動的一部分使用試驗技術。 從上述描述可以看出，測試技術經常被用在測試分析和測試設計活動中。  Boundary value analysis 和 equivalence partitioning 是測試技術。

- **a)** 不正確。試驗的實施不太可能涉及使用試驗技術，因為它主要涉及將測試案例彙編成試驗程式，而試驗技術則產生測試案例
- **b)** 正確。測試設計可能涉及使用測試技術從測試條件和覆蓋物中生成測試案例。
- **c)** 不正確。測試執行不太可能涉及測試技術的使用，因為它主要涉及執行測試程式(以及測試案例),而測試技術則會產生測試案例
- **d)** 不正確。試驗監測不大可能涉及使用試驗技術。 測試監測主要涉及正在進行的檢查，以確保計劃得到遵守，而測試技術則創造測試案例
- **e)** 正確。測試分析可能涉及使用測試技術確定測試條件。

## 第 5 題（1 Point）

原始題本：[p. 7](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=7)

### 題目

Given the following testware:

1. Coverage items
2. Change requests
3. Test execution schedule
4. Prioritized test conditions

And the following test activities

- **A.** Test analysis
- **B.** Test design
- **C.** Test implementation
- **D.** Test completion

Which of the following BEST shows the testware produced by the activities?

### 選項

- **A. 1B, 2D, 3C, 4A**
- **B. 1B, 2D, 3A, 4C**
- **C. 1D, 2C, 3A, 4B**
- **D. 1D, 2C, 3B, 4A**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-1.4.3` · 原始解答：[p. 11](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=11)、[p. 12](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=12)

考慮到所列各項試驗活動及其產量:  testware : A. 試驗分析 -- -- 優先試驗條件(4)(如接受標準),以及試驗基礎B所查明缺陷的缺陷報告。 測試設計 - 優先測試案例，測試包，覆蓋專案(1),測試資料要求，測試環境要求 C. 測試實施 - 測試程式，自動化測試指令碼，測試套件，測試資料，測試執行時間表(3),以及測試環境要素，如站臺，驅動器，模擬器，以及服務虛擬化 D. 測試完成 - 測試完成報告，記錄的經驗教訓，改進行動專案，以及更改請求(2)(作為產品積壓專案)

因此:

- **a)** 正確。正確匹配為:1B,2D,3C,4A
- **b)** 不正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 6 題（1 Point）

原始題本：[p. 7](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=7)

### 題目

Which of the following statements about the different testing roles is MOST likely to be CORRECT?

### 選項

- **A. In Agile software development, the test management role is the primary responsibility of the team, while the testing role is primarily the responsibility of a single individual from outside the team**
- **B. The testing role is primarily responsible for test monitoring and test control, while the test management role is primarily responsible for test planning and test completion**
- **C. In Agile software development, test management activities that span multiple teams are handled by a test manager outside the team, while some test management tasks are handled by the team itself**
- **D. The test management role is primarily responsible for test analysis and test design, while the testing role is primarily responsible for test implementation and test execution**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-1.4.5` · 原始解答：[p. 12](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=12)、[p. 13](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=13)

- **a)** 不正確。雖然說在Agile軟體開發中，一些測試管理任務可能由Agile團隊本身處理是正確的，但測試角色並非主要由團隊外的單個個人負責。 相反，測試更可能由各個團隊成員按照全團隊辦法進行
- **b)** 不正確。測試管理作用主要涉及與測試規劃、測試監測和測試控制以及測試完成有關的活動。 因此，雖然這個陳述部分正確，但錯誤地說測試角色主要負責測試監測和測試控制。
- **c)** 正確。在Agile軟體開發中，一些測試管理任務可能由Agile團隊自行處理。 然而，對於跨越一個組織內多個團隊的測試活動，開發團隊以外的測試管理人員可以執行這些任務。
- **d)** 不正確。測試管理作用主要涉及與測試規劃，測試監測和測試控制，測試完成有關的活動，而測試作用主要負責測試的技術與工程方面，如測試分析，測試設計，測試實施，以及測試執行等。 因此，測試管理角色通常不負責測試分析和測試設計，儘管說測試角色主要負責測試實施和測試執行是正確的。

## 第 7 題（1 Point）

原始題本：[p. 7](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=7)

### 題目

Which of the following is an advantage of the whole-team approach?

### 選項

- **A. Teams with no testers**
- **B. Improved team dynamics**
- **C. Specialist team members**
- **D. Larger team sizes**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-1.5.2` · 原始解答：[p. 13](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=13)

- **a)** 不正確。在全隊辦法中，測試者透過與團隊分享其測試專業知識並指導產品開發，發揮著至關重要的作用。 他們與其他團隊成員合作，以達到所期望的品質水平，並與企業代表合作建立驗收測試。 測試者還與開發者合作確定最佳測試戰略和測試自動化方法
- **b)** 正確。透過最有效地利用每個團隊成員的各種技能組合，全團隊辦法促進團隊的強勢發展，促進強有力的溝通與合作，併產生有利於整個專案的協同效應。
- **c)** 不正確。全隊辦法允許任何具備必要技能和知識的小組成員承擔任何任務，因此專家小組成員不是這種辦法的優勢
- **d)** 不正確。沒有關於採用全隊辦法最佳化隊伍規模的具體指導，也沒有關於規模較大的隊伍更好的建議

## 第 8 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=8)

### 題目

Which of the following statements about the independence of testing is CORRECT?

### 選項

- **A. Independent testers will find defects due to their different technical perspective from developers, but their independence may lead to an adversarial relationship with the developers**
- **B. Developers’ familiarity with their own code means they only find a few defects in it, however their shared software background with testers means these defects would also be found by the testers**
- **C. Independent testing requires testers who are outside the developer’s team and ideally from outside the organization, however these testers find it difficult to understand the application domain**
- **D. Testers from outside the developer’s team are more independent than testers from within the team, but the testers from within the team are more likely to be blamed for delays in product release**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-1.5.3` · 原始解答：[p. 14](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=14)、[p. 15](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=15)

- **a)** 正確。測試獨立的主要好處是，與開發者相比，測試者更有可能識別出不同型別的故障和缺陷，因為他們的背景，技術觀點，以及潛在的偏見，包括認知偏差。 然而，測試獨立性的主要缺點是測試者可能會被隔離出開發團隊，導致溝通問題，缺乏合作，以及潛在的對抗關係，測試者被指責為釋出過程中的延誤和瓶頸。
- **b)** 不正確。開發者對程式碼的熟悉並不意味著他們很少發現其中的缺陷，而這種熟悉意味著他們能夠有效地發現自己程式碼中的許多缺陷。 而與擁有共享背景的開發者和測試者相比，對測試者具有不同背景的開發者通常被引用為測試者和開發者發現不同種類缺陷的原因。
- **c)** 不正確。測試可以在不同的獨立級別進行，從作者不獨立到組織外的測試者高度獨立。 在大多數專案中，使用多層次的獨立性，開發者進行元件測試和元件整合測試，測試團隊進行系統測試和系統整合測試，企業代表進行驗收測試。 因此，測試者可以在開發者的團隊中，不需要來自組織外。 應用程式域的知識將隨案件而變化，不取決於獨立性的程度
- **d)** 不正確。測試可以在不同的獨立級別進行，從作者不獨立到組織外的測試者高度獨立，開發者團隊外的測試者一般比團隊內部的測試者更獨立。 然而，更有理由相信來自團隊外的測試者很可能與開發者更相隔絕，因此更容易被指責為產品放行被拖延。

## 第 9 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=8)

### 題目

Which of the following is a good testing practice that applies to all software development lifecycles?

### 選項

- **A. For each test level, there is a corresponding development level**
- **B. For each test objective, there is a corresponding development objective**
- **C. For every test activity, there is a corresponding user activity**
- **D. For every development activity, there is a corresponding test activity**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-2.1.2` · 原始解答：[p. 15](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=15)、[p. 16](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=16)

- **a)** 不正確。品質控制適用於所有開發活動，即每個軟體開發活動都有相應的測試活動。 然而，我們正試圖將測試層級與發展水平等同起來，儘管我們知道 " 測試層級 " 的含義，但對 " 發展水平 " 一詞沒有共同的理解。
- **b)** 不正確。每個軟體開發活動都有相應的測試活動;然而測試目標卻大相徑庭。 例如，可能有一個測試目標，即確保測試對象遵守合同要求，即在交付之前必須進行某種型別的測試。 在這種情況下，沒有理由有相應的發展目標。
- **c)** 不正確。品質控制適用於所有開發活動，即每個軟體開發活動都有相應的測試活動。 然而，同樣的對稱性並不適用於測試和使用者活動。 例如，有些系統甚至難以識別終端使用者。 此外，一些測試活動側重於開發者(如測試以方便維護),這與開發者沒有任何使用者方面。
- **d)** 正確。品質控制適用於所有開發活動，即每個軟體開發活動都有相應的測試活動。

## 第 10 題（1 Point）

原始題本：[p. 8](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=8)

### 題目

Which of the following is an example of a test-first approach to development?

### 選項

- **A. Component Test-Driven Development**
- **B. Integration Test-Driven Development**
- **C. System Test-Driven Development**
- **D. Acceptance Test-Driven Development**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-2.1.3` · 原始解答：[p. 16](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=16)

- **a)** 不正確。試驗驅動開發不是試驗首發發展方法的正確例子
- **b)** 不正確。綜合試驗-驅動發展不是試驗-第一發展方法的正確例子
- **c)** 不正確。系統測試驅動開發不是測試第一發展方法的正確例子
- **d)** 正確。Acceptance Test-Driven Development ( ATDD )是試驗第一發展方法的出名例子。

## 第 11 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=9)

### 題目

Which of the following provides the BEST description of shift-left?

### 選項

- **A. When agreed by the developers, manual activities on the left-hand side of the test process are automated to support the principle of ‘early testing saves time and money’**
- **B. Where cost-effective, test activities are moved earlier in the software development lifecycle (SDLC) to reduce the total cost of quality by reducing the number of defects found later in the SDLC**
- **C. When they have spare time available, testers are required to automate tests for regression testing, starting with component tests and component integration tests**
- **D. When available, testers are trained to perform tasks early in the SDLC to allow more test activities to be automated later in the SDLC**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-2.1.5` · 原始解答：[p. 16](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=16)、[p. 17](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=17)

- **a)** 不正確。參與 shift left 的實踐旨在軟體開發生命週期( SDLC )初期進行更多的測試活動，將 SDLC 描繪為從左向右移動。 試驗過程的左側沒有這種東西
- **b)** 正確。Shift left 強調在 SDLC 開始早期測試的重要性。 實施 shift left 測試需要額外培訓，在 SDLC 的早期階段，努力和成本增加，但總的節餘應更高
- **c)** 不正確。雖然 regression testing 的自動化元件測試和元件整合測試一般都是有價值的，但這些測試的建立通常由開發者負責，如果遵循連續整合/連續交付( CI/CD )的方法，那麼這些測試將隨程式碼一起提交。 在某些情況下，測試者可能對 regression testing 進行自動化測試，有時甚至對元件測試和元件整合測試進行自動化測試，然而這不屬於 shift left 的一部分，後者在 SDLC 中較早移動測試。
- **d)** 不正確。培訓測試人員在 SDLC 中提前完成任務，將支援 shift left 方法，強調在 SDLC 中提前開始測試的重要性。 然而，將以後在 SDLC 中進行的更多測試活動自動化不是左轉的一部分

## 第 12 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=9)

### 題目

Which of the following is LEAST likely to occur as a result of a retrospective?

### 選項

- **A. The quality of future test objects improves by identifying improvements in development practices**
- **B. Test efficiency improves by speeding up the configuration of test environments through automation**
- **C. End users’ understanding of the development and test processes is improved**
- **D. Automated test scripts are enhanced through feedback from developers**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-2.1.6` · 原始解答：[p. 17](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=17)、[p. 18](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=18)

- **a)** 不正確。追溯性研究的目的之一是確定可能的流程改進，如果加以實施，應可提高開發過程(測試對象)未來產出的品質。 所以，這很可能是因為一個回顧
- **b)** 不正確。追溯試驗的好處包括透過改程序序提高試驗效率。 所以，這很可能是一次回顧的結果
- **c)** 正確。參加回顧研討會的學員通常包括測試者、開發者、建築師、產品所有人和商業分析師，但終端使用者很少被邀請或出席這些會議，他們也不太可能收到這些會議的任何報告。 因此，他們不太可能透過回顧來更多地瞭解和了解發展和測試過程。
- **d)** 不正確。用於測試的回溯性的好處包括透過與開發者聯合評審，提高 testware (包括自動化測試指令碼)的品質。 所以，這很可能是因為一個回顧

## 第 13 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=9)

### 題目

Which of the following test levels is MOST likely being performed if the testing is focused on validation and is not being performed by testers?

### 選項

- **A. Component testing**
- **B. Component integration testing**
- **C. System integration testing**
- **D. Acceptance testing**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-2.2.1` · 原始解答：[p. 18](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=18)、[p. 19](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=19)

- **a)** 不正確。元件測試(也叫單位測試)涉及孤立地測試單個元件，並且大多是針對規格的 verification,而不是針對使用者需要的 validation. 然而，這種測試通常不由測試者進行，因為開發者通常在其開發環境中進行這種測試。
- **b)** 不正確。元件整合測試涉及測試元件之間的介面和相互作用，並且主要是針對規格的 verification,而不是針對使用者需要的 validation. 然而，這種測試通常不由測試者進行，因為開發者通常進行這種測試
- **c)** 不正確。系統整合測試檢查了與其他系統和外部服務的介面，大多數是 verification 對照規格，而不是 validation 對照使用者需要。 這種測試也常常由測試者進行
- **d)** 正確。驗收測試的重點是驗證該系統是否滿足使用者的業務需要，並準備部署。 理想的做法是，由終端使用者進行測試。

## 第 14 題（1 Point）

原始題本：[p. 9](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=9)

### 題目

The navigation system software has been updated due to it suggesting routes that break traffic laws, such as driving the wrong way down one-way streets. Which of the following BEST describes the testing that will be performed?

### 選項

- **A. Only confirmation testing**
- **B. Confirmation testing then regression testing**
- **C. Only regression testing**
- **D. Regression testing then confirmation testing**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-2.2.3` · 原始解答：[p. 19](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=19)

- **a)** 不正確。Confirmation testing  檢查更新是否導致正確執行是有必要的，但這樣就明智地執行 regression testing,以確保在系統未變的領域沒有出現或發現任何缺陷
- **b)** 正確。Confirmation testing 將檢查更新是否產生了正確的執行結果，然後 regression testing 將被用來確保在系統未變的領域沒有引入或發現任何缺陷
- **c)** 不正確。應使用 Regression testing,以確保在進行更新時沒有在系統未變的領域出現或發現任何缺陷，但還必須進行 confirmation testing,檢查更新是否導致正確執行
- **d)** 不正確。Confirmation testing 將檢查更新是否導致正確執行, regression testing 將被用於確保系統未變領域沒有引入或發現缺陷。 然而，當執行(即需要測試更新時), confirmation testing 先於 regression testing

## 第 15 題（1 Point）

原始題本：[p. 10](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=10)

### 題目

Given the following example defects:

- **i.** Two different parts of the design specification disagree due to the complexity of the design
- **ii.** A response time is too long and so makes users lose patience
- **iii.** A path in the code cannot be reached during execution
- **iv.** A variable is declared but never subsequently used in the program
- **v.** The amount of memory needed by the program to generate a report is too high

Which of the following BEST identifies example defects that could be found by static testing (rather than dynamic testing)?

### 選項

- **A. ii, v**
- **B. iii, v**
- **C. i, ii, iv**
- **D. i, iii, iv**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-3.1.3` · 原始解答：[p. 20](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=20)、[p. 21](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=21)

考慮到所列每個例子缺陷:

- **i.** 設計規格的兩個不同部分由於設計的複雜性而存在分歧——這是規格缺陷的例子，包括不一致，模稜兩可，自相矛盾，遺漏，不準確和重複，最容易透過靜態測試找到。
- **ii.** 響應時間太長，讓使用者失去耐心——這是響應時間缺陷的一個例子，這只能在實踐中透過執行程式和測量響應時間來檢測，透過動態測試最容易發現
- **iii.** 執行過程中無法達到程式碼中的路徑——這是編碼缺陷的一個例子，它包括有未定義值的變數，未宣告的變數，重複或無法到達的程式碼，以及過於複雜的程式碼，最容易透過靜態測試找到。
- **iv.** 一個變數被宣佈，但後來從未在程式中使用過——這是編碼缺陷的例子，它包括有未定義值的變數，未宣佈的變數，被重複或無法到達的程式碼，以及過於複雜的程式碼，最容易透過靜態測試找到。
- **v.** 程式生成報告所需的記憶體量太高了——這是效能缺陷的一個例子，它只能透過執行程式和測量所使用的記憶體在實踐中被檢測出，這最容易透過動態測試找到。
- **a)** 不正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 正確。靜態測試的正確匹配是一、三和四

## 第 16 題（1 Point）

原始題本：[p. 10](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=10)

### 題目

Which of the following is a benefit of early and frequent stakeholder feedback?

### 選項

- **A. Changes to requirements are understood and implemented earlier**
- **B. It ensures business stakeholders understand user requirements**
- **C. It allows product owners to change their requirements as often as they want**
- **D. End users are told which requirements will not be implemented prior to release**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-3.2.1` · 原始解答：[p. 21](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=21)

- **a)** 正確。及早和經常在軟體開發過程中獲得利益攸關方的反饋可能非常有益。 它有助於及早溝通潛在的品質問題，可以防止對要求的誤解，並確保更早地理解和落實利益攸關方要求的任何變化。
- **b)** 不正確。反饋來自利益攸關方，因此提供反饋不大可能改善他們對自身使用者要求的理解
- **c)** 不正確。及早和經常在軟體開發過程中獲得利益攸關方的反饋可能非常有益。 它有助於儘早溝通潛在的品質問題，可以防止對要求的誤解，並確保更早地理解和落實利益攸關方要求的任何變化。 然而，由於可以更早地理解和執行所需經費的變動，這並不意味著鼓勵無限期地改變所需經費
- **d)** 不正確。反饋來自利益攸關方，不包括與利益攸關方的溝通。 與終端使用者的通訊可以包括告訴他們哪些要求在釋出前不會得到執行，但理想的情況是完全不應該這樣做

## 第 17 題（1 Point）

原始題本：[p. 11](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=11)

### 題目

Given the following review types:

1. Technical review
2. Informal review
3. Inspection
4. Walkthrough

And the following descriptions:

- **A.** Includes objectives such as gaining consensus, generating new ideas, and motivating authors to improve
- **B.** Includes objectives such as educating reviewers, gaining consensus, generating new ideas and detecting potential defects
- **C.** The main objective is detecting potential defects and it requires metrics collection to support process improvement
- **D.** The main objective is detecting potential defects and it generates no formal documented output

Which of the following BEST matches the review types and the descriptions?

### 選項

- **A. 1A, 2B, 3C, 4D**
- **B. 1A, 2D, 3C, 4B**
- **C. 1B, 2C, 3D, 4A**
- **D. 1C, 2D, 3A, 4B**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-3.2.4` · 原始解答：[p. 22](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=22)、[p. 23](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=23)

考慮到所列每一種審評型別:

- **1.** 技術審評 - 這種審查由技術上合格的審查人員進行，並由主持人領導。 目標是就技術問題達成共識並作出決定，同時評價品質並樹立對工作成果的信心，產生新的想法，激勵和使作者能夠改進和發現異常現象。
- **2.** 非正式審查----主要目標是發現異常。 未定義程序，不需要正式的有檔案記錄的產出
- **3.** 檢查 - 這是最正式的審查型別，遵循完整的一般審查程式。 主要目標是找出最不正常的情況，而其他目標包括評價品質和建立對工作產品的信心，激勵和使作者能夠改進，以及收集可用於加強軟體開發生命週期的衡量標準( SDLC ),包括檢查程式。 提交人不能擔任複審領導或書記
- **4.** 這種審查由作者牽頭，可實現各種目標，如評價品質和建立對工作產品的信心、教育審查者、達成共識、產生新想法、激勵作者並使其能夠改進和發現異常現象。 審查者可在透過程式之前進行個別審查，但這並非強制性的。

A. 包括取得共識、產生新想法並激勵作者改進B等目標。 包括教育審查人員、取得共識、產生新想法並發現異常現象C等目標。 主要目標是發現異常現象，需要收集衡量尺度以支援流程改進

D類。 主要目標是檢測出異常現象，它不會產生正式記錄的產出

因此:

- **a)** 不正確。
- **b)** 正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 18 題（1 Point）

原始題本：[p. 11](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=11)

### 題目

Which of the following is a factor that contributes to a successful review?

### 選項

- **A. Ensure management participate as reviewers**
- **B. Split large work products into smaller parts**
- **C. Set reviewer evaluation as an objective**
- **D. Plan to cover one document per review**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-3.2.5` · 原始解答：[p. 23](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=23)、[p. 24](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=24)

- **a)** 不正確。為確保審查取得成功，必須確保管理層對審查過程的支援。 然而，這並不意味著他們應當作為審查者參與。
- **b)** 正確。為確保審評成功，必須將工作成果分成小到足以在合理時間範圍內加以審評的部分，以防止審評員在個別審評會或審評會期間失去重點。
- **c)** 不正確。為確保審查成功，必須明確界定目標和可衡量的退出標準，而不評估參與者
- **d)** 不正確。為確保審查成功，必須將審查分成小塊，以防止審查者在個別審查會或審查會議上失去重點。 所以，你不應該計劃 覆蓋一個檔案每次審查

## 第 19 題（1 Point）

原始題本：[p. 11](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=11)

### 題目

What is the MAIN difference between black-box test techniques and experience-based test techniques?

### 選項

- **A. The test object**
- **B. The test level at which the test technique is used**
- **C. The test basis**
- **D. The software development lifecycle (SDLC) in which the test technique can be used**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-4.1.1` · 原始解答：[p. 24](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=24)、[p. 25](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=25)

- **a)** 不正確。在大多數情況下，黑盒測試技術和基於經驗的測試技術都可用於同一個測試對象。
- **b)** 不正確。黑盒測試技術和基於經驗的測試技術都可以在所有測試級別上使用。
- **c)** 正確。黑盒測試技術(也稱以規格為基礎的技術)是基於對測試對象特定行為的分析而無需參考其內部結構。 因此，測試基礎通常是一個規格。 經驗型測試技術有效利用測試者的知識和經驗來設計和實施測試案例。 這意味著測試者在設計測試時，可能根本不使用規格
- **d)** 不正確。基於經驗的測試技術可以檢測出使用黑盒(和白盒)測試技術可能缺失的缺陷。 因此，基於經驗的測試技術是黑盒測試技術和白盒測試技術的補充，所有SDLC都可以使用黑盒測試技術和基於經驗的測試技術。

## 第 20 題（1 Point）

原始題本：[p. 12](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=12)

### 題目

You are testing a PIN validator, which accepts valid PINs and rejects invalid PINs. A PIN is a sequence of digits. A PIN is valid if it consists of four digits, which are not all the same digit. You have identified the following valid equivalence partitions:

Variable: PIN code length

- The partition “length correct” - four-digit PINs
- The partition “length incorrect” - PINs with length other than 4

Variable: Number of different digits

- The partition “number of different digits correct” - PINs with at least two different digits
- The partition “number of different digits incorrect” - PINs with all digits being the same

Which of the following is the BEST set of input test data to cover the identified equivalence partitions?

### 選項

- **A. 12, 1111, 1234, 12345**
- **B. 1, 123, 1111, 1234**
- **C. 11, 12, 1111, 12345**
- **D. 123, 1222, 12345**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-4.2.1` · 原始解答：[p. 25](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=25)、[p. 26](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=26)

- **a)** 正確。
- **項目：** 數值“12”包括“長度不正確，數字太少”
- **項目：** “1111”包括“長度正確”和“不同數字的數字不正確”
- **項目：** “1234”價值再次涵蓋“長度正確”和“不同數字數正確”
- **項目：** “12345”包括“長度不正確，數字太多”
- **b)** 不正確。所有分割槽都涵蓋在內，但只涵蓋“長度不正確”的下方。
- **c)** 不正確。沒有涵蓋“正確的PIN”的值
- **d)** 不正確。不包括“不同數字的數目”

## 第 21 題（1 Point）

原始題本：[p. 12](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=12)

### 題目

A developer was asked to implement the following business rule:

> INPUT: value (integer number)\
> IF (value ≤ 100 OR value ≥ 200) THEN write “value incorrect”\
> ELSE write “value OK”

You design the test cases using 2-value boundary value analysis.

Which of the following sets of test inputs achieves the greatest coverage?

### 選項

- **A. 100, 150, 200, 201**
- **B. 99, 100, 200, 201**
- **C. 98, 99, 100, 101**
- **D. 101, 150, 199, 200**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.2.2` · 原始解答：[p. 26](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=26)

等同分割槽為:{.、99、100}、{101、102、.、198、199}、{200、201、.}。 因此，有4個邊界值，即:100、101、199和200。 在2-值的BVA中，每個邊界值有2個覆蓋項(邊界值及其最近屬於相鄰分割槽的鄰居). 由於相鄰相鄰的相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰相鄰

因此:

- **a)** 不正確。只有100和200是2個值的BVA的有效覆蓋專案，因此我們實現了50%的覆蓋
- **b)** 不正確。只有100和200是2個值的BVA的有效覆蓋專案，因此我們實現了50%的覆蓋
- **c)** 不正確。只有100個和101個是2個值的BVA的有效覆蓋專案，因此我們實現了50%的覆蓋
- **d)** 正確。101,199和200是2個值BVA的有效覆蓋專案，因此我們實現了75%的覆蓋。

## 第 22 題（1 Point）

原始題本：[p. 13](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=13)

### 題目

You are working on a project to develop a system to analyze driving test results. You have been asked to design test cases based on the following decision table.

| Condition / action | R1 | R2 | R3 |
| --- | --- | --- | --- |
| C1: First attempt at the exam? | - | - | F |
| C2: Theoretical exam passed? | T | F | - |
| C3: Practical exam passed? | T | - | F |
| Issue a driving license? | X |  |  |
| Request additional driving lessons? |  |  | X |
| Request to take the exam again? |  | X |  |

What test data will show that there are contradictory rules in the decision table?

### 選項

- **A. C1 = T, C2 = T, C3 = F**
- **B. C1 = T, C2 = F, C3 = T**
- **C. C1 = T, C2 = T, C3 = T and C1 = F, C2 = T, C3 = T**
- **D. C1 = F, C2 = F, C3 = F**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.2.3` · 原始解答：[p. 26](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=26)、[p. 27](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=27)

- **a)** 不正確。組合(T,T,F)不符合任何規則。 這是遺漏的例子，不是自相矛盾
- **b)** 不正確。組合( T, F, T) 只匹配一列, R2, 所以沒有矛盾
- **c)** 不正確。兩種組合(T,T,T)和(F,T,T)都只匹配一列R1,所以沒有矛盾。
- **d)** 正確。組合(F,F,F)同時匹配R2和R3,但R2和R3有不同的動作，因此這表明了R2和R3之間的矛盾。

## 第 23 題（1 Point）

原始題本：[p. 14](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=14)

### 題目

You are designing test cases based on the following state transition diagram:

[查看題圖（原始題本）](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=14)

What is the MINIMUM number of test cases required to achieve 100% valid transitions coverage?

### 選項

- **A. 3**
- **B. 2**
- **C. 5**
- **D. 6**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-4.2.4` · 原始解答：[p. 27](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=27)

以下三個過渡: " 請求---- > 確認 "、 " 請求清單---- > 確認 " "、 " 請求清單---- > 結束 " 在同一試驗案中不能出現，這表明至少需要三個測試案例。 所有其他過渡都可以與這三種過渡中的一個或幾個組合出現，所以我們需要至少三個測試案例。 事實上，只有三個順序是可能的:TC1:START(室請求) → 要求(可用) → Confirmed(付費) → ENTC2:START(室請求) → 要求(不可用) 等待列表(可用) → Confirmed(付費) → ENTC3:START(室請求) → 要求(不可用) 等待列表(Cancel) → 因此:

- **a)** 正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 24 題（1 Point）

原始題本：[p. 15](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=15)

### 題目

You want to apply branch testing to the code represented by the following control flow graph.

[查看題圖（原始題本）](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=15)

How many coverage items do you need to test?

### 選項

- **A. 2**
- **B. 4**
- **C. 8**
- **D. 7**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-4.3.2` · 原始解答：[p. 27](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=27)、[p. 28](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=28)

在分支測試中，覆蓋項為分支，以控制流圖的邊緣為代表。 控制流圖有8個邊緣。

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 正確。
- **d)** 不正確。

## 第 25 題（1 Point）

原始題本：[p. 15](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=15)

### 題目

How can white-box testing be useful in support of black-box testing?

### 選項

- **A. White-box coverage measures can help testers evaluate black-box tests in terms of the code coverage achieved by these black-box tests**
- **B. White-box coverage analysis can help testers identify unreachable fragments of the source code**
- **C. Branch testing subsumes black-box test techniques, so achieving full branch coverage guarantees achieving full coverage of any black-box technique**
- **D. White-box test techniques can provide coverage items for black-box techniques**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-4.3.3` · 原始解答：[p. 28](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=28)、[p. 29](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=29)

- **a)** 正確。只進行黑盒測試並不能提供實際程式碼覆蓋的尺度。 白盒覆蓋措施為覆蓋提供了客觀的衡量尺度，並提供了必要的資訊，以便進行更多的測試，從而擴大覆蓋範圍，從而增強對守則的信心
- **b)** 不正確。此語句正確，但與黑盒測試無關
- **c)** 不正確。一般來說，白盒測試技術和黑盒測試技術之間沒有關係。
- **d)** 不正確。白盒測試技術用於根據測試對象本身設計測試，而黑盒測試技術則用於根據規格設計測試。 因此，這兩類試驗技術產生的覆蓋專案之間沒有關係。

## 第 26 題（1 Point）

原始題本：[p. 16](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=16)

### 題目

Consider the following list:

- Correct input not accepted
- Incorrect input accepted
- Wrong output format
- Division by zero

What test technique is MOST PROBABLY used by the tester who uses this list when performing testing?

### 選項

- **A. Exploratory testing**
- **B. Fault attack**
- **C. Checklist-based testing**
- **D. Boundary value analysis**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-4.4.1` · 原始解答：[p. 29](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=29)、[p. 30](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=30)

- **a)** 不正確。Exploratory testing 使用測試包機，而不是列出可能的缺陷/故障。 雖然 exploratory testing 可以包含其他測試技術的使用，但在這種情況下，斷層攻擊是最可能的選項。
- **b)** 正確。這是一份可能失敗的清單。 過失攻擊是實施 error guessing 的一種有條不紊的方法，要求測試者建立或獲取可能的錯誤，缺陷和故障清單，並設計測試，識別出與錯誤相關的缺陷，暴露缺陷，或導致故障。
- **c)** 不正確。測試者正在使用專案清單來支援其測試。  error guessing 和 checklist-based testing 都使用這樣的列表，然而這裡的列表是可能的失敗，而不是測試條件，因此MOST PROBABLE測試技術是過失攻擊，它側重於錯誤，缺陷和失敗。
- **d)** 不正確。BVA基於對 equivalence partitions 的邊界值的分析。 上述清單未提及 equivalence partitions 或其邊界

## 第 27 題（1 Point）

原始題本：[p. 16](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=16)

### 題目

Which of the following BEST describes how using checklist-based testing can result in increased coverage?

### 選項

- **A. Checklist items can be defined at a sufficiently low level of detail, so the tester can implement and execute detailed test cases based on these items**
- **B. Checklists can be automated, so each time an automated test execution covers the checklist items, it results in additional coverage**
- **C. Each checklist item should be tested separately and independently, so the elements cover different areas of the software**
- **D. Two testers designing and executing tests based on the same high-level checklist items will typically perform the testing in slightly different ways**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.4.3` · 原始解答：[p. 30](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=30)、[p. 31](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=31)

- **a)** 不正確。雖然測試者確實能夠根據清單實施和執行詳細的測試案例，但它沒有解釋這將如何擴大覆蓋範圍
- **b)** 不正確。核對清單專案不應自動化。 但即使如此，自動化測試指令碼也總是以同樣的方式執行測試，這通常不會導致覆蓋範圍的擴大。
- **c)** 不正確。的確，每個清單專案都應單獨和獨立地進行測試。 但這會影響測試執行令 也不會影響已經達到的覆蓋範圍 所以不會增加覆蓋範圍
- **d)** 正確。如果核對表是高水平的，則實際測試中可能會出現一些可變性，從而可能擴大覆蓋面而減少重複。 如果兩名測試者遵循高水平專案核對表，則每個測試者可能使用不同的測試資料，測試步驟等。 這樣，一個測試器可能會覆蓋另一個測試器沒有覆蓋的一些地區，這將導致覆蓋面增加

## 第 28 題（1 Point）

原始題本：[p. 16](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=16)

### 題目

Which of the following provides the BEST example of a scenario-oriented acceptance criterion?

### 選項

- **A. The application must allow users to delete their account and all associated data upon request**
- **B. When a customer adds an item to their cart and proceeds to checkout, they should be prompted to log in or create an account if they haven’t already done so**
- **C. IF (contain(product(23).Name, cart.products())) THEN return FALSE**
- **D. The website must comply with the ICT Accessibility 508 Standards and ensure that all content is accessible to users with disabilities**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-4.5.2` · 原始解答：[p. 31](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=31)

- **a)** 不正確。這一接受標準說明了該制度必須遵守哪些規則或條例(在這種情況下，是被遺忘的權利)。 這是面向規則的接受標準的例子
- **b)** 正確。這一接受標準描述了聯合國系統必須實現的一個例項情景。 這是面向情景的接受標準的例子
- **c)** 不正確。這個句子看起來更像是執行一些商業規則的一行程式碼。 接受標準應與企業代表合作編寫，因此應以他們理解的語言編寫。 對這些利益攸關方來說，這句話很可能是無法理解的。
- **d)** 不正確。這一接受標準說明該制度必須遵守哪些規則或條例以及如何確保遵守。 因此，這是一個面向規則的接受標準的例子，而不是基於情景的接受標準。

## 第 29 題（1 Point）

原始題本：[p. 17](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=17)

### 題目

You are using acceptance test-driven development and designing test cases based on the following user story:

> As a Regular or Special user, I want to be able to use my electronic floor card, to access specific floors.

Acceptance Criteria:

- **AC1:** Regular users have access to floors 1 to 3
- **AC2:** Floor 4 is only accessible to Special users
- **AC3:** Special users have all the access rights of Regular users

Which test case is the MOST reasonable one to test AC3?

### 選項

- **A. Check that a Regular user can access floors 1 and 3**
- **B. Check that a Regular user cannot access floor 4**
- **C. Check that a Special user can access floor 5**
- **D. Check that a Special user can access floors 1, 2 and 3**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-4.5.3` · 原始解答：[p. 31](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=31)、[p. 32](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=32)

- **a)** 不正確。我們要檢查特殊使用者是否擁有常規使用者的權利，所以我們需要測試特殊使用者的訪問許可權，而不是常規使用者的訪問許可權。
- **b)** 不正確。我們要檢查特殊使用者是否擁有常規使用者的權利，所以我們需要測試特殊使用者的訪問許可權，而不是常規使用者的訪問許可權。
- **c)** 不正確。接受標準中沒有說明第5層。 測試案例不應擴大使用者故事的範圍。 但即使我們想做負向測試 這個測試與AC3沒有直接關係
- **d)** 正確。這樣我們可以檢查特殊使用者能否進入普通使用者可以進入的樓層

## 第 30 題（1 Point）

原始題本：[p. 17](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=17)

### 題目

Which of the following is NOT a purpose of a test plan?

### 選項

- **A. To define test data and expected results for component tests and component integration tests**
- **B. To define as exit criteria from the component test level that “100% statement coverage and 100% branch coverage must be achieved”**
- **C. To describe what fields the test progress report shall contain and what should be the form of this report**
- **D. To explain why system integration testing will be excluded from testing, although the test strategy requires this test level**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-5.1.1` · 原始解答：[p. 32](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=32)

- **a)** 正確。測試計劃可能包括測試資料要求(作為測試方法的一部分),但不包括測試案例的詳細測試資料。 測試資料是測試案例的一部分，而不是測試計劃的一部分。 此外，通常在建立測試計劃時無法定義此類資料，因為對元件的外觀並不完全瞭解。
- **b)** 不正確。測試計劃的目的之一是透過納入入場標準和出場標準，幫助確保測試活動符合既定標準。 程式碼覆蓋標準是元件測試層級的此類標準的例子。
- **c)** 不正確。文件模板是測試計劃的典型內容。 這有助於透過界定標準的溝通或報告方式來便利利益攸關方之間的溝通
- **d)** 不正確。測試計劃的目的之一是證明測試將遵守現有的測試政策和測試策略，或者解釋測試為何偏離這些政策和策略。 這是一個解釋偏差的例子，涉及將(或不)遵循的測試層級

## 第 31 題（1 Point）

原始題本：[p. 18](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=18)

### 題目

At the beginning of each iteration, the team estimates the amount of work (in person-days) they will need to complete during the iteration. Let E(n) be the estimated amount of work for iteration n, and let A(n) be the actual amount of work done in iteration n. From the third iteration, the team uses the following estimation model based on extrapolation:

`E(n) = (3 × A(n − 1) + A(n − 2)) / 4`

The graph shows the estimated and actual amount of work for the first four iterations.

[查看圖表（原始題本）](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=18)

What is the estimated amount of work for iteration #5?

### 選項

- **A. 10.5 person-days**
- **B. 8.25 person-days**
- **C. 6.5 person-days**
- **D. 9.4 person-days**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-5.1.4` · 原始解答：[p. 32](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=32)、[p. 33](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=33)

從圖表來看，我們有:A(4)=6和A(3)=8(後兩個灰盒)。 從我們得到的公式中: E(5) = (3*A(4) + A(3)) / 4 = (3*6+8) / 4 = 26 / 4 = 6.5人日。

因此:

- **a)** 不正確。
- **b)** 不正確。
- **c)** 正確。
- **d)** 不正確。

## 第 32 題（1 Point）

原始題本：[p. 19](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=19)

### 題目

You are preparing a test execution schedule for executing seven test cases TC 1 to TC 7.

The following figure includes the priorities of these test cases (1=highest priority, 3 = lowest priority).

The figure also shows the dependencies between test cases using arrows. For instance, the arrow from TC 4 to TC 5 means that TC 5 can only be executed if TC 4 was previously executed.

[查看題圖（原始題本）](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=19)

Which test case should be executed sixth?

### 選項

- **A. TC 3**
- **B. TC 5**
- **C. TC 6**
- **D. TC 2**

Select ONE option.

### 答案詳解

**正確答案：A** · Learning Objective：`FL-5.1.5` · 原始解答：[p. 33](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=33)

我們希望根據他們的優先事項進行測試，但我們也需要考慮依賴性。 如果我們只考慮優先事項，我們希望首先執行TC 5和TC 7(最高優先順序),然後執行TC 1,TC 3和TC 4,最後執行TC 2和TC 6(最低優先順序). 然而，為了執行TC 7,我們需要先執行TC 4. 為了執行TC 5,我們需要執行TC 4和TC 2,但TC 2被TC 1封鎖了，應該在TC 2之前執行。 因此，為了儘早執行重點1測試案例，前五個測試案例應該是: TC 4 - TC 7 - TC 1 - TC 2 - TC 5. 接下來，我們需要執行TC 3,因為它擁有比TC 6更高的優先順序。 因此，完整的時間表將是TC4 — TC7 — TC1 — TC2 — TC5 — TC3 — TC6。 因此，第六個測試案例將是TC 3.

因此:

- **a)** 正確。
- **b)** 不正確。
- **c)** 不正確。
- **d)** 不正確。

## 第 33 題（1 Point）

原始題本：[p. 19](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=19)

### 題目

What does the test pyramid model show?

### 選項

- **A. That tests may have different priorities**
- **B. That tests may have different granularity**
- **C. That tests may require different coverage criteria**
- **D. That tests may depend on other tests**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-5.1.6` · 原始解答：[p. 33](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=33)、[p. 34](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=34)

- **a)** 不正確。測試金字塔模型沒有提供測試優先順序資訊
- **b)** 正確。測試金字塔模型顯示，不同的測試具有不同的顆粒性水平。
- **c)** 不正確。測試金字塔模型獨立於覆蓋標準
- **d)** 不正確。測試金字塔模型並不顯示不同測試之間的任何關係

## 第 34 題（1 Point）

原始題本：[p. 19](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=19)

### 題目

What is the relationship between the testing quadrants, test levels and test types?

### 選項

- **A. Testing quadrants represent particular combinations of test levels and test types, defining their location in the software development lifecycle**
- **B. Testing quadrants describe the degree of granularity of individual test types performed at each test level**
- **C. Testing quadrants assign the test types that can be performed to the test levels**
- **D. Testing quadrants group test levels and test types by several criteria such as targeting specific stakeholders**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-5.1.7` · 原始解答：[p. 34](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=34)

- **a)** 不正確。根據若干標準，分別測試四象元組測試層級和測試型別。 它們並不代表測試層級和測試型別的任何組合，也與軟體開發生命週期內的任何位置無關。 測試層級和測試型別在測試象限模型中分別處理
- **b)** 不正確。根據若干標準測試四象元組測試層級和測試型別。 它們沒有說明每個試驗級別上進行的個別試驗型別的顆粒度。 在測試層級上，這種模型被稱為測試金字塔
- **c)** 不正確。語句錯誤，因為一般來說任何測試型別都可以在任何測試級別上進行
- **d)** 正確。在Agile軟體開發中測試四角體組測試層級，測試型別，測試活動，測試技術和工作產品。 在這個模型中，測試可以是業務面對或技術面對。 測試可以支援團隊(即指導開發)或批評產品(即對照期望衡量其行為). 這兩個觀點的結合決定了四個四角

## 第 35 題（1 Point）

原始題本：[p. 20](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=20)

### 題目

Which of the following is an example of how product risk analysis may influence the thoroughness and scope of testing?

### 選項

- **A. Continuous risk monitoring allows us to identify an emerging risk as soon as possible**
- **B. Risk identification allows us to implement risk mitigation activities and reduce the risk level**
- **C. The assessed risk level helps us to select the rigor of testing**
- **D. Risk analysis allows us to derive coverage items**

Select ONE option.

### 答案詳解

**正確答案：C** · Learning Objective：`FL-5.2.3` · 原始解答：[p. 34](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=34)、[p. 35](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=35)

- **a)** 不正確。風險監測是風險控制的一部分，而不是風險分析
- **b)** 不正確。風險識別本身並不允許我們開展風險緩解活動。 在風險控制階段確定了緩解行動
- **c)** 正確。這是風險分析如何影響測試的徹底性和範圍的例子。
- **d)** 不正確。覆蓋範圍專案採用測試技術，而不是透過風險分析得出

## 第 36 題（1 Point）

原始題本：[p. 20](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=20)

### 題目

Which of the following activities in the test process makes the MOST use of test progress reports?

### 選項

- **A. Test design**
- **B. Test completion**
- **C. Test analysis**
- **D. Test planning**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-5.3.2` · 原始解答：[p. 35](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=35)

- **a)** 不正確。測試進度報告主要用於測試監測和測試控制，測試完成，而不是測試設計
- **b)** 正確。測試完成期間，當專案、測試層級或測試型別完成時，以及理想情況下達到其退出標準時，編寫測試完成報告。 本報告使用測試進度報告和其他資料中的資訊
- **c)** 不正確。測試進度報告大多用於測試監測和測試控制，測試完成，而不是測試分析
- **d)** 不正確。測試進度報告在測試監測和測試控制以及測試完成過程中使用最多，而不是在測試規劃期間使用

## 第 37 題（1 Point）

原始題本：[p. 20](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=20)

### 題目

Which of the following is NOT an example of how configuration management supports testing?

### 選項

- **A. All commits to the repository are uniquely identified and version controlled**
- **B. All changes in the test environment elements are tracked**
- **C. All requirement specifications are referenced unambiguously in test plans**
- **D. All identified defects have an assigned status**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-5.4.1` · 原始解答：[p. 35](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=35)、[p. 36](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=36)

- **a)** 不正確。當一個使用者報告軟體故障時，由於對承諾的獨特識別，可以從使用者使用的軟體版本(以及測試指令碼的相應版本)重新組裝檔案，從而複製故障並更快地定位缺陷。
- **b)** 不正確。如果測試環境的改變在測試過程中引起出人意料的問題，配置管理允許測試者回滾到之前的環境版本。 這將確保測試能夠繼續進行而不受到變化的影響
- **c)** 不正確。配置管理確保所有已查明的檔案(如要求的規格)和軟體專案在測試檔案(如測試計劃)中明確引用。
- **d)** 正確。這透過缺陷管理而不是配置管理程式來確保

## 第 38 題（1 Point）

原始題本：[p. 21](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=21)

### 題目

Consider the following defect report for a web-based shopping application:

- **Application:** WebShop v0.99
- **Defect:** Login button not working

Steps to Reproduce:

1. Launch the website
2. Click on the login button

- **Expected result:** The user should be redirected to the login page.
- **Actual result:** The login button does not respond when clicked.
- **Severity:** High
- **Priority:** Urgent

What is the MOST important information that is missing from this defect report?

### 選項

- **A. Name of the tester and date**
- **B. Test environment elements and their version numbers**
- **C. Identification of the test object**
- **D. Impact on the interests of stakeholders**

Select ONE option.

### 答案詳解

**正確答案：B** · Learning Objective：`FL-5.5.1` · 原始解答：[p. 36](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=36)

- **a)** 不正確。這很重要，但不如試驗環境要素重要
- **b)** 正確。缺少的重要內容是識別用於測試的瀏覽器和裝置。 瀏覽器和裝置資訊很重要，因為這樣的缺陷可以是瀏覽器——或裝置專用。 例如，一個登入按鈕在一個瀏覽器(或特定瀏覽器的一個版本)上可能效果很好，但在另一個瀏覽器上可能沒有效果。 因此，瀏覽器和裝置資訊可以幫助開發者再現問題，更快地找到問題的根本原因。
- **c)** 不正確。測試對象已識別( WebShop v.
- **d)** 不正確。包括影響，這是嚴重性(高)

## 第 39 題（1 Point）

原始題本：[p. 21](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=21)

### 題目

Tools from which of the following categories help with the organization of test cases, detected defects and configuration management?

### 選項

- **A. Test execution and coverage tools**
- **B. Test design and implementation tools**
- **C. Defect management tools**
- **D. Test management tools**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-6.1.1` · 原始解答：[p. 36](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=36)、[p. 37](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=37)

- **a)** 不正確。測試執行和覆蓋工具有助於測試案例的自動執行和透過執行這些測試案例而實現的覆蓋的衡量。 然而，這些工具無助於組織缺陷和配置管理
- **b)** 不正確。測試設計和測試實施工具有利於生成測試案例，測試資料和測試程式，但無助於組織缺陷和配置管理。
- **c)** 不正確。缺陷管理工具用於管理缺陷，但不是測試工具，也不用於組織測試案例或配置管理
- **d)** 正確。透過促進軟體開發生命週期( SDLC )、要求、測試、缺陷和配置管理的管理，測試管理工具提高了測試流程的效率

## 第 40 題（1 Point）

原始題本：[p. 21](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Questions_v1.6.pdf#page=21)

### 題目

Which of the following is MOST likely to be a benefit of test automation?

### 選項

- **A. The capability of generating test cases without access to the test basis**
- **B. The achievement of increased coverage through more objective assessment**
- **C. The increase in test execution times available with higher processing power**
- **D. The prevention of human errors through greater consistency and repeatability**

Select ONE option.

### 答案詳解

**正確答案：D** · Learning Objective：`FL-6.2.1` · 原始解答：[p. 37](../materials/sample-exams/set-c/ISTQB_CTFL_Sample_Exam_C_Answers_v1.6.pdf#page=37)

- **a)** 不正確。`在無法利用試驗基礎的情況下生成試驗病例的能力 ' 是不可能的。 測試者或工具生成測試案例需要獲得測試基礎
- **b)** 不正確。`透過更客觀的評估擴大覆蓋面 ' 不是測試自動化的直接好處。 測試自動化將更客觀地評估覆蓋範圍，但客觀評估不會增加覆蓋面。 只有利用覆蓋範圍的結果寫出進一步的測試案例，才能擴大覆蓋範圍
- **c)** 不正確。‘高處理功率的測試執行時間的增加'是一個自相矛盾的說法，因為高處理功率通常會縮短執行時間，而增加執行時間並不是好處，因為測試需要更長的時間。
- **d)** 正確。透過提高一致性和可重複性來防止人類出錯是測試自動化的好處，因為測試自動化不能受人類出錯的影響。 例如，它意味著測試是一貫地從要求中得出的，測試資料是系統生成的，並且測試是由一個具有相同頻率的相同順序的工具執行的。
