# 1. Fundamentals of Testing – 180 minutes／測試基礎（180 分鐘）

[章節索引](index.md)

> 來源：[ISTQB® Certified Tester Foundation Level Syllabus v4.0.1（官方 PDF）](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=14)，2024-09-15，pp. 14–23。© International Software Testing Qualifications Board (ISTQB®)。本文為非商業學習用英文原文摘錄。 繁體中文為學習用譯文。

**閱讀方式：** 快速複習可掃讀各節的 **Key takeaway**；練習英文時先讀原文，需要時再展開「繁體中文對照」。

## Keywords／關鍵字

coverage, debugging, defect, error, failure, quality, quality assurance, root cause, test analysis, test basis, test case, test completion, test condition, test control, test data, test design, test execution, test implementation, test monitoring, test object, test objective, test planning, test procedure, test process, test result, testing, testware, traceability, validation, verification

<details>
<summary>繁體中文對照</summary>

覆蓋率（coverage）、除錯（debugging）、缺陷（defect）、人為錯誤（error）、失效（failure）、品質（quality）、品質保證（quality assurance）、根本原因（root cause）、測試分析（test analysis）、測試依據（test basis）、測試案例（test case）、測試結案（test completion）、測試條件（test condition）、測試控制（test control）、測試資料（test data）、測試設計（test design）、測試執行（test execution）、測試實作（test implementation）、測試監控（test monitoring）、測試對象（test object）、測試目標（test objective）、測試規劃（test planning）、測試程序（test procedure）、測試流程（test process）、測試結果（test result）、測試（testing）、測試工作產物（testware）、可追溯性（traceability）、確認（validation）、驗證（verification）。

</details>

## Learning Objectives for Chapter 1／第一章學習目標

### 1.1 What is Testing?／什麼是測試？

- FL-1.1.1 (K1) Identify typical test objectives
- FL-1.1.2 (K2) Differentiate testing from debugging

<details>
<summary>繁體中文對照</summary>

- FL-1.1.1 (K1) 辨識常見的測試目標。
- FL-1.1.2 (K2) 區分測試與除錯。

</details>

### 1.2 Why is Testing Necessary?／為什麼需要測試？

- FL-1.2.1 (K2) Exemplify why testing is necessary
- FL-1.2.2 (K1) Recall the relation between testing and quality assurance
- FL-1.2.3 (K2) Distinguish between root cause, error, defect, and failure

<details>
<summary>繁體中文對照</summary>

- FL-1.2.1 (K2) 舉例說明為什麼需要測試。
- FL-1.2.2 (K1) 回憶測試與品質保證的關係。
- FL-1.2.3 (K2) 區分根本原因、人為錯誤、缺陷與失效。

</details>

### 1.3 Testing Principles／測試原則

- FL-1.3.1 (K2) Explain the seven testing principles

<details>
<summary>繁體中文對照</summary>

- FL-1.3.1 (K2) 解釋七項測試原則。

</details>

### 1.4 Test Activities, Testware and Test Roles／測試活動、Testware 與測試角色

- FL-1.4.1 (K2) Explain the different test activities and related tasks
- FL-1.4.2 (K2) Explain the impact of context on the test process
- FL-1.4.3 (K2) Differentiate the testware that supports the test activities
- FL-1.4.4 (K2) Explain the value of maintaining traceability
- FL-1.4.5 (K2) Compare the different roles in testing

<details>
<summary>繁體中文對照</summary>

- FL-1.4.1 (K2) 解釋不同的測試活動及相關任務。
- FL-1.4.2 (K2) 解釋情境如何影響測試流程。
- FL-1.4.3 (K2) 區分支援各項測試活動的 Testware。
- FL-1.4.4 (K2) 解釋維護可追溯性的價值。
- FL-1.4.5 (K2) 比較不同的測試角色。

</details>

### 1.5 Essential Skills and Good Practices in Testing／測試的必要技能與良好實務

- FL-1.5.1 (K2) Give examples of the generic skills required for testing
- FL-1.5.2 (K1) Recall the advantages of the whole team approach
- FL-1.5.3 (K2) Distinguish the benefits and drawbacks of independence of testing

<details>
<summary>繁體中文對照</summary>

- FL-1.5.1 (K2) 舉例說明測試所需的通用技能。
- FL-1.5.2 (K1) 回憶全團隊方法（whole team approach）的優點。
- FL-1.5.3 (K2) 區分測試獨立性的優點與缺點。

</details>

## 1.1. What is Testing?／什麼是測試？

**Key takeaway:** Testing evaluates quality and checks both specified requirements and real user needs.

Software systems are an integral part of our daily life. Most people have had experience with software that did not work as expected. Software that does not work correctly can lead to many problems, including loss of money, time or business reputation, and, in extreme cases, even injury or death.

Software testing assesses software quality and helps reducing the risk of software failure in operation.

Software testing is a set of activities to discover defects and evaluate the quality of software work products. These work products, when being tested, are known as test objects. A common misconception about testing is that it only consists of executing tests (i.e., running the software and checking the test results). However, software testing also includes other activities and must be aligned with the software development lifecycle (see chapter 2).

Another common misconception about testing is that testing focuses entirely on verifying the test object.

While testing involves verification, i.e., checking whether the system meets specified requirements, it also involves validation, which means checking whether the system meets users’ and other stakeholders’ needs in its operational environment.

Testing may be dynamic or static. Dynamic testing involves the execution of software, while static testing does not. Static testing includes reviews (see chapter 3) and static analysis. Dynamic testing uses different types of test techniques and test approaches to derive test cases (see chapter 4).

