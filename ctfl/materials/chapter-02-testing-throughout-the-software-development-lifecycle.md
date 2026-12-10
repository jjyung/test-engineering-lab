# 2. Testing Throughout the Software Development Lifecycle – 130 minutes／軟體開發生命週期中的測試（130 分鐘）

[章節索引](index.md)

> 來源：[ISTQB® Certified Tester Foundation Level Syllabus v4.0.1（官方 PDF）](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=24)，2024-09-15，pp. 24–31。© International Software Testing Qualifications Board (ISTQB®)。本文為非商業學習用英文原文摘錄，繁體中文為學習用譯文。

## Keywords／關鍵字

acceptance testing, black-box testing, component integration testing, component testing, confirmation testing, functional testing, integration testing, maintenance testing, non-functional testing, regression testing, shift left, system integration testing, system testing, test level, test object, test type, white-box testing

<details>
<summary>繁體中文對照</summary>

驗收測試（acceptance testing）、黑箱測試（black-box testing）、元件整合測試（component integration testing）、元件測試（component testing）、確認測試（confirmation testing）、功能測試（functional testing）、整合測試（integration testing）、維護測試（maintenance testing）、非功能測試（non-functional testing）、回歸測試（regression testing）、左移（shift left）、系統整合測試（system integration testing）、系統測試（system testing）、測試層級（test level）、測試對象（test object）、測試類型（test type）、白箱測試（white-box testing）。

</details>

## Learning Objectives for Chapter 2／第二章學習目標

**2.1 Testing in the Context of a Software Development Lifecycle／SDLC 脈絡下的測試**

- FL-2.1.1 (K2) Explain the impact of the chosen software development lifecycle on testing
- FL-2.1.2 (K1) Recall good testing practices that apply to all software development lifecycles
- FL-2.1.3 (K1) Recall the examples of test-first approaches to development
- FL-2.1.4 (K2) Summarize how DevOps might have an impact on testing
- FL-2.1.5 (K2) Explain shift left
- FL-2.1.6 (K2) Explain how retrospectives can be used as a mechanism for process improvement

<details>
<summary>繁體中文對照</summary>

- FL-2.1.1 (K2) 解釋所選的軟體開發生命週期如何影響測試。
- FL-2.1.2 (K1) 回憶適用於所有軟體開發生命週期的良好測試實務。
- FL-2.1.3 (K1) 回憶先寫測試再開發的方法與例子。
- FL-2.1.4 (K2) 摘述 DevOps 可能如何影響測試。
- FL-2.1.5 (K2) 解釋 Shift Left。
- FL-2.1.6 (K2) 解釋如何利用回顧會議（retrospectives）改善流程。

</details>

**2.2 Test Levels and Test Types／測試層級與測試類型**

- FL-2.2.1 (K2) Distinguish the different test levels
- FL-2.2.2 (K2) Distinguish the different test types
- FL-2.2.3 (K2) Distinguish confirmation testing from regression testing

<details>
<summary>繁體中文對照</summary>

- FL-2.2.1 (K2) 區分不同的測試層級。
- FL-2.2.2 (K2) 區分不同的測試類型。
- FL-2.2.3 (K2) 區分確認測試與回歸測試。

</details>

**2.3 Maintenance Testing／維護測試**

- FL-2.3.1 (K2) Summarize maintenance testing and its triggers

<details>
<summary>繁體中文對照</summary>

- FL-2.3.1 (K2) 摘述維護測試及其觸發因素。

</details>

## Quick Reference／考前速查

| 概念 | 判斷線索 |
| --- | --- |
| TDD / ATDD / BDD | 用測試案例引導寫程式／從 Acceptance Criteria 推出測試／用 Given–When–Then 等自然語言描述行為 |
| Shift Left | 提早審查、設計與執行可提早做的測試；後期測試仍然需要 |
| Component / Component Integration | 測單一元件／測同一系統內元件間的介面與互動 |
| System / System Integration | 測完整系統的行為／測系統與其他系統或外部服務的介面 |
| Acceptance | 驗證業務需求是否滿足、是否具備部署條件 |
| Functional / Non-functional | 做了什麼／做得如何 |
| Black-box / White-box | 依規格設計／依內部結構設計 |
| Confirmation / Regression | 原缺陷是否修好／變更是否造成副作用 |
| Maintenance triggers | 修改、營運環境升級或遷移、系統退役 |

