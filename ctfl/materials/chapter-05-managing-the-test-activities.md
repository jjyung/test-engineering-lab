# 5. Managing the Test Activities – 335 minutes／管理測試活動（335 分鐘）

[章節索引](index.md)

> 來源：[ISTQB® Certified Tester Foundation Level Syllabus v4.0.1（官方 PDF）](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=47)，2024-09-15，pp. 47–57。© International Software Testing Qualifications Board (ISTQB®)。本文為非商業學習用英文原文摘錄，繁體中文為學習用譯文。

## Keywords／關鍵字

**Takeaway:** This chapter introduces the vocabulary for planning, tracking, and completing testing and for managing risks and defects.

defect management, defect report, entry criteria, exit criteria, product risk, project risk, risk, risk analysis, risk assessment, risk control, risk identification, risk level, risk management, risk mitigation, risk monitoring, risk-based testing, test approach, test completion report, test control, test monitoring, test plan, test planning, test progress report, test pyramid, test strategy, testing quadrants

<details>
<summary>繁體中文對照</summary>

缺陷管理（defect management）、缺陷報告（defect report）、進入準則（entry criteria）、退出準則（exit criteria）、產品風險（product risk）、專案風險（project risk）、風險（risk）、風險分析（risk analysis）、風險評估（risk assessment）、風險控制（risk control）、風險識別（risk identification）、風險等級（risk level）、風險管理（risk management）、風險降低（risk mitigation）、風險監控（risk monitoring）、風險導向測試（risk-based testing）、測試方法（test approach）、測試完成報告（test completion report）、測試控制（test control）、測試監控（test monitoring）、測試計畫（test plan）、測試規劃（test planning）、測試進度報告（test progress report）、測試金字塔（test pyramid）、測試策略（test strategy）、測試象限（testing quadrants）。

</details>

## Learning Objectives for Chapter 5／第五章學習目標

**Takeaway:** The three K3 objectives are calculating test effort, prioritizing test cases, and preparing a defect report.

**5.1 Test Planning／測試規劃**

**Takeaway:** Learn what to plan and practice estimating effort and ordering test cases.

- FL-5.1.1 (K2) Exemplify the purpose and content of a test plan
- FL-5.1.2 (K1) Recognize how a tester adds value to iteration and release planning
- FL-5.1.3 (K2) Compare and contrast entry criteria and exit criteria
- FL-5.1.4 (K3) Use estimation techniques to calculate the required test effort
- FL-5.1.5 (K3) Apply test case prioritization
- FL-5.1.6 (K1) Recall the concepts of the test pyramid
- FL-5.1.7 (K2) Summarize the testing quadrants and their relationships with test levels and test types

<details>
<summary>繁體中文對照</summary>

- FL-5.1.1 (K2) 舉例說明測試計畫的目的與內容。
- FL-5.1.2 (K1) 辨認測試人員如何為迭代與發布規劃提供價值。
- FL-5.1.3 (K2) 比較進入準則與退出準則的異同。
- FL-5.1.4 (K3) 使用估算技術計算所需的測試工作量。
- FL-5.1.5 (K3) 應用測試案例排序。
- FL-5.1.6 (K1) 回想測試金字塔的概念。
- FL-5.1.7 (K2) 摘述測試象限及其與測試層級、測試類型的關係。

</details>

**5.2 Risk Management／風險管理**

**Takeaway:** Distinguish project risks from product risks and explain how testing can respond to product risks.

- FL-5.2.1 (K1) Identify risk level by using risk likelihood and risk impact
- FL-5.2.2 (K2) Distinguish between project risks and product risks
- FL-5.2.3 (K2) Explain how product risk analysis may influence thoroughness and test scope
- FL-5.2.4 (K2) Explain what measures can be taken in response to analyzed product risks

<details>
<summary>繁體中文對照</summary>

- FL-5.2.1 (K1) 運用風險發生可能性與風險影響辨識風險等級。
- FL-5.2.2 (K2) 區分專案風險與產品風險。
- FL-5.2.3 (K2) 解釋產品風險分析如何影響測試的徹底程度與範圍。
- FL-5.2.4 (K2) 解釋可採取哪些措施因應已分析的產品風險。

</details>

**5.3 Test Monitoring, Test Control and Test Completion／測試監控、控制與完成**

**Takeaway:** Recognize test metrics and explain what to report, to whom, and how.

- FL-5.3.1 (K1) Recall metrics used for testing
- FL-5.3.2 (K2) Summarize the purposes, content, and audiences for test reports
- FL-5.3.3 (K2) Exemplify how to communicate the status of testing

<details>
<summary>繁體中文對照</summary>

- FL-5.3.1 (K1) 回想測試使用的度量指標。
- FL-5.3.2 (K2) 摘述測試報告的目的、內容與受眾。
- FL-5.3.3 (K2) 舉例說明如何傳達測試狀態。

</details>

**5.4 Configuration Management／組態管理**

**Takeaway:** Explain how configuration management supports testing.

- FL-5.4.1 (K2) Summarize how configuration management supports testing

<details>
<summary>繁體中文對照</summary>

- FL-5.4.1 (K2) 摘述組態管理如何支援測試。

</details>

**5.5 Defect Management／缺陷管理**

**Takeaway:** Practice preparing a defect report from an observed anomaly.

- FL-5.5.1 (K3) Prepare a defect report

<details>
<summary>繁體中文對照</summary>

- FL-5.5.1 (K3) 準備一份缺陷報告。

</details>

## 5.1. Test Planning／測試規劃

**Takeaway:** Test planning connects objectives and constraints to the approach, effort, and execution order.

### 5.1.1. Purpose and Content of a Test Plan／測試計畫的目的與內容

**Takeaway:** A test plan communicates how the team will meet test objectives within its constraints.

A test plan describes the test objectives, resources and processes for a test project. A test plan:

- Documents the means and schedule for achieving test objectives
- Helps to ensure that the performed test activities will meet the established criteria
- Serves as a means of communication with team members and other stakeholders
- Demonstrates that testing will adhere to the existing test policy and test strategy (or explains why the testing will deviate from them)

Test planning guides the testers’ thinking and forces the testers to confront the future challenges related to risks, schedules, people, tools, costs, effort, etc. The process of preparing a test plan is a useful way to think through the efforts needed to achieve the test objectives.

The typical content of a test plan includes:

- Context of testing (e.g., test scope, test objectives, test basis)
- Assumptions and constraints of the test project
- Stakeholders (e.g., roles, responsibilities, relevance to testing, hiring and training needs)
- Communication (e.g., forms and frequency of communication, documentation templates)
- Risk register (e.g., product risks, project risks)
- Test approach (e.g., test levels, test types, test techniques, test deliverables, entry criteria and exit criteria, independence of testing, metrics to be collected, test data requirements, test environment requirements, deviations from the test policy and test strategy)
- Budget and schedule

More details about the test plan and its content can be found in the ISO/IEC/IEEE 29119-3 standard.

<details>
<summary>繁體中文對照</summary>

測試計畫描述測試專案的測試目標、資源與流程。測試計畫：

- 記錄達成測試目標的方法與時程。
- 幫助確保執行的測試活動符合已訂定的準則。
- 作為與團隊成員及其他利害關係人溝通的方式。
- 說明測試將遵循既有的測試政策（test policy）與測試策略（test strategy），或解釋偏離的原因。

測試規劃引導測試人員思考並正視風險、時程、人員、工具、成本、工作量等未來挑戰。擬定測試計畫的過程，有助於仔細評估達成測試目標所需的工作。

測試計畫的典型內容包括：

- 測試背景，例如測試範圍、測試目標與測試依據（test basis）。
- 測試專案的假設與限制。
- 利害關係人，例如角色、職責、與測試的關聯、人員招募與訓練需求。
- 溝通，例如溝通形式、頻率與文件範本。
- 風險登錄表（risk register），例如產品風險與專案風險。
- 測試方法（test approach），例如測試層級、類型、技術、交付物、進入與退出準則、測試獨立性、應收集的指標、測試資料與環境需求，以及與測試政策和策略的差異。
- 預算與時程。

測試計畫及其內容的詳情可參閱 ISO/IEC/IEEE 29119-3 標準。

</details>

### 5.1.2. Tester's Contribution to Iteration and Release Planning／測試人員對迭代與發布規劃的貢獻

**Takeaway:** Release planning sets direction across iterations, while iteration planning turns individual stories into testable work.

In iterative SDLCs, typically two kinds of planning occur: release planning and iteration planning.

Release planning looks ahead to the release of a product, defines and re-defines the product backlog, and may involve refining larger user stories into a set of smaller user stories. It also serves as the basis for the test approach and test plan across all iterations. Testers involved in release planning participate in writing testable user stories and acceptance criteria (see section 4.5), participate in project and quality risk analyses (see section 5.2), estimate test effort associated with user stories (see section 5.1.4), determine the test approach, and plan the testing for the release.

Iteration planning looks ahead to the end of a single iteration and is concerned with the iteration backlog. Testers involved in iteration planning participate in the detailed risk analysis of user stories, determine the testability of user stories, break down user stories into tasks (particularly testing tasks), estimate test effort for all testing tasks, and identify and refine functional and non-functional aspects of the test object.

<details>
<summary>繁體中文對照</summary>

迭代式 SDLC 通常有兩種規劃：發布規劃（release planning）與迭代規劃（iteration planning）。

發布規劃著眼於產品發布，定義並重新定義產品待辦清單（product backlog），也可能將較大的使用者故事細分成數個較小的故事。它也為跨迭代的測試方法與測試計畫奠定基礎。參與發布規劃的測試人員會撰寫可測試的使用者故事與驗收準則（見 4.5 節），參與專案與品質風險分析（見 5.2 節），估算使用者故事的測試工作量（見 5.1.4 節），決定測試方法，並規劃本次發布的測試。

迭代規劃著眼於單次迭代結束，聚焦於迭代待辦清單（iteration backlog）。參與迭代規劃的測試人員會詳細分析使用者故事的風險、判斷其可測試性、將故事拆成任務（尤其是測試任務）、估算所有測試任務的工作量，並識別及細化測試對象的功能與非功能面向。

</details>

### 5.1.3. Entry Criteria and Exit Criteria／進入準則與退出準則

**Takeaway:** Entry criteria establish readiness, while exit criteria establish what counts as completion at each test level.

Entry criteria define the preconditions for undertaking a given activity. If entry criteria are not met, it is likely that the activity will prove to be more difficult, time-consuming, costly, and riskier. Exit criteria define what must be achieved to declare an activity completed. Entry criteria and exit criteria should be defined for each test level, and will differ based on the test objectives.

Typical entry criteria include: availability of resources (e.g., people, tools, environments, test data, budget, time), availability of testware (e.g., test basis, testable requirements, user stories, test cases), and initial quality level of a test object (e.g., all smoke tests have passed).

Typical exit criteria include: measures of thoroughness (e.g., achieved level of coverage, number of unresolved defects, defect density, number of failed test cases), and binary “yes/no” criteria (e.g., planned tests have been executed, static testing has been performed, all defects found are reported, all regression tests are automated).

Running out of time or budget can also be viewed as valid exit criteria. Even without other exit criteria being satisfied, it can be acceptable to end testing under such circumstances, if the stakeholders have reviewed and accepted the risk to go live without further testing.

In Agile software development, exit criteria are often called Definition of Done, defining the team’s objective metrics for a releasable item. Entry criteria that a user story must fulfill to start the development and/or testing activities are called Definition of Ready.

<details>
<summary>繁體中文對照</summary>

進入準則定義執行某項活動前必須具備的條件。若未達成，活動很可能更困難、更耗時、更昂貴且風險更高。退出準則定義宣告活動完成前必須達成的條件。每個測試層級都應定義進入與退出準則，內容會隨測試目標不同而異。

典型的進入準則包括資源可用性（如人員、工具、環境、測試資料、預算、時間）、測試工作產物（testware）可用性（如測試依據、可測試的需求、使用者故事、測試案例），以及測試對象達到初始品質水準（如所有冒煙測試皆通過）。

典型的退出準則包括衡量測試徹底程度的指標（如已達覆蓋程度、未解決缺陷數、缺陷密度、失敗測案數），以及可用「是／否」回答的準則（如已執行規劃的測試、已完成靜態測試、已回報所有發現的缺陷、所有回歸測試均已自動化）。

時間或預算用盡也可視為有效的退出準則。即使其他退出準則尚未達成，只要利害關係人已檢視並接受不再追加測試就上線的風險，仍可在這些情況下結束測試。

在敏捷軟體開發中，退出準則常稱為 Definition of Done（完成定義），規定團隊判定項目是否可發布的客觀指標。使用者故事在開始開發或測試活動之前必須滿足的進入準則，稱為 Definition of Ready（就緒定義）。

</details>