Testing is not only a technical activity. It also needs to be properly planned, managed, estimated, monitored and controlled (see chapter 5).

Testers use tools (see chapter 6), but it is important to remember that testing is largely an intellectual activity, requiring the testers to have specialized knowledge, use analytical skills and apply critical thinking and systems thinking (Myers 2011, Roman 2018).

The ISO/IEC/IEEE 29119-1 standard provides further information about software testing concepts.

<details>
<summary>繁體中文對照</summary>

軟體系統是日常生活不可或缺的一部分。多數人都遇過軟體未如預期運作的情況。軟體運作不正常可能造成金錢、時間或商譽損失，極端情況下甚至可能導致受傷或死亡。

軟體測試可評估軟體品質，並降低軟體在運作中失效的風險。

軟體測試是一組用來找出缺陷、評估軟體工作產物品質的活動。被測試的工作產物稱為測試對象（test object）。常見的誤解是把測試等同於執行測試，也就是執行軟體並檢查測試結果。實際上，測試還包含其他活動，且必須與軟體開發生命週期（SDLC）配合（見第 2 章）。

另一個常見誤解是，測試只著重於驗證測試對象。

測試包含驗證（verification），也就是檢查系統是否符合明定的需求；也包含確認（validation），也就是檢查系統在實際運作環境中是否滿足使用者及其他利害關係人的需求。

測試可分為動態測試與靜態測試。動態測試會執行軟體；靜態測試不執行軟體，包括審查（見第 3 章）與靜態分析。動態測試會運用不同的測試技術與方法推導測試案例（見第 4 章）。

測試除了技術工作，也需要妥善規劃、管理、估算、監控及控制（見第 5 章）。

測試人員會使用工具（見第 6 章），但測試很大一部分仰賴人的思考，需要專業知識、分析能力、批判性思考與系統思考（Myers 2011、Roman 2018）。

ISO/IEC/IEEE 29119-1 標準提供更多軟體測試概念的資訊。

</details>

### 1.1.1. Test Objectives／測試目標

**Key takeaway:** Test objectives range from finding defects to informing decisions, and vary with context.

The typical test objectives are:

- Evaluating work products such as requirements, user stories, designs, and code
- Causing failures and finding defects
- Ensuring required coverage of a test object
- Reducing the risk level of inadequate software quality
- Verifying whether specified requirements have been fulfilled
- Verifying that a test object complies with contractual, legal, and regulatory requirements
- Providing information to stakeholders to allow them to make informed decisions
- Building confidence in the quality of the test object
- Validating whether the test object is complete and works as expected by the stakeholders

Test objectives can vary, depending upon the context, which includes the work product being tested, the test level, risks, the software development lifecycle (SDLC) being followed, and factors related to the business context, e.g., corporate structure, competitive considerations, or time to market.

<details>
<summary>繁體中文對照</summary>

常見的測試目標包括：

- 評估需求、使用者故事、設計及程式碼等工作產物。
- 觸發失效並找出缺陷。
- 確保測試對象達到所需的覆蓋程度。
- 降低軟體品質不足的風險等級。
- 驗證是否已滿足明定的需求。
- 驗證測試對象是否符合契約、法律及法規要求。
- 提供資訊，讓利害關係人能據以做出決策。
- 建立對測試對象品質的信心。
- 確認測試對象是否完整，並能依利害關係人的預期運作。

測試目標會隨情境而異，包括受測的工作產物、測試層級、風險、採用的 SDLC，以及組織架構、市場競爭或上市時程等業務因素。

</details>

### 1.1.2. Testing and Debugging／測試與除錯

**Key takeaway:** Testing can reveal failures or find defects directly; debugging diagnoses and fixes defects.

Testing and debugging are separate activities. Testing can trigger failures that are caused by defects in the software (dynamic testing) or can directly find defects in the test object (static testing).

When dynamic testing (see chapter 4) triggers a failure, debugging is concerned with finding causes of this failure (defects), analyzing these causes, and eliminating them. The typical debugging process in this case involves:

- Reproduction of a failure
- Diagnosis (finding the defect)
- Fixing the defect

Subsequent confirmation testing checks whether the fixes resolved the problem. Preferably, confirmation testing is done by the same person who performed the initial test. Subsequent regression testing can also be performed, to check whether the fixes are causing failures in other parts of the test object (see section 2.2.3 for more information on confirmation testing and regression testing).

When static testing identifies a defect, debugging is concerned with removing it. There is no need for reproduction or diagnosis, since static testing directly finds defects, and cannot cause failures (see chapter 3).

<details>
<summary>繁體中文對照</summary>

測試與除錯是不同的活動。動態測試可以觸發由軟體缺陷造成的失效；靜態測試可以直接找出測試對象中的缺陷。

動態測試（見第 4 章）觸發失效時，除錯的工作是找出造成失效的缺陷，分析並排除這些缺陷。典型的除錯流程包括：

- 重現失效。
- 診斷（找出缺陷）。
- 修正缺陷。

後續的確認測試（confirmation testing）用來檢查修正是否解決了原問題，最好由最初執行測試的人進行。也可以接著執行迴歸測試（regression testing），檢查修正是否導致測試對象的其他部分失效（兩者詳見第 2.2.3 節）。

靜態測試找出缺陷時，除錯的重點是排除缺陷。由於靜態測試直接找出缺陷，且不會觸發失效，因此無須重現或診斷失效（見第 3 章）。

</details>

## 1.2. Why is Testing Necessary?／為什麼需要測試？

**Key takeaway:** Testing helps achieve agreed test objectives within project constraints.