## 2.1. Testing in the Context of a Software Development Lifecycle (SDLC)／SDLC 脈絡下的測試

**Key takeaway:** The lifecycle model determines how development and testing activities relate logically and over time.

An SDLC model is an abstract, high-level representation of the software development process. An SDLC model defines how different development phases and types of activities performed within this process relate to each other, both logically and chronologically. Examples of SDLC models include: sequential development models (e.g., waterfall model, V-model), iterative development models (e.g., spiral model, prototyping), and incremental development models (e.g., Unified Process).

Some activities within software development processes can also be described by more detailed software development methods and Agile practices. Examples include: acceptance test-driven development (ATDD), behavior-driven development (BDD), domain-driven design (DDD), extreme programming (XP), feature-driven development (FDD), Kanban, Lean IT, Scrum, and test-driven development (TDD).

<details>
<summary>繁體中文對照</summary>

SDLC 模型是軟體開發流程的高階抽象表示，定義各開發階段與活動類型之間的邏輯關係及時間順序。常見模型包括循序式（如 waterfall model、V-model）、反覆式（如 spiral model、prototyping）與增量式（如 Unified Process）。

開發流程中的部分活動也可用更細部的開發方法及 Agile 實務來描述，例如 ATDD、BDD、DDD、XP、FDD、Kanban、Lean IT、Scrum 與 TDD。

</details>

### 2.1.1. Impact of the Software Development Lifecycle on Testing／SDLC 對測試的影響

**Key takeaway:** Adapt the timing, scope, documentation, techniques, automation, and tester responsibilities to the chosen SDLC.

Testing must be adapted to the SDLC to succeed. The choice of the SDLC impacts on the:

- Scope and timing of test activities (e.g., test levels and test types)
- Level of detail of test documentation
- Choice of test techniques and test approach
- Extent of test automation
- Role and responsibilities of a tester

In sequential development models, in the initial phases testers typically participate in requirement reviews, test analysis, and test design. The executable code is usually created in the later phases, so typically dynamic testing cannot be performed early in the SDLC.

In some iterative development models and incremental development models, it is assumed that each iteration delivers a working prototype or product increment. This implies that in each iteration both static testing and dynamic testing may be performed at all test levels. Frequent delivery of increments requires fast feedback and extensive regression testing.

Agile software development assumes that change may occur throughout the project. Therefore, lightweight work product documentation and extensive test automation to make regression testing easier are favored in agile projects. Also, most of the manual testing tends to be done using experience-based test techniques (see Section 4.4) that do not require extensive prior test analysis and design.

<details>
<summary>繁體中文對照</summary>

測試必須配合 SDLC 才能有效進行。所選的 SDLC 會影響：

- 測試活動的範圍與時機（如測試層級與測試類型）
- 測試文件的詳細程度
- 測試技術與測試方法的選擇
- 測試自動化的程度
- 測試人員的角色與職責

在循序式模型中，測試人員通常在初期參與需求審查、測試分析與測試設計。可執行程式碼通常到後期才產生，因此早期通常無法做動態測試。

在某些反覆式與增量式模型中，每次迭代都會交付可運作的原型或產品增量，因此每次迭代可在各測試層級進行靜態與動態測試。頻繁交付增量需要快速回饋與廣泛的回歸測試。

Agile 開發預期專案全程都可能有變更，因此偏好輕量的工作產物文件及廣泛的測試自動化，以便執行回歸測試。多數人工測試則傾向採用不需事先大量分析與設計的經驗型測試技術（見 4.4）。

</details>

### 2.1.2. Software Development Lifecycle and Good Testing Practices／SDLC 與良好測試實務