### 5.1.4. Estimation Techniques／估算技術

**Takeaway:** Estimate test effort using historical ratios, current observations, expert consensus, or three weighted estimates.

| Technique | 繁中提示 |
| --- | --- |
| Estimation based on ratios | 用相似專案的歷史比例換算。 |
| Extrapolation | 用當前專案的觀測資料推估後續。 |
| Wideband Delphi | 專家獨立估算，討論差異後重新估算。 |
| Three-point estimation | 以樂觀、最可能、悲觀三點估計工作量和誤差。 |

Test effort estimation involves predicting the amount of test-related work needed to meet the test objectives of a test project. It is important to make it clear to the stakeholders that the estimate is based on a number of assumptions and is always subject to estimation error. Estimation for small tasks is usually more accurate than for the large ones. Therefore, when estimating a large task, it can be decomposed into a set of smaller tasks which then in turn can be estimated.

In this syllabus, the following four estimation techniques are described.

Estimation based on ratios. In this metrics-based technique, figures are collected from previous projects within the organization, which makes it possible to derive “standard” ratios for similar projects. The ratios of an organization’s own projects (e.g., taken from historical data) are generally the best source to use in the estimation process. These standard ratios can then be used to estimate the test effort for the new project. For example, if in the previous project the development-to-test effort ratio was 3:2, and in the current project the development effort is expected to be 600 person-days, the test effort can be estimated to be 400 person-days.

Extrapolation. In this metrics-based technique, measurements are made as early as possible in the current project to gather the data. Having enough observations, the effort required for the remaining work can be approximated by extrapolating this data (usually by applying a mathematical model). This method is very suitable in iterative SDLCs. For example, the team may extrapolate the test effort in the forthcoming iteration as the averaged effort from the last three iterations.

Wideband Delphi. In this iterative, expert-based technique, experts make experience-based estimations. Each expert, in isolation, estimates the effort. The results are collected and if there are deviations of an expert’s estimate that are out of range of the agreed upon boundaries, the experts discuss their current estimates. Each expert is then asked to make a new estimation based on that feedback, again in isolation. This process is repeated until a consensus is reached. Planning Poker is a variant of Wideband Delphi, commonly used in Agile software development. In Planning Poker, estimates are usually made using cards with numbers that represent the effort size.

Three-point estimation. In this expert-based technique, three estimations are made by the experts: the most optimistic estimation (a), the most likely estimation (m) and the most pessimistic estimation (b). The final estimate (E) is their weighted arithmetic mean. In the most popular version of this technique, the estimate is calculated as E = (a + 4\*m + b) / 6. The advantage of this technique is that it allows the experts to calculate the measurement error: SD = (b – a) / 6. For example, if the estimates (in person-hours) are: a=6, m=9 and b=18, then the final estimation is 10±2 person-hours (i.e., between 8 and 12 person-hours), because E = (6 + 4\*9 + 18) / 6 = 10 and SD = (18 – 6) / 6 = 2.

See (Kan 2003, Koomen 2006, Westfall 2009) for these and many other test estimation techniques.

<details>
<summary>繁體中文對照</summary>

測試工作量估算是預測達成測試專案目標所需的測試相關工作量。應讓利害關係人清楚知道，估算是根據多項假設得出的，而且一律存在估算誤差。小任務通常比大任務更容易估得準確，因此可先把大任務拆解成小任務，再逐項估算。

本課綱說明以下四種估算技術。

**比例估算（Estimation based on ratios）。**這是以指標為基礎的技術：從組織以往的專案收集數據，為類似專案推導出「標準」比例。組織自身專案的比例（例如取自歷史資料）通常是估算的最佳來源。這些標準比例接著可用於估算新專案的測試工作量。例如，若前一個專案的開發與測試工作量比例為 3:2，而目前專案的開發工作量預計為 600 人日，測試工作量可估為 400 人日。

**外推法（Extrapolation）。**這是以指標為基礎的技術：在目前專案中儘早量測並收集資料。有足夠觀測值後，可根據這些資料外推剩餘工作所需的工作量，通常會使用數學模型。此方法很適合迭代式 SDLC。例如，團隊可以用最近三次迭代的平均工作量來推估下一次迭代的測試工作量。

**寬頻德爾菲法（Wideband Delphi）。**這是迭代式、以專家判斷為基礎的技術，專家依據經驗估算。每位專家先獨立估算工作量。收集結果後，若有估算差異超過約定範圍，專家便討論目前的估算。接著，各自根據回饋重新獨立估算。重複此過程直到達成共識。規劃撲克（Planning Poker）是 Wideband Delphi 的變體，常用於敏捷軟體開發，通常用印有數字的牌表示工作量大小。

**三點估算法（Three-point estimation）。**這是以專家判斷為基礎的技術，專家提供最樂觀估算（`a`）、最可能估算（`m`）與最悲觀估算（`b`），以其加權算術平均作為最後估算（`E`）。最常見的版本使用 `E = (a + 4*m + b) / 6`。優點是專家也能計算誤差：`SD = (b − a) / 6`。例如以人時為單位，`a = 6`、`m = 9`、`b = 18` 時，`E = (6 + 4*9 + 18) / 6 = 10`、`SD = (18 − 6) / 6 = 2`，因此最後估算為 10 ± 2 人時，即 8 至 12 人時。

這些與其他測試估算技術可參閱 Kan（2003）、Koomen（2006）及 Westfall（2009）。

</details>

### 5.1.5. Test Case Prioritization／測試案例排序

**Takeaway:** Prioritize by risk, coverage, or requirements, and adjust the execution order for dependencies and resource availability.

| Strategy | 繁中提示 |
| --- | --- |
| Risk-based prioritization | 優先測最重要的風險。 |
| Coverage-based prioritization | 優先選覆蓋最多的測案；變體逐次比較新增覆蓋。 |
| Requirements-based prioritization | 優先測利害關係人認定最重要的需求。 |

Once the test cases and test procedures are specified and assembled into test suites, these test suites can be arranged in a test execution schedule that defines the order in which they are to be run. When prioritizing test cases, different factors can be taken into account. The most commonly used test case prioritization strategies are as follows:

- Risk-based prioritization, where the order of test execution is based on the results of risk analysis (see section 5.2.3). Test cases covering the most important risks are executed first.
- Coverage-based prioritization, where the order of test execution is based on coverage (e.g., statement coverage). Test cases achieving the highest coverage are executed first. In another variant, called additional coverage prioritization, the test case achieving the highest coverage is executed first; each subsequent test case is the one that achieves the highest additional coverage.
- Requirements-based prioritization, where the order of test execution is based on the priorities of the requirements traced back to the corresponding test cases. Requirement priorities are defined by stakeholders. Test cases related to the most important requirements are executed first.