Testing, as a form of quality control, helps in achieving the agreed upon test objectives within the set scope, time, quality, and budget constraints. Testing’s contribution to success should not be restricted to the test team activities. Any stakeholder can use their testing skills to bring the project closer to success.

Testing components, systems, and associated work products (e.g., documentation) helps to identify defects in software.

<details>
<summary>繁體中文對照</summary>

測試是品質控制的一種形式，協助在既定的範圍、時間、品質與預算限制內達成議定的測試目標。測試帶來的貢獻不限於測試團隊的活動；任何利害關係人都可以運用自己的測試技能，協助專案達成目標。

測試元件、系統及相關工作產物（例如文件），有助於找出軟體缺陷。

</details>

### 1.2.1. Testing’s Contributions to Success／測試如何促成專案成功

**Key takeaway:** Testing finds defects economically, informs release decisions, and represents user needs.

Testing provides a cost-effective means of detecting defects. These defects can then be removed (by debugging – a non-testing activity), so testing indirectly contributes to higher quality test objects.

Testing provides a means of directly evaluating the quality of a test object at various phases in the SDLC.

These measures are used as part of a larger project management activity, contributing to decisions to move to the next phase of the SDLC, such as the release decision.

Testing provides users with indirect representation on the development project. Testers ensure that their understanding of users’ needs are considered throughout the development lifecycle. The alternative is to involve a representative set of users as part of the development project, which is not usually possible due to the high costs and lack of availability of suitable users.

Testing may also be required to meet contractual or legal requirements, or to comply with regulatory standards.

<details>
<summary>繁體中文對照</summary>

測試提供具成本效益的缺陷偵測方式。找到的缺陷可透過除錯排除；除錯並非測試活動，因此測試是間接提升測試對象的品質。

測試也可在 SDLC 的不同階段直接評估測試對象的品質。

這些評估是專案管理的一部分，可作為是否進入 SDLC 下一階段的決策依據，例如是否發布產品。

測試讓使用者的觀點能間接反映在開發專案中。測試人員讓團隊在整個開發生命週期中考量他們所理解的使用者需求。另一種做法是邀請具代表性的使用者直接參與，但通常會受到成本與合適人選可用性的限制。

為了符合契約、法律或監管標準，也可能必須進行測試。

</details>

### 1.2.2. Testing and Quality Assurance (QA)／測試與品質保證（QA）

**Key takeaway:** Testing evaluates the product, while quality assurance improves the processes used to build and test it.

While people often use the terms “testing” and “quality assurance” (QA) interchangeably, testing and QA are not the same.

Testing is a product-oriented, corrective approach that focuses on those activities supporting the achievement of appropriate levels of quality. Testing is a major form of quality control, while others include formal methods (model checking and proof of correctness), simulation and prototyping.

QA is a process-oriented, preventive approach that focuses on the implementation and improvement of processes. It works on the basis that if a good process is followed correctly, then it will generate a good product. QA applies to both the development and testing processes, and is the responsibility of everyone on a project.

Test results are used by QA and testing. In testing they are used to fix defects, while in QA they provide feedback on how well the development and test processes are performing.

<details>
<summary>繁體中文對照</summary>

人們常把「測試」與「品質保證」（QA）混用，但兩者並不相同。

測試是以產品為導向的矯正性方法，著重於有助於達到適當品質水準的活動。測試是品質控制的主要形式之一；其他形式包括形式化方法（模型檢查、正確性證明）、模擬與原型製作。

QA 是以流程為導向的預防性方法，著重於落實並改進流程，其前提是正確遵循良好的流程能產出良好的產品。QA 同時適用於開發與測試流程，是專案所有成員的責任。

測試與 QA 都會使用測試結果：測試結果可作為修正缺陷的依據；QA 則用結果來了解開發與測試流程的成效。

</details>

### 1.2.3. Errors, Defects, Failures, and Root Causes／人為錯誤、缺陷、失效與根本原因

**Key takeaway:** A root cause can lead to a human error that introduces a defect, which may then cause a failure.

Human beings make errors (mistakes), which produce defects (faults, bugs), which in turn may result in failures. Humans make errors for various reasons, such as time pressure, complexity of work products, processes, infrastructure or interactions, or simply because they are tired or lack adequate training.

Defects can be found in documentation, such as a requirements specification or a test script, in source code, or in a supporting work product such as a build file. Defects in work products produced earlier in the SDLC, if undetected, often lead to defective work products later in the lifecycle. If a defect in code is executed, the system may fail to do what it should do, or do something it shouldn’t, causing a failure.

Some defects will always result in a failure if executed, while others will only result in a failure in specific circumstances, and some may never result in a failure.

Errors and defects are not the only cause of failures. Failures can also be caused by environmental conditions, such as when radiation or electromagnetic fields cause defects in firmware.

A root cause is a fundamental reason for the occurrence of a problem (e.g., a situation that leads to an error). Root causes are identified through root cause analysis, which is typically performed when a failure occurs or a defect is identified. It is believed that further similar failures or defects can be prevented or their frequency reduced by addressing the root cause, such as by removing it.

<details>
<summary>繁體中文對照</summary>

人可能犯錯（error），進而在工作產物中引入缺陷（defect，又稱 fault 或 bug），而缺陷可能造成失效（failure）。犯錯的原因很多，例如時間壓力、工作產物、流程、基礎設施或互動方式太複雜，也可能只是因為疲勞或訓練不足。

需求規格、測試指令稿等文件、原始碼，或建置檔等輔助工作產物，都可能存在缺陷。若 SDLC 早期工作產物中的缺陷未被發現，往往會使後續工作產物也帶有缺陷。當含有缺陷的程式碼被執行時，系統可能沒有做該做的事，或做了不該做的事，因而發生失效。