**Key takeaway:** Pair development with testing, give each test level distinct objectives, and start analysis, design, and reviews early.

Good testing practices, independent of the chosen SDLC model, include the following:

- For every software development activity, there is a corresponding test activity, so that all development activities are subject to quality control
- Different test levels (see chapter 2.2.1) have specific and different test objectives, which allows for testing to be appropriately comprehensive while avoiding redundancy
- Test analysis and design for a given test level begins during the corresponding development phase of the SDLC, so that testing can adhere to the principle of early testing (see section 1.3)
- Testers are involved in reviewing work products as soon as drafts of these work products are available, so that this earlier testing and defect detection can support shift left (see section 2.1.5).

<details>
<summary>繁體中文對照</summary>

不論採用哪種 SDLC 模型，良好測試實務都包括：

- 每項開發活動都有相應的測試活動，讓所有開發活動都受到品質管控。
- 各測試層級（見 2.2.1）有各自的測試目標，以兼顧涵蓋範圍並避免重複。
- 各層級的測試分析與設計應在對應的開發階段開始，以遵循及早測試原則（見 1.3）。
- 工作產物一有草稿，就讓測試人員參與審查，藉提早測試與發現缺陷來支援 Shift Left（見 2.1.5）。

</details>

### 2.1.3. Testing as a Driver for Software Development／用測試引導開發

**Key takeaway:** TDD, ATDD, and BDD all define tests before code, but differ in how those tests guide development.

TDD, ATDD and BDD are similar development approaches, where tests are defined as a means of directing development. Each of these approaches implements the principle of early testing (see section 1.3) and follows shift left (see section 2.1.5), since the tests are defined before the code is written. They support an iterative development model. These approaches are characterized as follows:

Test-Driven Development (TDD):

- Directs the coding through test cases (instead of extensive software design) (Beck 2003)
- Tests are written first, then the code is written to satisfy the tests, and then the tests and code are refactored

Acceptance Test-Driven Development (ATDD) (see section 4.5.3):

- Derives tests from acceptance criteria as part of the system design process (Gärtner 2011)
- Tests are written before the part of the application is developed to satisfy the tests

Behavior-Driven Development (BDD):

- Expresses the desired behavior of an application with test cases written in a simple form of natural language, which is easy to understand by stakeholders – usually using the Given/When/Then format (Chelimsky 2010)
- Test cases should then automatically be translated into executable tests

For all the above approaches, tests may persist as automated tests to ensure the code quality in future adaptions / refactoring.

<details>
<summary>繁體中文對照</summary>

TDD、ATDD 與 BDD 都先定義測試來引導開發。因為測試早於程式碼定義，這些方法都實踐及早測試（見 1.3）與 Shift Left（見 2.1.5），並支援反覆式開發。特徵如下：

Test-Driven Development（TDD）：

- 透過測試案例引導寫程式，而非先做大量軟體設計（Beck 2003）。
- 先寫測試，再寫能通過測試的程式碼，接著重構測試與程式碼。

Acceptance Test-Driven Development（ATDD，見 4.5.3）：

- 在系統設計過程中，從 Acceptance Criteria 推導測試（Gärtner 2011）。
- 先寫測試，再開發符合測試的應用程式部分。

Behavior-Driven Development（BDD）：

- 以利害關係人易懂的簡單自然語言撰寫測試案例，表達預期行為，通常使用 Given/When/Then 格式（Chelimsky 2010）。
- 接著應自動將這些案例轉換成可執行的測試。

上述方法的測試都可以保留成自動化測試，以維護日後調整或重構時的程式碼品質。

</details>

### 2.1.4. DevOps and Testing／DevOps 與測試

**Key takeaway:** DevOps uses collaboration and automated pipelines to shorten feedback loops, while still requiring manual testing and ongoing maintenance.

DevOps is an organizational approach aiming to create synergy by getting development (including testing) and operations to work together to achieve a set of common goals. DevOps requires a cultural shift within an organization to bridge the gaps between development (including testing) and operations while treating their functions with equal value. DevOps promotes team autonomy, fast feedback, integrated toolchains, and technical practices like continuous integration (CI) and continuous delivery (CD). This enables the teams to build, test and release high-quality code faster through a DevOps delivery pipeline (Kim 2016).