Ideally, test cases would be ordered to run based on their priority levels, using, for example, one of the above-mentioned prioritization strategies. However, this practice may not work if the test cases or the features being tested have dependencies. If a test case with a higher priority is dependent on a test case with a lower priority, the lower priority test case must be executed first.

The order of test execution must also take into account the availability of resources. For example, the required test tools, test environments or people that may only be available for a specific time window.

<details>
<summary>繁體中文對照</summary>

測試案例與測試程序訂定並組成測試套件後，可納入測試執行時程表，定義執行順序。測試案例排序可以考量不同因素，最常見的策略如下：

- **風險導向排序（Risk-based prioritization）：**依風險分析結果（見 5.2.3 節）決定執行順序。先執行涵蓋最重要風險的測試案例。
- **覆蓋導向排序（Coverage-based prioritization）：**依覆蓋程度（例如敘述覆蓋）排序，先執行覆蓋程度最高的測試案例。另一種變體稱為額外覆蓋排序（additional coverage prioritization）：先執行覆蓋程度最高的測案，之後每一步都選擇能新增最多覆蓋的測案。
- **需求導向排序（Requirements-based prioritization）：**依可追溯至對應測案的需求優先順序安排執行。需求優先順序由利害關係人定義，最重要的需求所對應的測案先執行。

理想上，可用上述策略之一依優先程度安排測試案例。然而，測試案例或受測功能若有相依性，可能無法照這個順序執行。若高優先測案依賴低優先測案，必須先執行低優先測案。

執行順序也必須考量資源可用性。例如，所需的測試工具、環境或人員可能只在特定時段可用。

</details>

### 5.1.6. Test Pyramid／測試金字塔

**Takeaway:** Use many small, fast, isolated tests and fewer broad, slower end-to-end tests.

The test pyramid is a model showing that different tests may have different granularity. The test pyramid model supports the team in test automation and in test effort allocation by showing that different test objectives are supported by different levels of test automation. The pyramid layers represent groups of tests. The higher the layer, the lower the test granularity, the lower the test isolation (i.e., the degree of dependency on other elements of the system) and the higher the test execution time. Tests in the bottom layer are small, isolated, fast, and check a small piece of functionality, so usually a lot of them are needed to achieve a reasonable coverage. The top layer represents complex, high-level, end-to-end tests. These high-level tests are generally slower than the tests from the lower layers, and they typically check a large piece of functionality, so usually just a few of them are needed to achieve a reasonable level of coverage.

The number and naming of the layers may differ. For example, the original test pyramid model (Cohn 2009) defines three layers: “unit tests”, “service tests” and “UI tests”. Another popular model defines unit (component) tests, integration (component integration) tests, and end-to-end tests. Other test levels (see section 2.2.1) can also be used.

<details>
<summary>繁體中文對照</summary>

測試金字塔（test pyramid）是呈現測試可有不同粒度的模型。它說明不同測試目標由不同層級的自動化測試支援，協助團隊進行測試自動化並分配測試工作量。金字塔各層代表不同測試群組。越上層，測試粒度越粗、隔離程度越低（即越依賴系統的其他元素），執行時間也越長。底層測試規模小、隔離性高、執行快，只檢查一小部分功能，因此通常需要許多測試才能達到合理的覆蓋程度。頂層代表複雜、高層級的端到端測試。這類測試通常比低層測試慢，涵蓋的功能範圍較大，因此通常只需少量測試就能達到合理的覆蓋程度。

層級的數量與名稱可以不同。例如，原始測試金字塔模型（Cohn 2009）定義三層：「unit tests」、「service tests」與「UI tests」。另一種常見模型採用單元（元件）測試、整合（元件整合）測試與端到端測試。也能採用其他測試層級（見 2.2.1 節）。

</details>

### 5.1.7. Testing Quadrants／測試象限

**Takeaway:** Classify tests by their business or technology focus and by whether they guide development or evaluate product behavior.

| Quadrant | 繁中提示 |
| --- | --- |
| Q1 — Technology facing, support the team | 面向技術、支援團隊：元件及元件整合測試。 |
| Q2 — Business facing, support the team | 面向業務、支援團隊：用實例與功能測試檢查驗收準則。 |
| Q3 — Business facing, critique the product | 面向業務、評估產品：探索、易用性與使用者驗收測試。 |
| Q4 — Technology facing, critique the product | 面向技術、評估產品：冒煙與非功能測試（易用性除外）。 |

The testing quadrants, defined by Brian Marick (Marick 2003, Crispin 2008), group the test levels with the appropriate test types, activities, test techniques and work products in the Agile software development. The model supports test management in visualizing these to ensure that all appropriate test types and test levels are included in the SDLC and in understanding that some test types are more relevant to certain test levels than others. This model also provides a way to differentiate and describe the test types to all stakeholders, including developers, testers, and business representatives.

In this model, tests can be business facing or technology facing. Tests can also support the team (i.e., guide the development) or critique the product (i.e., measure its behavior against the expectations). The combination of these two viewpoints determines the four quadrants:

- Quadrant Q1 (technology facing, support the team). This quadrant contains component tests and component integration tests. These tests should be automated and included in the CI process.
- Quadrant Q2 (business facing, support the team). This quadrant contains functional tests, examples, user story tests, user experience prototypes, API testing, and simulations. These tests check the acceptance criteria and can be manual or automated.
- Quadrant Q3 (business facing, critique the product). This quadrant contains exploratory testing, usability testing, user acceptance testing. These tests are user-oriented and often manual.
- Quadrant Q4 (technology facing, critique the product). This quadrant contains smoke tests and non-functional tests (except usability tests). These tests are often automated.

<details>
<summary>繁體中文對照</summary>

Brian Marick 提出的測試象限（testing quadrants；Marick 2003、Crispin 2008），把敏捷軟體開發中的測試層級與適當的測試類型、活動、技術及工作產物分組。此模型有助於測試管理將這些分類視覺化，確認 SDLC 涵蓋適當的測試類型與層級，並理解某些測試類型比較適用於哪些層級。這也讓開發人員、測試人員、業務代表等利害關係人能區分並描述不同測試類型。

測試可以面向業務或技術，也可以支援團隊（引導開發）或評估產品（將產品行為與期望比較）。這兩個面向組合成四個象限：