有些缺陷一旦被執行就一定會造成失效，有些只會在特定情況下造成失效，也有些可能永遠不會造成失效。

人為錯誤與缺陷並非失效的唯一來源。環境條件也可能造成失效，例如輻射或電磁場在韌體中引發缺陷。

根本原因（root cause）是問題發生的根本理由，例如導致人為錯誤的情況。通常在發生失效或找到缺陷時，會透過根本原因分析找出根因。處理或排除根因，有助於防止類似失效或缺陷再次發生，或降低其發生頻率。

</details>

## 1.3. Testing Principles／測試原則

**Key takeaway:** The seven principles explain the limits of testing and how to direct test effort.

| # | Principle | 中文速讀 |
| --- | --- | --- |
| 1 | Testing shows the presence, not the absence of defects | 沒找到缺陷，不能證明沒有缺陷。 |
| 2 | Exhaustive testing is impossible | 無法測遍所有情況，應依風險與優先順序取捨。 |
| 3 | Early testing saves time and money | 及早找出缺陷，可減少後續返工。 |
| 4 | Defects cluster together | 多數缺陷往往集中在少數元件。 |
| 5 | Tests wear out | 重複測試較難找到新缺陷，但仍可用於迴歸測試。 |
| 6 | Testing is context dependent | 依風險、產品及專案情境調整測試方法。 |
| 7 | Absence-of-defects fallacy | 符合規格仍可能不符合使用者需求。 |

A number of testing principles offering general guidelines applicable to all testing have been suggested over the years. This syllabus describes seven such principles.

1. Testing shows the presence, not the absence of defects. Testing can show that defects are present in the test object, but cannot prove that there are no defects (Buxton 1970). Testing reduces the probability of defects remaining undiscovered in the test object, but even if no defects are found, testing cannot prove test object correctness.
2. Exhaustive testing is impossible. Testing everything is not feasible except in trivial cases (Manna 1978). Rather than attempting to test exhaustively, test techniques (see chapter 4), test case prioritization (see section 5.1.5), and risk-based testing (see section 5.2), should be used to focus test efforts.
3. Early testing saves time and money. Defects that are removed early in the process will not cause subsequent defects in derived work products. The cost of quality will be reduced since fewer failures will occur later in the SDLC (Boehm 1981). To find defects early, both static testing (see chapter 3) and dynamic testing (see chapter 4) should be started as early as possible.
4. Defects cluster together. A small number of system components usually contain most of the defects discovered or are responsible for most of the operational failures (Enders 1975). This phenomenon is an illustration of the Pareto principle. Predicted defect clusters, and actual defect clusters observed during testing or in operation, are an important input for risk-based testing (see section 5.2).
5. Tests wear out. If the same tests are repeated many times, they become increasingly ineffective in detecting new defects (Beizer 1990). To overcome this effect, existing tests and test data may need to be modified, and new tests may need to be written. However, in some cases, repeating the same tests can have a beneficial outcome, e.g., in automated regression testing (see section 2.2.3).
6. Testing is context dependent. There is no single universally applicable approach to testing. Testing is done differently in different contexts (Kaner 2011).
7. Absence-of-defects fallacy. It is a fallacy (i.e., a misconception) to expect that software verification will ensure the success of a system. Thoroughly testing all the specified requirements and fixing all the defects found could still produce a system that does not fulfill the users’ needs and expectations, that does not help in achieving the customer’s business goals, and that is inferior compared to other competing systems. In addition to verification, validation should also be carried out (Boehm 1981).

<details>
<summary>繁體中文對照</summary>

多年來，人們提出不少適用於各類測試的通用指引。本課綱介紹其中七項。

1. **測試能顯示缺陷存在，無法證明缺陷不存在。** 測試能顯示測試對象中存在缺陷，但不能證明完全沒有缺陷（Buxton 1970）。測試可降低缺陷未被發現的可能性，但即使沒有找到缺陷，也不能證明測試對象正確無誤。
2. **窮盡測試不可能。** 除非情況極為簡單，否則無法測試所有情況（Manna 1978）。應使用測試技術（第 4 章）、測試案例優先排序（第 5.1.5 節）及風險導向測試（第 5.2 節），把測試資源集中在重要的地方。
3. **及早測試能節省時間與成本。** 及早排除缺陷，可以避免缺陷衍生到後續工作產物，也能減少 SDLC 後期的失效並降低品質成本（Boehm 1981）。因此應儘早開始靜態測試（第 3 章）與動態測試（第 4 章）。
4. **缺陷會集中。** 多數已發現的缺陷或實際運作中的失效，通常集中於少數系統元件（Enders 1975）。這是 Pareto 原則的例子。預測的缺陷集中區，以及測試或運作中實際觀察到的集中區，都是風險導向測試的重要依據（第 5.2 節）。
5. **測試會逐漸失去發現新缺陷的效果。** 反覆執行相同測試，找到新缺陷的效果會逐漸下降（Beizer 1990）。因此可能要調整既有測試與測試資料，並新增測試。不過，重複執行同一批測試仍可能有價值，例如自動化迴歸測試（第 2.2.3 節）。
6. **測試取決於情境。** 沒有一套測試方法能適用於所有情境，情境不同，測試方式也會不同（Kaner 2011）。
7. **無缺陷的謬誤。** 以為只要驗證軟體符合規格，系統就一定成功，是一種誤解。即使完整測試所有明定需求並修正所有已發現的缺陷，系統仍可能無法滿足使用者需求與期望、無助於客戶達成業務目標，或表現不如競爭產品。因此除了驗證（verification），也應進行確認（validation）（Boehm 1981）。