From the testing perspective, some of the benefits of DevOps are as follows:

- Fast feedback on the code quality, and whether changes adversely affect existing code
- CI promotes shift left in testing (see section 2.1.5) by encouraging developers to submit high quality code accompanied by component tests and static analysis
- Automated processes are promoted like CI/CD that facilitates establishing stable test environments
- The visibility on non-functional quality characteristics increases (e.g., performance efficiency, reliability)
- Automation through a delivery pipeline reduces the need for repetitive manual testing
- The risk of regression is minimized due to the scale and range of automated regression tests

DevOps is not without its risks and challenges, which include:

- The DevOps delivery pipeline must be defined and established
- CI / CD tools must be introduced and maintained
- Test automation requires additional resources and may be difficult to establish and maintain

Although DevOps comes with a high level of automated testing, manual testing – especially from the user's perspective – will still be needed.

<details>
<summary>繁體中文對照</summary>

DevOps 是一種組織協作方式，讓開發（含測試）與營運合作達成共同目標。組織需要改變文化，縮小兩者的隔閡，並同等重視其職能。DevOps 提倡團隊自主、快速回饋、整合工具鏈及持續整合（CI）、持續交付（CD）等實務，讓團隊能透過交付管線更快建置、測試與發布高品質程式碼（Kim 2016）。

從測試角度看，DevOps 的效益包括：

- 快速得知程式碼品質，以及變更是否對既有程式碼造成不良影響。
- CI 鼓勵開發人員提交有元件測試及靜態分析支援的高品質程式碼，推動 Shift Left（見 2.1.5）。
- 推動 CI/CD 等自動化流程，有助於建立穩定的測試環境。
- 提高非功能品質特性（如效能效率、可靠性）的可見度。
- 透過交付管線自動化，減少重複的人工測試。
- 藉自動化回歸測試的規模與範圍，降低回歸風險。

DevOps 的風險與挑戰包括：

- 必須定義並建立交付管線。
- 必須導入並維護 CI/CD 工具。
- 自動化需要額外資源，建立及維護也可能不容易。

即使 DevOps 有高度自動化的測試，人工測試仍不可少，尤其是從使用者觀點出發的測試。

</details>

### 2.1.5. Shift Left／測試左移

**Key takeaway:** Start suitable testing activities earlier in the SDLC while retaining the testing needed later.

The principle of early testing (see section 1.3) is sometimes referred to as shift left because it is an approach where testing is performed earlier in the SDLC. Shift left basically suggests that testing should be done earlier (e.g., not waiting for code to be implemented or for components to be integrated), but it does not mean that testing later in the SDLC should be neglected.

There are some good practices that illustrate how to achieve a “shift left” in testing, which include:

- Reviewing the specification from the perspective of testers. These review activities on specifications often find potential defects, such as ambiguities, incompleteness, and inconsistencies
- Writing test cases before the code is written and have the code run in a test harness during code implementation
- Using CI and even better CD as it comes with fast feedback and automated component tests to accompany source code when it is submitted to the code repository
- Completing static analysis of source code prior to dynamic testing, or as part of an automated process
- Performing non-functional testing starting at the component test level, where possible. This is a form of shift left as these non-functional test types tend to be performed later in the SDLC when a complete system and a representative test environment are available

Shift left might result in extra training, effort and/or costs earlier in the process but is expected to save efforts and/or costs later in the process.

For shift left it is important that stakeholders are convinced and bought into this concept.

<details>
<summary>繁體中文對照</summary>

及早測試原則（見 1.3）有時稱為 Shift Left，因為這種做法將測試提前到 SDLC 的較早階段，例如不必等到程式碼實作或元件整合完成，但仍不可忽略後期測試。

實踐 Shift Left 的良好做法包括：