- **Q1（面向技術、支援團隊）：**包含元件測試與元件整合測試。應將這些測試自動化並納入 CI 流程。
- **Q2（面向業務、支援團隊）：**包含功能測試、實例、使用者故事測試、使用者體驗原型、API 測試與模擬。這些測試用來檢查驗收準則，可手動執行或自動化。
- **Q3（面向業務、評估產品）：**包含探索式測試、易用性測試、使用者驗收測試。這些測試以使用者為中心，通常手動執行。
- **Q4（面向技術、評估產品）：**包含冒煙測試與非功能測試（易用性測試除外），通常會自動化。

</details>

## 5.2. Risk Management／風險管理

**Takeaway:** Risk-based testing uses risk analysis and risk control to select, prioritize, and manage test activities.

Organizations face many internal and external factors that make it uncertain whether and when they will achieve their objectives (ISO 31000). Risk management allows the organizations to increase the likelihood of achieving objectives, improve the quality of their products and increase the stakeholders’ confidence and trust.

The main risk management activities are:

- Risk analysis (consisting of risk identification and risk assessment; see section 5.2.3)
- Risk control (consisting of risk mitigation and risk monitoring; see section 5.2.4)

The test approach, in which test activities are selected, prioritized, and managed based on risk analysis and risk control, is called risk-based testing.

<details>
<summary>繁體中文對照</summary>

組織面對許多內部與外部因素，因此能否及何時達成目標都有不確定性（ISO 31000）。風險管理讓組織提高達成目標的可能性、改善產品品質，並提升利害關係人的信心與信任。

主要的風險管理活動包括：

- 風險分析（risk analysis）：由風險識別與風險評估組成，見 5.2.3 節。
- 風險控制（risk control）：由風險降低與風險監控組成，見 5.2.4 節。

依風險分析與風險控制來選擇、排序和管理測試活動的測試方法，稱為風險導向測試（risk-based testing）。

</details>

### 5.2.1. Risk Definition and Risk Attributes／風險的定義與屬性

**Takeaway:** Use the likelihood and impact of a risk to determine its level and how urgently it warrants attention.

Risk is a potential event, hazard, threat, or situation whose occurrence causes an adverse effect. A risk can be characterized by two factors:

- Risk likelihood – the probability of the risk occurrence (greater than zero and less than one)
- Risk impact (harm) – the consequences of this occurrence

These two factors express the risk level, which is a measure for the risk. The higher the risk level, the more important is its treatment.

<details>
<summary>繁體中文對照</summary>

風險是可能發生的事件、危害、威脅或情況，一旦發生便會造成不利影響。可用兩個因素描述風險：

- **風險發生可能性（risk likelihood）：**風險發生的機率，大於 0 且小於 1。
- **風險影響（risk impact 或 harm）：**風險發生時造成的後果。

這兩個因素共同表示風險等級（risk level），用來衡量風險。風險等級越高，就越需要處理。

</details>

### 5.2.2. Project Risks and Product Risks／專案風險與產品風險

**Takeaway:** Project risks threaten delivery objectives, while product risks concern the quality and consequences of the delivered product.

In software testing one is generally concerned with two types of risks: project risks and product risks.

Project risks are related to the management and control of the project. Project risks include:

- Organizational issues (e.g., delays in work products deliveries, inaccurate estimates, cost cutting)
- People issues (e.g., insufficient skills, conflicts, communication problems, shortage of staff)
- Technical issues (e.g., scope creep, poor tool support)
- Supplier issues (e.g., third-party delivery failure, bankruptcy of the supporting company)

Project risks, when they occur, may have an impact on the project schedule, budget or scope, which affects the project's ability to achieve its objectives.

Product risks are related to the product quality characteristics (e.g., described in the ISO 25010 quality model). Examples of product risks include: missing or wrong functionality, incorrect calculations, runtime errors, poor architecture, inefficient algorithms, inadequate response time, poor user experience, security vulnerabilities. Product risks, when they occur, may result in various negative consequences, including:

- User dissatisfaction
- Loss of revenue, trust, reputation
- Damage to third parties
- High maintenance costs, overload of the help desk
- Criminal penalties
- In extreme cases, physical damage, injuries or even death

<details>
<summary>繁體中文對照</summary>

軟體測試通常關注兩類風險：專案風險與產品風險。

專案風險（project risks）與專案管理和控制有關，包括：

- 組織問題，如工作產物交付延誤、估算不準確、削減成本。
- 人員問題，如技能不足、衝突、溝通問題、人力短缺。
- 技術問題，如範圍蔓延、工具支援不佳。
- 供應商問題，如第三方未能交付、提供支援的公司破產。

專案風險發生時，可能影響專案時程、預算或範圍，進而影響專案達成目標的能力。

產品風險（product risks）與產品品質特性有關，例如 ISO 25010 品質模型所描述的品質特性。產品風險包括功能遺漏或錯誤、計算錯誤、執行時錯誤、架構不佳、演算法效率低、回應時間不符要求、使用者體驗不佳及安全漏洞。產品風險發生時可能造成以下負面後果：

- 使用者不滿。
- 營收、信任或聲譽受損。
- 第三方受害。
- 維護成本高、服務台超出負荷。
- 刑事處罰。
- 極端情況下，可能有實體損害、人身傷害，甚至死亡。

</details>

### 5.2.3. Product Risk Analysis／產品風險分析

**Takeaway:** Identify and assess product risks early to decide what to test, how thoroughly, and in what order.

From a testing perspective, the goal of product risk analysis is to provide an awareness of product risk to focus the test effort in a way that minimizes the residual level of product risk. Ideally, product risk analysis begins early in the SDLC.

Product risk analysis consists of risk identification and risk assessment. Risk identification is about generating a comprehensive list of risks. Stakeholders can identify risks by using various techniques and tools, e.g., brainstorming, workshops, interviews, or cause-effect diagrams. Risk assessment involves: categorization of identified risks, determining their risk likelihood, risk impact and risk level, prioritizing, and proposing ways to handle them. Categorization helps in assigning mitigation actions, because usually risks falling into the same category can be mitigated using a similar approach.

Risk assessment can use a quantitative or qualitative approach, or a mix of them. In the quantitative approach the risk level is calculated as the multiplication of risk likelihood and risk impact. In the qualitative approach the risk level can be determined using a risk matrix.

Product risk analysis may influence the thoroughness and test scope. Its results are used to:

- Determine the test scope to be carried out
- Determine the particular test levels and propose test types to be performed
- Determine the test techniques to be employed and the coverage to be achieved
- Estimate the test effort required for each task
- Prioritize testing in an attempt to find the critical defects as early as possible
- Determine whether any activities in addition to testing could be employed to reduce risk

<details>
<summary>繁體中文對照</summary>

從測試角度來看，產品風險分析的目的，是讓團隊了解產品風險，據此集中測試工作以盡量降低殘餘產品風險。理想上，應在 SDLC 早期就開始分析產品風險。

產品風險分析包括風險識別與風險評估。風險識別著重於產出完整的風險清單。利害關係人可以透過腦力激盪、工作坊、訪談或因果圖等技術與工具來識別風險。風險評估則包括將已識別的風險分類、判定發生可能性、影響及等級、排定優先順序並提出處理方式。分類有助於分派降低風險的措施，因為同類風險通常可採相似方式處理。

風險評估可採定量、定性或混合方法。定量方法以風險發生可能性乘以風險影響，計算風險等級；定性方法則可用風險矩陣判定等級。

產品風險分析可影響測試的徹底程度與範圍。結果可用於：

- 決定應執行的測試範圍。
- 決定適用的測試層級，並提出應執行的測試類型。
- 決定要採用的測試技術與應達成的覆蓋程度。
- 估算各項任務所需的測試工作量。
- 為測試排定優先順序，盡早找出關鍵缺陷。
- 判斷是否可採用測試以外的活動來降低風險。

</details>

### 5.2.4. Product Risk Control／產品風險控制

**Takeaway:** Respond to assessed risks and monitor whether the response works or new risks emerge.

| Response option | 繁中提示 |
| --- | --- |
| Risk mitigation by testing | 透過測試降低風險。 |
| Risk acceptance | 接受風險。 |
| Risk transfer | 移轉風險。 |
| Contingency plan | 準備應變計畫。 |

Product risk control comprises all measures that are taken in response to identified and assessed product risks. Product risk control consists of risk mitigation and risk monitoring. Risk mitigation involves implementing the actions proposed in risk assessment to reduce the risk level. The aim of risk monitoring is to ensure that the mitigation actions are effective, to obtain further information to improve risk assessment, and to identify emerging risks.

With respect to product risk control, once a risk has been analyzed, several response options to risk are possible, e.g., risk mitigation by testing, risk acceptance, risk transfer, or a contingency plan (Veenendaal 2012). Actions that can be taken to mitigate the product risks by testing are as follows:

- Select the testers with the right level of experience and skills, suitable for a given risk type
- Apply an appropriate level of independence of testing
- Perform reviews and static analysis
- Apply the appropriate test techniques and coverage levels
- Apply the appropriate test types addressing the affected quality characteristics
- Perform dynamic testing, including regression testing

<details>
<summary>繁體中文對照</summary>

產品風險控制涵蓋因應已識別與評估之產品風險的所有措施，由風險降低（risk mitigation）與風險監控（risk monitoring）組成。風險降低是執行風險評估提出的行動，以降低風險等級。風險監控的目的，是確認這些行動有效、取得更多資訊以改善評估，並識別新出現的風險。

風險經過分析後，可採取多種產品風險控制措施，例如透過測試降低風險、接受風險、移轉風險或擬定應變計畫（Veenendaal 2012）。透過測試降低產品風險的行動包括：

- 選擇具備適合該類風險之經驗與技能的測試人員。
- 採用適當程度的測試獨立性。
- 執行審查和靜態分析。
- 採用合適的測試技術與覆蓋程度。
- 採用能處理受影響品質特性的測試類型。
- 執行動態測試，包括回歸測試。

</details>

## 5.3. Test Monitoring, Test Control and Test Completion／測試監控、控制與完成

**Takeaway:** Monitoring gathers evidence, control acts on it, and completion consolidates results and lessons at milestones.

Test monitoring is concerned with gathering information about testing. This information is used to assess test progress and to measure whether the exit criteria or the test tasks associated with the exit criteria are satisfied, such as meeting the targets for coverage of product risks, requirements, or acceptance criteria.

Test control uses the information from test monitoring to provide, in a form of the control directives, guidance and the necessary corrective actions to achieve the most effective and efficient testing. Examples of control directives include:

- Reprioritizing tests when an identified risk becomes an issue
- Re-evaluating whether a test item meets entry criteria or exit criteria due to rework
- Adjusting the test schedule to address a delay in the delivery of the test environment
- Adding new resources when and where needed

Test completion collects data from completed test activities to consolidate experience, testware, and any other relevant information. Test completion activities occur at project milestones such as when a test level is completed, an agile iteration is finished, a test project is completed (or cancelled), a software system is released, or a maintenance release is completed.

<details>
<summary>繁體中文對照</summary>

測試監控（test monitoring）收集測試資訊，用來評估測試進度，並衡量是否滿足退出準則或完成與之相關的測試任務，例如是否達成產品風險、需求或驗收準則的覆蓋目標。

測試控制（test control）運用測試監控取得的資訊，以控制指示提供引導及必要的修正行動，使測試盡可能有效且有效率。控制指示的例子包括：

- 已識別的風險實際發生並成為問題時，重新排序測試。
- 因返工而重新評估受測項目是否滿足進入或退出準則。
- 為因應測試環境交付延遲而調整測試時程。
- 在有需要的時點與工作項目增加資源。

測試完成（test completion）從已完成的測試活動收集資料，彙整經驗、測試工作產物及其他相關資訊。測試完成活動發生在專案里程碑，例如完成某個測試層級、結束敏捷迭代、結束或取消測試專案、發布軟體系統，或完成維護版本發布。

</details>

### 5.3.1. Metrics used in Testing／測試使用的度量指標

**Takeaway:** Choose metrics that show schedule and budget progress, product quality, and the effectiveness of testing.

| Metric category | 繁中提示 |
| --- | --- |
| Project progress metrics | 任務、人力與工作量。 |
| Test progress metrics | 測案、環境與執行進度。 |
| Product quality metrics | 可用性、回應時間等。 |
| Defect metrics | 缺陷數量、優先程度與密度等。 |
| Risk metrics | 殘餘風險。 |
| Coverage metrics | 需求或程式碼覆蓋率等。 |
| Cost metrics | 測試與品質成本。 |

Test metrics are gathered to show progress against the planned test schedule and budget, the current quality of the test object, and the effectiveness of the test activities with respect to the test objectives or an iteration goal. Test monitoring gathers a variety of metrics to support the test control and test completion.