</details>

## 1.4. Test Activities, Testware and Test Roles／測試活動、Testware 與測試角色

**Key takeaway:** A test process groups activities that teams adapt to their context and objectives.

Testing is context dependent, but, at a high level, there are common sets of test activities without which testing is less likely to achieve test objectives. These sets of test activities form a test process. The test process can be tailored to a given situation based on various factors. Which test activities are included in this test process, how they are implemented, and when they occur is normally decided as part of the test planning for the specific situation (see section 5.1).

The following sections describe the general aspects of this test process in terms of test activities and tasks, the impact of context, testware, traceability between the test basis and testware, and testing roles.

The ISO/IEC/IEEE 29119-2 standard provides further information about test processes.

<details>
<summary>繁體中文對照</summary>

測試方式會因情境而異，但仍有一些共通活動；缺少這些活動，測試就較難達成目標。這些活動構成測試流程（test process），可依各種因素調整。通常會在測試規劃時，依情境決定要納入哪些活動、如何實施及何時進行（見第 5.1 節）。

以下各節介紹測試活動與任務、情境的影響、Testware、測試依據與 Testware 之間的可追溯性，以及測試角色。

ISO/IEC/IEEE 29119-2 標準提供更多測試流程的資訊。

</details>

### 1.4.1. Test Activities and Tasks／測試活動與任務

**Key takeaway:** Test analysis decides what to test, test design decides how, and test implementation prepares what will be run.

A test process usually consists of the main groups of activities described below. Although many of these activities may appear to follow a logical sequence, they are often implemented iteratively or in parallel.

These testing activities usually need to be tailored to the system and the project.

Test planning consists of defining the test objectives and then selecting an approach that best achieves the objectives within the constraints imposed by the overall context. Test planning is further explained in section 5.1.

Test monitoring and test control. Test monitoring involves the ongoing checking of all test activities and the comparison of actual progress against the plan. Test control involves taking the actions necessary to meet the test objectives. Test monitoring and test control are further explained in section 5.3.

Test analysis includes analyzing the test basis to identify testable features. Associated test conditions are defined and prioritized, taking the related risks and risk levels into account (see section 5.2). The test basis and the test object are also evaluated to identify defects they may contain and to assess their testability. Test analysis is often supported by the use of test techniques (see chapter 4). Test analysis answers the question “what to test?” in terms of measurable coverage criteria.

Test design includes elaborating the test conditions into test cases and other testware (e.g., test charters). This activity often involves the identification of coverage items, which serve as a guide to specify test case inputs. Test techniques (see chapter 4) can be used to support this activity. Test design also includes defining the test data requirements, designing the test environment and identifying the necessary infrastructure and tools. Test design answers the question “how to test?”.

Test implementation includes creating or acquiring the testware necessary for test execution (e.g., test data). Test cases can be organized into test procedures, which are often assembled into test suites.

Manual and automated test scripts are created. Test procedures are prioritized and arranged within a test execution schedule for efficient test execution (see section 5.1.5). The test environment is built and verified to be set up correctly.

Test execution includes running the tests in accordance with the test execution schedule (test runs).

Test execution may be manual or automated. Test execution can take many forms, including continuous testing or pair testing sessions. Actual test results are compared with the expected results. The test results are logged. Anomalies are analyzed to identify their likely causes. This analysis allows us to report the anomalies based on the failures observed (see section 5.5).

Test completion usually occurs at project milestones (e.g., release, end of iteration, test level completion). For any unresolved defects, change requests or product backlog items are created. Any testware that may be useful in the future is identified and archived or handed over to the appropriate teams. The test environment is shut down to an agreed state. The test activities are analyzed to identify lessons learned and improvements for future iterations, releases, or projects (see section 2.1.6). A test completion report is created and communicated to the stakeholders.

<details>
<summary>繁體中文對照</summary>

測試流程通常包含以下幾類主要活動。許多活動看起來有一定順序，實務上卻經常反覆進行或並行執行。

這些測試活動通常需要依系統與專案情況調整。

**測試規劃（test planning）** 包括定義測試目標，並在整體情境的限制下，選擇最能達成目標的方法。詳見第 5.1 節。

**測試監控（test monitoring）** 是持續檢視所有測試活動，並將實際進度與計畫比較。**測試控制（test control）** 則是採取必要行動以達成測試目標。詳見第 5.3 節。

**測試分析（test analysis）** 分析測試依據以找出可測功能，考量相關風險及其等級，定義測試條件並排序（見第 5.2 節）。也會評估測試依據與測試對象，找出可能的缺陷並評估其可測試性。測試分析常運用測試技術（見第 4 章），以可衡量的覆蓋準則回答「要測什麼？」。

**測試設計（test design）** 將測試條件細化成測試案例及其他 Testware（例如 test charter），也常找出覆蓋項目，作為指定測試案例輸入的依據。測試技術（見第 4 章）可支援這項活動。測試設計也包括定義測試資料需求、設計測試環境，以及找出必要的基礎設施與工具，回答「要怎麼測？」。

**測試實作（test implementation）** 包括建立或取得執行測試所需的 Testware（例如測試資料）。可將測試案例編排成測試程序（test procedure），再把測試程序組成測試套件（test suite）。

建立手動與自動化測試指令稿，依優先順序把測試程序排入執行時程，以提高執行效率（見第 5.1.5 節）。同時建置測試環境，並驗證環境設定正確。

**測試執行（test execution）** 是依照測試執行時程進行各次測試。

測試可手動或自動執行，也可採用持續測試、雙人測試等形式。執行時，比對實際與預期結果並記錄測試結果，再分析異常以找出可能原因，依觀察到的失效回報異常（見第 5.5 節）。