- 以測試人員的觀點審查規格，常可發現歧義、不完整或不一致等潛在缺陷。
- 在寫程式碼以前先寫測試案例，並在實作期間透過 test harness 執行程式碼。
- 使用 CI，若能使用 CD 更好，讓原始碼提交時有快速回饋及自動化元件測試。
- 在動態測試前完成原始碼靜態分析，或把它納入自動化流程。
- 可行時從元件測試層級開始做非功能測試。這些測試通常會等到後期有完整系統與具代表性的測試環境才做，因此提前做也是 Shift Left。

Shift Left 可能增加前期的訓練、投入或成本，但預期可節省後期的投入或成本。

利害關係人認同並支持這個概念，是推動 Shift Left 的重要條件。

</details>

### 2.1.6. Retrospectives and Process Improvement／回顧會議與流程改善

**Key takeaway:** Retrospectives turn team observations into recorded improvements that should be followed up.

Retrospectives are often held at the end of a project or an iteration, at a release milestone, or can be held when needed. The timing and organization of the retrospectives depend on the particular SDLC model being followed. In these meetings the participants (not only testers, but also e.g., developers, architects, product owner, business analysts) discuss:

- What was successful, and should be retained?
- What was not successful and could be improved?
- How to incorporate the improvements and retain the successes in the future?

The results should be recorded and are normally part of the test completion report (see section 5.3.2). Retrospectives are critical for the successful implementation of continuous improvement, and it is important that any recommended improvements are followed up.

Typical benefits for testing include:

- Increased test effectiveness / efficiency (e.g., by implementing suggestions for process improvement)
- Increased quality of testware (e.g., by jointly reviewing the test processes)
- Team bonding and learning (e.g., as a result of the opportunity to raise issues and propose improvement points)
- Improved quality of the test basis (e.g., as deficiencies in the extent and quality of the requirements could be addressed and solved)
- Better cooperation between development and testing (e.g., as collaboration is reviewed and optimized regularly)

<details>
<summary>繁體中文對照</summary>

回顧會議常在專案或迭代結束時、發布里程碑或有需要時舉行。時機與安排取決於所採用的 SDLC。參與者包括測試人員，也可能有開發人員、架構師、Product Owner 與商業分析師，共同討論：

- 哪些做法有效，應該保留？
- 哪些做法成效不佳，還能改善？
- 未來如何落實改善並延續有效做法？

應記錄結果，通常納入測試結案報告（見 5.3.2）。回顧會議是實現持續改善的關鍵，也應追蹤所提出的改善建議。

對測試常見的效益包括：

- 提高測試成效與效率（如實施流程改善建議）。
- 提高 Testware 的品質（如共同審查測試流程）。
- 促進團隊凝聚與學習（如有機會提出問題與改善建議）。
- 提高 Test Basis 的品質（如解決需求範圍或品質上的不足）。
- 改善開發與測試的合作（如定期檢視並改善合作方式）。

</details>

## 2.2. Test Levels and Test Types／測試層級與測試類型

**Key takeaway:** Test levels organize testing by scope and context, while test types can be applied across levels.

Test levels are groups of test activities that are organized and managed together. Each test level is an instance of the test process, performed in relation to software at a given phase of development, from individual components to complete systems or, where applicable, systems of systems.

Test levels are related to other activities within the SDLC. In sequential SDLC models, the test levels are often defined such that the exit criteria of one level are part of the entry criteria for the next level. In some iterative models, this may not apply. Development activities may span through multiple test levels. Test levels may overlap in time.

Test types are groups of test activities related to specific quality characteristics and most of those test activities can be performed at every test level.

<details>
<summary>繁體中文對照</summary>

測試層級是一起組織及管理的一組測試活動。每個層級都是測試流程的一次實例，對應某個開發階段的軟體，範圍從個別元件到完整系統，必要時也包括由多個系統組成的系統。

測試層級與 SDLC 中其他活動相關。循序式模型通常將某層級的結束準則列入下一層級的進入準則；某些反覆式模型則不一定如此。開發活動可能跨越多個測試層級，各層級也可能在時間上重疊。