Common test metrics include:

- Project progress metrics (e.g., task completion, resource usage, test effort)
- Test progress metrics (e.g., test case implementation progress, test environment preparation progress, number of test cases run/not run, passed/failed, test execution time)
- Product quality metrics (e.g., availability, response time, mean time to failure)
- Defect metrics (e.g., number and priorities of defects found/fixed, defect density, defect detection percentage)
- Risk metrics (e.g., residual risk level)
- Coverage metrics (e.g., requirements coverage, code coverage)
- Cost metrics (e.g., cost of testing, organizational cost of quality)

<details>
<summary>繁體中文對照</summary>

收集測試指標，是為了呈現相對於測試時程與預算的進度、測試對象目前的品質，以及測試活動在達成測試目標或迭代目標方面的成效。測試監控會收集多種指標，以支援測試控制及測試完成。

常見的測試指標包括：

- **專案進度指標：**如任務完成情形、資源使用、測試工作量。
- **測試進度指標：**如測試案例實作進度、測試環境準備進度、已執行／未執行或通過／失敗的測案數、測試執行時間。
- **產品品質指標：**如可用性、回應時間、平均失效時間（mean time to failure）。
- **缺陷指標：**如已發現／已修正缺陷的數量與優先程度、缺陷密度、缺陷偵測百分比。
- **風險指標：**如殘餘風險等級。
- **覆蓋指標：**如需求覆蓋率、程式碼覆蓋率。
- **成本指標：**如測試成本、組織的品質成本。

</details>

### 5.3.2. Purpose, Content and Audience for Test Reports／測試報告的目的、內容與受眾

**Takeaway:** Progress reports support decisions during testing, while completion reports evaluate a finished activity and inform later work.

Test reporting summarizes and communicates test information during and after testing. Test progress reports support the ongoing test control and must provide enough information to make modifications to the test schedule, resources, or test plan, when such changes are needed due to deviation from the plan or changed circumstances. Test completion reports summarize a specific test activity (e.g., test level, test cycle, iteration) and can give information for subsequent testing.

During test monitoring and test control, the test team generates test progress reports for stakeholders to keep them informed. Test progress reports are usually generated on a regular basis (e.g., daily, weekly, etc.) and include:

- Testing period
- Test progress (e.g., ahead or behind schedule), including any notable deviations
- Impediments for testing, and their workarounds
- Test metrics (see section 5.3.1 for examples)
- New and changed risks within testing period
- Testing planned for the next period

A test completion report is prepared during test completion, when a project, test level, or test type is complete and when, ideally, its exit criteria have been met. This report uses test progress reports and other data. Typical test completion reports include:

- Test summary
- Testing and product quality evaluation based on the original test plan (i.e., test objectives and exit criteria)
- Deviations from the test plan (e.g., differences from the planned test schedule, duration, and effort).
- Testing impediments and workarounds
- Test metrics based on test progress reports
- Unmitigated risks, defects not fixed
- Lessons learned that are relevant to the testing

Different audiences require different information in the reports and influence the degree of formality and the frequency of test reporting. Test progress reporting to others in the same team is often frequent and informal, while test completion reporting follows a set template and occurs only once.

The ISO/IEC/IEEE 29119-3 standard includes templates and examples for test progress reports (called test status reports) and test completion reports.

<details>
<summary>繁體中文對照</summary>

測試報告在測試進行中和結束後彙整並傳達測試資訊。測試進度報告支援持續的測試控制；若偏離計畫或情況改變而需要修正，就必須提供足夠資訊來調整測試時程、資源或測試計畫。測試完成報告彙整特定測試活動（例如某個測試層級、測試週期或迭代），也能為之後的測試提供資訊。

在測試監控與測試控制期間，測試團隊會提供進度報告，讓利害關係人了解情況。測試進度報告通常定期產出，例如每天或每週，內容包括：

- 測試期間。
- 測試進度，例如超前或落後時程，以及任何顯著的偏差。
- 測試遇到的阻礙及其替代做法。
- 測試指標（例子見 5.3.1 節）。
- 測試期間新增與變動的風險。
- 下一期間規劃的測試。

當專案、測試層級或測試類型結束時，會在測試完成階段準備測試完成報告；理想上，此時已滿足退出準則。這份報告會使用測試進度報告及其他資料。典型的測試完成報告包括：

- 測試摘要。
- 依原始測試計畫（即測試目標與退出準則）評估測試與產品品質。
- 偏離測試計畫之處，例如時程、期間與工作量和計畫的差異。
- 測試阻礙與替代做法。
- 取自測試進度報告的測試指標。
- 尚未降低的風險及尚未修正的缺陷。
- 與測試相關的經驗教訓。

不同受眾需要的報告資訊不同，也會影響報告的正式程度與頻率。向同一團隊成員回報測試進度，通常頻繁且較不正式；測試完成報告則依固定範本撰寫，只產出一次。

ISO/IEC/IEEE 29119-3 標準提供測試進度報告（稱為 test status report）與測試完成報告的範本及例子。

</details>

### 5.3.3. Communicating the Status of Testing／溝通測試狀態

**Takeaway:** Tailor the channel and formality of test status updates to the audience, team, and organizational needs.

The best means of communicating test status varies, depending on test management concerns, organizational test strategies, regulatory standards, or, in the case of self-organizing teams (see section 1.5.2), on the team itself. The options include:

- Verbal communication with team members and other stakeholders
- Dashboards (e.g., CI/CD dashboards, task boards, and burn-down charts)
- Electronic communication channels (e.g., email, chat)
- Online documentation
- Formal test reports (see section 5.3.2)

One or more of these options can be used. More formal communication may be more appropriate for distributed teams where direct face-to-face communication is not always possible due to geographical distance or time differences. Typically, different stakeholders are interested in different types of information, so communication should be tailored accordingly.

<details>
<summary>繁體中文對照</summary>

最適合的測試狀態溝通方式，取決於測試管理的考量、組織測試策略、監管標準；若是自組織團隊（見 1.5.2 節），則取決於團隊本身。可選方式包括：

- 與團隊成員及其他利害關係人口頭溝通。
- 儀表板，例如 CI/CD 儀表板、任務板和燃盡圖。
- 電子溝通管道，例如電子郵件、即時聊天。
- 線上文件。
- 正式測試報告（見 5.3.2 節）。