**測試結案（test completion）** 通常在專案里程碑進行，例如發布、迭代結束或測試層級完成。對未解決的缺陷建立變更請求或產品待辦項目，辨識未來可能有用的 Testware 並封存或移交給適當團隊，並將測試環境關閉至約定狀態。檢討測試活動，整理經驗與未來迭代、發布或專案可採取的改進（見第 2.1.6 節），再撰寫測試結案報告並向利害關係人說明。

</details>

### 1.4.2. Test Process in Context／情境如何影響測試流程

**Key takeaway:** Stakeholders, risks, constraints, and other contextual factors shape how testing is carried out.

Testing is not performed in isolation. Test activities are an integral part of the development processes carried out within an organization. Testing is also funded by stakeholders and its final goal is to help fulfill the stakeholders’ business needs. Therefore, the way the testing is carried out will depend on a number of contextual factors including:

- Stakeholders (needs, expectations, requirements, willingness to cooperate, etc.)
- Team members (skills, knowledge, level of experience, availability, training needs, etc.)
- Business domain (criticality of the test object, identified risks, market needs, specific legal regulations, etc.)
- Technical factors (type of software, product architecture, technology used, etc.)
- Project constraints (scope, time, budget, resources, etc.)
- Organizational factors (organizational structure, existing policies, practices used, etc.)
- Software development lifecycle (engineering practices, development methods, etc.)
- Tools (availability, usability, compliance, etc.)

These factors will have an impact on many test-related issues, including: test strategy, test techniques used, degree of test automation, required level of coverage, level of detail of testware, test reporting, etc.

<details>
<summary>繁體中文對照</summary>

測試是組織開發流程的一環，由利害關係人提供經費，最終目的是協助滿足其業務需求。測試方式會受到以下情境因素影響：

- 利害關係人：需求、期望、要求及合作意願等。
- 團隊成員：技能、知識、經驗、可投入程度及訓練需求等。
- 業務領域：測試對象的重要程度、已辨識的風險、市場需求及特定法規等。
- 技術因素：軟體類型、產品架構及採用的技術等。
- 專案限制：範圍、時間、預算及資源等。
- 組織因素：組織架構、既有政策及採用的實務等。
- 軟體開發生命週期：工程實務及開發方法等。
- 工具：可取得性、易用性及合規性等。

這些因素會影響測試策略、採用的測試技術、自動化程度、所需的覆蓋程度、Testware 的詳細程度及測試報告方式。

</details>

### 1.4.3. Testware／測試工作產物（Testware）

**Key takeaway:** Testware includes the work products created by each test activity, from test plans to completion reports.

Testware is created as output work products from the test activities described in section 1.4.1. There is a significant variation in how different organizations produce, shape, name, organize and manage their work products. Proper configuration management (see section 5.4) ensures consistency and integrity of work products. The following list of work products is not exhaustive:

- Test planning work products include: test plan, test schedule, risk register, entry criteria and exit criteria (see section 5.1). Risk register is a list of risks together with risk likelihood, risk impact and information about risk mitigation (see section 5.2). Test schedule, risk register, entry criteria and exit criteria are often a part of the test plan.
- Test monitoring and test control work products include: test progress reports (see section 5.3.2), documentation of control directives (see section 5.3) and information about risks (see section 5.2).
- Test analysis work products include: (prioritized) test conditions (e.g., acceptance criteria, see section 4.5.2), and defect reports regarding defects in the test basis (if not fixed directly).
- Test design work products include: (prioritized) test cases, test charters, coverage items, test data requirements and test environment requirements.
- Test implementation work products include: test procedures, manual and automated test scripts, test suites, test data, test execution schedule, and test environment items. Examples of test environment items include: stubs, drivers, simulators, and service virtualizations.
- Test execution work products include: test logs, and defect reports (see section 5.5).
- Test completion work products include: test completion report (see section 5.3.2), action items for improvement of subsequent projects or iterations, documented lessons learned, and change requests (e.g., as product backlog items).

<details>
<summary>繁體中文對照</summary>

Testware 是第 1.4.1 節所述測試活動產出的工作產物。各組織在產製、格式、命名、整理及管理方式上可能有很大差異。適當的組態管理（第 5.4 節）可確保工作產物的一致性與完整性。以下列出常見產物：

- 測試規劃：測試計畫、測試時程、風險登錄表、進入準則及退出準則（見第 5.1 節）。風險登錄表列出風險、發生可能性、影響及緩解資訊（見第 5.2 節）。時程、風險登錄表及進入與退出準則通常是測試計畫的一部分。
- 測試監控與控制：測試進度報告（見第 5.3.2 節）、控制指示的紀錄（見第 5.3 節）及風險資訊（見第 5.2 節）。
- 測試分析：依優先順序排列的測試條件（例如驗收準則，見第 4.5.2 節），以及測試依據中未直接修正的缺陷報告。
- 測試設計：依優先順序排列的測試案例、test charter、覆蓋項目、測試資料需求及測試環境需求。
- 測試實作：測試程序、手動及自動化測試指令稿、測試套件、測試資料、測試執行時程，以及測試環境項目，例如 stub、driver、模擬器及服務虛擬化項目。
- 測試執行：測試日誌與缺陷報告（見第 5.5 節）。
- 測試結案：測試結案報告（見第 5.3.2 節）、後續專案或迭代的改進行動、經驗紀錄及變更請求（例如產品待辦項目）。

</details>

### 1.4.4. Traceability between the Test Basis and Testware／測試依據與 Testware 之間的可追溯性