測試類型是一組與特定品質特性有關的測試活動，其中大部分可在各測試層級進行。

</details>

### 2.2.1. Test Levels／測試層級

**Key takeaway:** Identify the five test levels by their test object and objective, from an isolated component to readiness for deployment.

In this syllabus, the following five test levels are described:

- Component testing (also known as unit testing) focuses on testing components in isolation. It often requires specific support, such as test harnesses or unit test frameworks. Component testing is normally performed by developers in their development environments.
- Component integration testing (also known as unit integration testing) focuses on testing the interfaces and interactions between components. Component integration testing is heavily dependent on the integration strategy like bottom-up, top-down or big-bang.
- System testing focuses on the overall behavior and capabilities of an entire system or product, often including functional testing of end-to-end tasks and the non-functional testing of quality characteristics. For some non-functional quality characteristics, it is preferable to test them on a complete system in a representative test environment (e.g., usability). Using simulations of subsystems is also possible. System testing may be performed by an independent test team, and is related to specifications for the system.
- System integration testing focuses on testing the interfaces of the system under test and other systems and external services. System integration testing requires suitable test environments preferably similar to the operational environment.
- Acceptance testing focuses on validation and on demonstrating readiness for deployment, which means that the system fulfills the user’s business needs. Ideally, acceptance testing should be performed by the intended users. The main forms of acceptance testing are: user acceptance testing (UAT), operational acceptance testing, contractual acceptance testing and regulatory acceptance testing, alpha testing and beta testing.

Test levels are distinguished by the following non-exhaustive list of attributes, to avoid overlapping of test activities:

- Test object
- Test objectives
- Test basis
- Defects and failures
- Approach and responsibilities

<details>
<summary>繁體中文對照</summary>

本課綱說明以下五個測試層級：

- 元件測試（Component Testing，又稱 Unit Testing）著重於隔離測試個別元件，常需要 test harness 或單元測試框架。通常由開發人員在開發環境執行。
- 元件整合測試（Component Integration Testing，又稱 Unit Integration Testing）著重於元件間的介面及互動，並高度取決於整合策略，如由下而上、由上而下或一次整合（big-bang）。
- 系統測試（System Testing）著重於完整系統或產品的整體行為與能力，常包括端到端任務的功能測試及品質特性的非功能測試。部分非功能特性（如易用性）適合在具代表性的環境以完整系統測試；也可以模擬子系統。系統測試可由獨立團隊執行，並與系統規格相關。
- 系統整合測試（System Integration Testing）著重於受測系統和其他系統、外部服務之間的介面。它需要合適的測試環境，最好與實際營運環境相近。
- 驗收測試（Acceptance Testing）著重於 Validation 及證明系統已準備好部署，也就是滿足使用者的業務需求。理想上應由預定使用者執行。主要形式有使用者驗收（UAT）、營運驗收、契約驗收、法規驗收、Alpha Testing 與 Beta Testing。

為避免測試活動重複，可用以下屬性區分測試層級，這份清單並不完整：

- 測試對象
- 測試目標
- 測試依據
- 缺陷與失效
- 方法與職責

</details>

### 2.2.2. Test Types／測試類型

**Key takeaway:** Functional and non-functional testing differ in what they evaluate, while black-box and white-box testing differ in how tests are derived.

A lot of test types exist and can be applied in projects. In this syllabus, the following four test types are addressed:

Functional testing evaluates the functions that a component or system should perform. The functions are “what” the test object should do. The main objective of functional testing is checking the functional completeness, functional correctness and functional appropriateness.

Non-functional testing evaluates attributes other than functional characteristics of a component or system. Non-functional testing is the testing of “how well the system behaves”. The main objective of non-functional testing is checking the non-functional quality characteristics. The ISO/IEC 25010 standard provides the following classification of the non-functional quality characteristics:

- Performance efficiency
- Compatibility
- Usability (also known as interaction capability)
- Reliability
- Security
- Maintainability
- Portability (also known as flexibility)
- Safety