可採用一種或多種方式。分散式團隊可能因地理距離或時差，無法時常面對面交流，因此較正式的溝通方式可能更適合。不同利害關係人通常關心不同類型的資訊，應相應調整溝通內容。

</details>

## 5.4. Configuration Management／組態管理

**Takeaway:** Identify and version configuration items so their relationships remain traceable and earlier test results can be reproduced.

In testing, configuration management (CM) provides a discipline for identifying, controlling, and tracking work products such as test plans, test strategies, test conditions, test cases, test scripts, test results, test logs, and test reports as configuration items.

For a complex configuration item (e.g., a test environment), CM records the items it consists of, their relationships, and versions. If the configuration item is approved for testing, it becomes a baseline and can only be changed through a formal change control process.

Configuration management keeps a record of changed configuration items when a new baseline is created. It is possible to revert to a previous baseline to reproduce previous test results.

To properly support testing, CM ensures the following:

- All configuration items, including test items (individual parts of the test object), are uniquely identified, version controlled, tracked for changes, and related to other configuration items so that traceability can be maintained throughout the test process
- All identified documentation and software items are referenced unambiguously in testware

Continuous integration, continuous delivery, continuous deployment and the associated testing are typically implemented as part of an automated DevOps pipeline (see section 2.1.4), in which automated CM is normally included.

<details>
<summary>繁體中文對照</summary>

測試中的組態管理（configuration management，CM），是將測試計畫、測試策略、測試條件、測試案例、測試腳本、測試結果、測試紀錄及測試報告等工作產物視為組態項目，並有系統地識別、控制及追蹤。

對於複雜的組態項目（例如測試環境），組態管理會記錄組成項目、彼此關係與版本。組態項目經核准供測試使用後，就成為基準（baseline），只能透過正式的變更控制流程修改。

建立新基準時，組態管理會保留已變更組態項目的紀錄。可回到先前的基準以重現先前的測試結果。

為妥善支援測試，組態管理確保：

- 所有組態項目，包括受測項目（即測試對象的個別部分），都有唯一識別、版本控制、變更追蹤，並建立與其他組態項目的關聯，以便在整個測試流程維持可追溯性。
- 所有已識別的文件與軟體項目，都能在測試工作產物中被明確引用。

持續整合、持續交付、持續部署及其相關測試，通常在自動化 DevOps pipeline（見 2.1.4 節）中實作；其中一般也包含自動化組態管理。

</details>

## 5.5. Defect Management／缺陷管理

**Takeaway:** Record anomalies from discovery to closure, with enough context and evidence for others to reproduce and resolve confirmed defects.

Since one of the major test objectives is to find defects, an established defect management process is essential. Although we refer to "defects" here, the reported anomalies may turn out to be real defects or something else (e.g., false–positive result, change request) - this is resolved during the process of dealing with the defect reports. Anomalies may be reported during any phase of the SDLC and the form depends on the SDLC. At a minimum, the defect management process includes a workflow for handling individual defects or anomalies from their discovery to their closure and rules for their classification. The workflow typically comprises activities to log the reported anomalies, analyze and classify them, decide on a suitable response such as to fix or keep it as it is and finally to close the defect report. The process must be followed by all involved stakeholders. It is advisable to handle defects from static testing (especially static analysis) in a similar way.

Typical defect reports have the following objectives:

- Provide those responsible for handling and resolving reported defects with sufficient information to resolve the issue
- Provide a means of tracking the quality of the work product
- Provide ideas for improvement of the development and test process

A defect report logged during dynamic testing typically includes:

- Unique identifier
- Title with a short summary of the anomaly being reported
- Date when the anomaly was observed, issuing organization, and author, including their role
- Identification of the test object and test environment
- Context of the defect (e.g., test case being run, test activity being performed, SDLC phase, and other relevant information such as the test technique, checklist or test data being used)
- Description of the failure to enable reproduction and resolution including the test steps that detected the anomaly, and any relevant test logs, database dumps, screenshots, or recordings
- Expected results and actual results
- Severity of the defect (degree of impact) on the interests of stakeholders or requirements
- Priority to fix
- Status of the defect (e.g., open, deferred, duplicate, waiting to be fixed, awaiting confirmation testing, re-opened, closed, rejected)
- References (e.g., to the test case)

Some of this data may be automatically included when using defect management tools (e.g., identifier, date, author and initial status). Document templates for a defect report and example defect reports can be found in the ISO/IEC/IEEE 29119-3 standard, which refers to defect reports as incident reports.

<details>
<summary>繁體中文對照</summary>

找出缺陷是測試的主要目標之一，因此必須建立缺陷管理流程。雖然這裡稱為「缺陷」，通報的異常可能確實是缺陷，也可能是誤報、變更請求或其他情況，會在處理缺陷報告的過程中釐清。SDLC 的任何階段都可能通報異常，通報形式取決於 SDLC。缺陷管理流程至少應包括個別缺陷或異常從發現到結案的處理流程，以及分類規則。此流程通常包括記錄通報的異常、分析與分類、決定適當的處置（例如修正或維持現狀），最後關閉缺陷報告。所有相關利害關係人都必須遵循這套流程。建議以相似方式處理在靜態測試（尤其是靜態分析）中發現的缺陷。

典型的缺陷報告有下列目標：

- 提供負責處理及解決缺陷的人員足夠的資訊，讓他們可以解決問題。
- 提供追蹤工作產物品質的方式。
- 提供改善開發與測試流程的想法。

動態測試中建立的缺陷報告通常包括：

- 唯一識別碼。
- 簡述通報異常的標題。
- 觀察到異常的日期、提報組織，以及作者與其角色。
- 測試對象及測試環境的識別資訊。
- 缺陷背景，例如當時執行的測試案例或測試活動、SDLC 階段，以及使用的測試技術、檢查表或測試資料等相關資訊。
- 能讓他人重現及解決問題的失效描述，包括發現異常的測試步驟，以及相關的測試紀錄、資料庫傾印、螢幕截圖或錄影。
- 預期結果與實際結果。
- 缺陷嚴重程度（severity），即對利害關係人的利益或對需求的影響程度。
- 修正優先順序（priority）。
- 缺陷狀態，例如已開啟、延後、重複、等待修正、等待確認測試、重新開啟、已關閉或已駁回。
- 相關參照，例如對應的測試案例。

使用缺陷管理工具時，部分資料可能自動填入，例如識別碼、日期、作者與初始狀態。ISO/IEC/IEEE 29119-3 標準提供缺陷報告的文件範本與範例，並將缺陷報告稱為 incident report（事件報告）。

</details>