**Key takeaway:** Linking the test basis to testware, results, and defects helps assess coverage and residual risk.

To implement effective test monitoring and test control, it is important to establish and maintain traceability throughout the test process between the test basis elements, testware associated with these elements (e.g., test conditions, risks, test cases), test results, and defects.

Accurate traceability supports coverage evaluation, so it is very useful if measurable coverage criteria are defined in the test basis. The coverage criteria can function as key performance indicators to drive the activities that show to what extent the test objectives have been achieved (see section 1.1.1). For example:

- Traceability of test cases to requirements can verify that the requirements are covered by test cases.
- Traceability of test results to risks can be used to evaluate the level of residual risk in a test object.

In addition to evaluating coverage, good traceability makes it possible to determine the impact of changes, facilitates audits, and helps meet IT governance criteria. Good traceability also makes test progress reports and test completion reports more easily understandable by including the status of test basis elements. This can also assist in communicating the technical aspects of testing to stakeholders in an understandable manner. Traceability provides information to assess product quality, process capability, and project progress against business goals.

<details>
<summary>繁體中文對照</summary>

為了有效進行測試監控與測試控制，應在整個測試流程中建立並維護測試依據項目、相關 Testware（例如測試條件、風險、測試案例）、測試結果與缺陷之間的可追溯性。

準確的追溯關係可支援覆蓋評估，因此在測試依據中定義可衡量的覆蓋準則很有用。覆蓋準則可作為關鍵績效指標，指引測試活動，並呈現測試目標達成的程度（見第 1.1.1 節）。例如：

- 從測試案例追溯至需求，可驗證需求是否有對應的測試案例覆蓋。
- 從測試結果追溯至風險，可評估測試對象的剩餘風險等級。

良好的可追溯性除了支援覆蓋評估，還能找出變更的影響、協助稽核並滿足 IT 治理準則。測試進度與結案報告若能呈現各測試依據項目的狀態，也更容易理解，有助於向利害關係人說明技術情況。追溯資訊還可用來評估產品品質、流程能力及專案朝業務目標推進的程度。

</details>

### 1.4.5. Roles in Testing／測試角色

**Key takeaway:** The test management role leads the test process, while the testing role handles its technical work.

In this syllabus, two principal roles in testing are covered: a test management role and a testing role. The activities and tasks assigned to these two roles depend on factors such as the project and product context, the skills of the people in the roles, and the organization.

The test management role takes overall responsibility for the test process, test team and leadership of the test activities. The test management role is mainly focused on the activities of test planning, test monitoring, test control and test completion. The way in which the test management role is carried out varies depending on the context. For example, in Agile software development, some of the test management tasks may be handled by the Agile team. Tasks that span multiple teams or the entire organization may be performed by test managers outside of the development team.

The testing role takes overall responsibility for the engineering (technical) aspect of testing. The testing role is mainly focused on the activities of test analysis, test design, test implementation and test execution.

Different people may take on these roles at different times. For example, the test management role can be performed by a team leader, by a test manager, by a development manager, etc. It is also possible for one person to take on the roles of testing and test management at the same time.

<details>
<summary>繁體中文對照</summary>

本課綱涵蓋兩種主要角色：測試管理角色與測試角色。這兩種角色的活動和任務會依專案與產品情境、人員技能及組織而異。

**測試管理角色（test management role）** 對測試流程、測試團隊及測試活動的領導負整體責任，主要著重測試規劃、監控、控制及結案。實際分工視情境而定：例如在 Agile 開發中，部分管理工作可由 Agile 團隊負責；跨團隊或整個組織的工作則可能由開發團隊外的測試經理處理。

**測試角色（testing role）** 對測試的工程與技術面負整體責任，主要著重測試分析、設計、實作與執行。

不同時期可以由不同人擔任這些角色。例如，團隊主管、測試經理或開發經理皆可承擔測試管理角色；同一人也可以兼任兩種角色。

</details>

## 1.5. Essential Skills and Good Practices in Testing／測試的必要技能與良好實務

**Key takeaway:** Effective testers combine practical skills with teamwork and an appropriate degree of independence.

Skill is the ability to do something well that comes from one’s knowledge, practice and aptitude. Good testers should possess some essential skills to do their job well. Good testers should be effective team players and should be able to perform testing on different levels of test independence.

<details>
<summary>繁體中文對照</summary>

技能是透過知識、練習與個人特質形成、能把事情做好的能力。測試人員需要具備必要技能、能有效與團隊合作，也應能在不同的獨立程度下進行測試。

</details>

### 1.5.1. Generic Skills Required for Testing／測試所需的通用技能

**Key takeaway:** Testing calls for technical and domain knowledge, critical thinking, and constructive communication.

While being generic, the following skills are particularly relevant for testers:

- Testing knowledge (to increase effectiveness of testing, e.g., by using test techniques)
- Thoroughness, carefulness, curiosity, attention to details, being methodical (to identify defects, especially the ones that are difficult to find)
- Good communication skills, active listening, being a team player (to interact effectively with all stakeholders, to convey information to others, to be understood, and to report and discuss defects)
- Analytical thinking, critical thinking, creativity (to increase effectiveness of testing)
- Technical knowledge (to increase efficiency of testing, e.g., by using appropriate test tools)
- Domain knowledge (to be able to understand and to communicate with end users/business representatives)

Testers are often the bearers of bad news. It is a common human trait to blame the bearer of bad news.

This makes communication skills crucial for testers. Communicating test results may be perceived as criticism of the product and of its author. Confirmation bias can make it difficult to accept information that disagrees with currently held beliefs. Some people may perceive testing as a destructive activity, even though it contributes greatly to project success and product quality. To try to improve this view, information about defects and failures should be communicated in a constructive way.