It is sometimes appropriate for non-functional testing to start early in the SDLC (e.g., as part of reviews or component testing). Many non-functional tests are derived from functional tests as they use the same functional tests, but check that while performing the function, a non-functional constraint is satisfied (e.g., checking that a function performs within a specified time, or a function can be ported to a new platform).

The late discovery of non-functional defects can pose a serious threat to the success of a project. Non-functional testing sometimes needs a very specific test environment, such as a usability lab for usability testing.

Black-box testing (see section 4.2) is specification-based and derives tests from documentation not related to the internal structure of the test object. The main objective of black-box testing is checking the system's behavior against its specifications.

White-box testing (see section 4.3) is structure-based and derives tests from the system's implementation or internal structure (e.g., code, architecture, work flows, and data flows). The main objective of white-box testing is to cover the underlying structure by the tests to an acceptable level.

All the four above mentioned test types can be applied to all test levels, although the focus will be different at each level. Different test techniques can be used to derive test conditions and test cases for all the mentioned test types.

<details>
<summary>繁體中文對照</summary>

專案可以使用許多測試類型，本課綱涵蓋以下四種：

功能測試（Functional Testing）評估元件或系統應執行的功能，也就是測試對象「應做什麼」。主要目標是檢查功能的完整性、正確性與適切性。

非功能測試（Non-functional Testing）評估元件或系統在功能之外的屬性，也就是「做得如何」。主要目標是檢查非功能品質特性；ISO/IEC 25010 將這些特性分類如下：

- 效能效率（Performance efficiency）
- 相容性（Compatibility）
- 易用性（Usability，又稱 Interaction capability）
- 可靠性（Reliability）
- 資訊安全性（Security）
- 可維護性（Maintainability）
- 可移植性（Portability，又稱 Flexibility）
- 安全性（Safety）

有時適合在 SDLC 早期就進行非功能測試，例如納入審查或元件測試。許多非功能測試沿用功能測試，但在操作功能時檢查是否滿足非功能限制，例如是否能在指定時間內完成，或是否可移植到新平台。

太晚發現非功能缺陷可能嚴重影響專案成敗。非功能測試有時需要特定環境，例如易用性測試實驗室。

黑箱測試（Black-box Testing，見 4.2）以規格為基礎，從不涉及測試對象內部結構的文件推導測試。主要目標是檢查系統行為是否符合規格。

白箱測試（White-box Testing，見 4.3）以結構為基礎，從系統實作或內部結構（如程式碼、架構、工作流程及資料流）推導測試。主要目標是讓測試對底層結構的覆蓋達到可接受的程度。

以上四種測試類型都可用於各個測試層級，但各層級的重點不同。這些類型都可以用不同的技術推導測試條件與測試案例。

</details>

### 2.2.3. Confirmation Testing and Regression Testing／確認測試與回歸測試

**Key takeaway:** Confirmation testing checks whether a specific defect was fixed; regression testing checks whether a change caused adverse effects.

Changes are typically made to a component or system to either enhance it by adding a new feature or to fix it by removing a defect. Testing should then also include confirmation testing and regression testing.

Confirmation testing confirms that an original defect has been successfully fixed. Depending on the risk, one can test the fixed version of the software in several ways, including:

- executing all tests that previously have failed due to the defect, or, also by
- adding new tests to cover any changes that were needed to fix the defect

However, when time or money is short when fixing defects, confirmation testing might be restricted to simply exercising the test steps that should reproduce the failure caused by the defect and checking that the failure does not occur.

Regression testing confirms that no adverse consequences have been caused by a change, including a fix that has already been confirmation tested. These adverse consequences could affect the same component where the change was made, other components in the same system, or even other connected systems. Regression testing may not be restricted to the test object itself but can also be related to the environment. It is advisable first to perform an impact analysis to recognize the extent of the regression testing. Impact analysis shows which parts of the software could be affected.

Regression test suites are run many times and generally the number of regression test cases will increase with each iteration or release, so regression testing is a strong candidate for automation. Test automation should start early in the project. Where CI is used, such as in DevOps (see section 2.1.4), it is good practice to also include automated regression tests. Depending on the situation, this may include regression tests on different test levels.

Confirmation testing and/or regression testing for the test object are needed on all test levels if defects are fixed and/or changes are made on these test levels.

<details>
<summary>繁體中文對照</summary>

元件或系統的變更通常是為了增加功能，或移除缺陷以完成修正。此時測試也應包含確認測試與回歸測試。

確認測試用來確認原缺陷已成功修復。依風險而定，可用下列方式測試修正後的版本：

- 執行所有先前因該缺陷而失敗的測試，或
- 新增測試以涵蓋修正該缺陷所需的變更。

修正缺陷時若時間或預算不足，確認測試可以只執行原本應能重現失效的步驟，檢查該失效是否已不再出現。

回歸測試檢查變更是否造成不良後果，即使該變更是已經過確認測試的修正也一樣。不良後果可能影響修改的元件、同系統的其他元件，甚至相連的其他系統。回歸測試也可能涉及環境，而不限於測試對象本身。建議先做影響分析（Impact Analysis），找出可能受影響的部分並界定回歸測試範圍。

回歸測試套件會反覆執行，案例數也通常隨迭代或發布增加，因此很適合自動化。自動化應在專案早期開始。採用 CI 時（如 DevOps，見 2.1.4），納入自動化回歸測試是良好實務；視情況可涵蓋不同測試層級。

在任何層級修正缺陷或進行變更，都應在涉及的層級對測試對象執行確認測試、回歸測試或兩者。

</details>

## 2.3. Maintenance Testing／維護測試

**Key takeaway:** Maintenance testing checks changes to operational systems and possible regressions, with scope guided by risk and size.

There are different categories of maintenance, it can be corrective, adaptive to changes in the environment or improve performance or maintainability (see ISO/IEC 14764 for details), so maintenance can involve planned releases/deployments and unplanned releases/deployments (hot fixes). Impact analysis may be done before a change is made, to help decide if the change should be made, based on the potential consequences in other areas of the system. Testing the changes to an operational system includes both evaluating the success of the implementation of the change and the checking for possible regressions in parts of the system that remain unchanged (which is usually most of the system).

The scope of maintenance testing typically depends on:

- The degree of risk of the change
- The size of the existing system
- The size of the change

The triggers for maintenance and maintenance testing can be classified as follows:

- Modifications, such as planned enhancements (i.e., release-based), corrective changes or hot fixes.
- Upgrades or migrations of the operational environment, such as from one platform to another, which can require tests associated with the new environment as well as of the changed software, or tests of data conversion when data from another application is migrated into the system being maintained.
- Retirement, such as when an application reaches the end of its life. When a system is retired, this can require testing of data archiving if long data retention periods are required. Testing of restore and retrieval procedures after archiving may also be needed in the event that certain data is required during the archiving period.

<details>
<summary>繁體中文對照</summary>

維護有不同類別，可以是修正缺陷、因應環境變化，或改善效能及可維護性（細節見 ISO/IEC 14764）。因此，維護可能涉及計畫內或計畫外的發布與部署（如 Hot Fix）。變更前可以先做影響分析，依據對系統其他區域的潛在後果來決定是否應變更。測試營運中的系統變更時，既要評估變更是否成功，也要檢查未變更的部分是否發生回歸；這些部分通常占系統的大多數。

維護測試的範圍通常取決於：

- 變更的風險程度
- 既有系統的規模
- 變更的規模

維護及維護測試的觸發因素可分為：

- 修改，如納入發布計畫的增強、修正性變更或 Hot Fix。
- 營運環境升級或遷移，例如移轉到另一平台。這可能需要測試新環境及變更後的軟體；若從其他應用遷入資料，也可能需要測試資料轉換。
- 系統退役，如應用程式到達生命週期終點。若需要長期保留資料，可能需測試封存；若封存期間仍可能需要某些資料，也可能須測試封存後的還原與擷取程序。

</details>