<details>
<summary>繁體中文對照</summary>

以下雖是通用技能，但對測試人員特別重要：

- 測試知識：例如運用測試技術，提高測試成效。
- 周全、謹慎、有好奇心、留意細節且做事有條理：有助於找出缺陷，尤其是不容易發現的缺陷。
- 溝通、主動傾聽及團隊合作：有助於與所有利害關係人有效互動、清楚傳達資訊、回報及討論缺陷。
- 分析思考、批判性思考及創造力：有助於提高測試成效。
- 技術知識：例如善用合適的測試工具，提高測試效率。
- 領域知識：有助於理解終端使用者或業務代表，並與他們溝通。

測試人員經常需要傳達壞消息，而人們往往容易責怪帶來壞消息的人。

因此溝通能力對測試人員很重要。傳達測試結果有時會被解讀為對產品或作者的批評；確認偏誤（confirmation bias）也會讓人難以接受與原先信念不一致的資訊。即使測試有助於專案成功及產品品質，有人仍可能把它視為破壞性的活動。以建設性的方式傳達缺陷與失效，可以改善這種觀感。

</details>

### 1.5.2. Whole Team Approach／全團隊方法（Whole Team Approach）

**Key takeaway:** In the whole team approach, everyone shares responsibility for quality.

One of the important skills for a tester is the ability to work effectively in a team context and to contribute positively to the team goals. The whole team approach – a practice coming from Extreme Programming (see section 2.1) – builds upon this skill.

In the whole team approach any team member with the necessary knowledge and skills can perform any task, and everyone is responsible for quality. The team members share the same workspace (physical or virtual), as co-location facilitates communication and interaction. The whole team approach improves team dynamics, enhances communication and collaboration within the team, and creates synergy by allowing the various skill sets within the team to be leveraged for the benefit of the project.

Testers work closely with other team members to ensure that the desired quality levels are achieved. This includes collaborating with business representatives to help them create suitable acceptance tests and working with developers to agree on the test strategy and decide on test automation approaches. Testers can thus transfer testing knowledge to other team members and influence the development of the product.

Depending on the context, the whole team approach may not always be appropriate. For instance, in some situations, such as safety-critical, a high level of test independence may be needed.

<details>
<summary>繁體中文對照</summary>

能有效與團隊合作並對團隊目標有所貢獻，是測試人員的重要技能。源於 Extreme Programming 的全團隊方法（見第 2.1 節）正是以這項技能為基礎。

採用全團隊方法時，具備所需知識與技能的成員可以承擔任何任務，且每位成員都對品質負責。團隊共用實體或虛擬工作空間，以促進溝通與互動。這種做法改善團隊運作、加強溝通與合作，也讓專案能結合成員的不同專長。

測試人員與其他成員密切合作，以達到預期的品質水準。例如，協助業務代表建立合適的驗收測試，並與開發人員共同訂定測試策略與自動化方法。測試人員因此能將測試知識傳給團隊成員，並影響產品開發。

全團隊方法是否適用取決於情境。例如，涉及安全關鍵的系統可能需要較高程度的測試獨立性。

</details>

### 1.5.3. Independence of Testing／測試獨立性

**Key takeaway:** Independent testers bring different perspectives, but separation can make collaboration harder.

A certain degree of independence makes the tester more effective at finding defects due to differences between the author’s and the tester’s cognitive biases (cf. Salman 1995). Independence is not, however, a replacement for familiarity, e.g., developers can efficiently find many defects in their own code.

Work products can be tested by their author (no independence), by the author's peers from the same team (some independence), by testers from outside the author's team but within the organization (high independence), or by testers from outside the organization (very high independence). For most projects, it is usually best to carry out testing with multiple levels of independence (e.g., developers performing component testing and component integration testing, test team performing system and system integration testing, and business representatives performing acceptance testing).

The main benefit of independence of testing is that independent testers are likely to recognize different kinds of failures and defects compared to developers because of their different backgrounds, technical perspectives, and biases. Moreover, an independent tester can verify, challenge, or disprove assumptions made by stakeholders during specification and implementation of the system.

However, there are also some drawbacks. Independent testers may be isolated from the development team, which may lead to a lack of collaboration, communication problems, or an adversarial relationship with the development team. Developers may lose a sense of responsibility for quality. Independent testers may be seen as a bottleneck or be blamed for delays in release.

<details>
<summary>繁體中文對照</summary>

作者與測試人員的認知偏誤不同，因此具備一定的獨立性可讓測試人員更有效地找出缺陷（參見 Salman 1995）。對工作產物的熟悉程度也有獨立性無法取代的價值，例如開發人員就能有效率地在自己的程式碼中找出許多缺陷。

測試可由工作產物的作者執行（無獨立性）、由同團隊同事執行（有一定獨立性）、由組織內但不同團隊的測試人員執行（高度獨立），或由組織外部的測試人員執行（非常高度獨立）。大多數專案通常適合搭配不同層級的獨立性，例如由開發人員做元件與元件整合測試、測試團隊做系統與系統整合測試，業務代表做驗收測試。

測試獨立性的主要優點是，獨立測試人員的背景、技術觀點及認知偏誤與開發人員不同，因此較可能發現不同類型的失效與缺陷。他們也可以驗證、質疑或推翻利害關係人在訂定規格及實作系統時所做的假設。

缺點是獨立測試人員可能與開發團隊疏離，造成合作不足、溝通問題，甚至演變成對立。開發人員也可能失去對品質的責任感，獨立測試人員則可能被視為瓶頸，或被歸咎為發布延遲的原因。

</details>
