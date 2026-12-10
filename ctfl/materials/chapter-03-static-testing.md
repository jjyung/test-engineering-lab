# 3. Static Testing – 80 minutes／靜態測試（80 分鐘）

[章節索引](index.md)

> 來源：[ISTQB® Certified Tester Foundation Level Syllabus v4.0.1（官方 PDF）](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=32)，2024-09-15，pp. 32–37。© International Software Testing Qualifications Board (ISTQB®)。本文為非商業學習用英文原文摘錄，繁體中文為學習用譯文。

## Keywords／關鍵字

anomaly, dynamic testing, formal review, informal review, inspection, review, static analysis, static testing, technical review, walkthrough

<details>
<summary>繁體中文對照</summary>

異常（anomaly）、動態測試（dynamic testing）、正式審查（formal review）、非正式審查（informal review）、檢查（inspection）、審查（review）、靜態分析（static analysis）、靜態測試（static testing）、技術審查（technical review）、走查（walkthrough）。

</details>

## Learning Objectives for Chapter 3／第三章學習目標

**3.1 Static Testing Basics／靜態測試基礎**

- FL-3.1.1 (K1) Recognize types of work products that can be examined by static testing
- FL-3.1.2 (K2) Explain the value of static testing
- FL-3.1.3 (K2) Compare and contrast static testing and dynamic testing

<details>
<summary>繁體中文對照</summary>

- FL-3.1.1 (K1) 辨識可透過靜態測試檢查的工作產物類型。
- FL-3.1.2 (K2) 解釋靜態測試的價值。
- FL-3.1.3 (K2) 比較靜態測試與動態測試的異同。

</details>

**3.2 Feedback and Review Process／回饋與審查流程**

- FL-3.2.1 (K1) Identify the benefits of early and frequent stakeholder feedback
- FL-3.2.2 (K2) Summarize the activities of the review process
- FL-3.2.3 (K1) Recall which responsibilities are assigned to the principal roles when performing reviews
- FL-3.2.4 (K2) Compare and contrast the different review types
- FL-3.2.5 (K1) Recall the factors that contribute to a successful review

<details>
<summary>繁體中文對照</summary>

- FL-3.2.1 (K1) 辨識利害關係人及早且頻繁提供回饋的好處。
- FL-3.2.2 (K2) 摘述審查流程中的活動。
- FL-3.2.3 (K1) 回憶審查主要角色各自的職責。
- FL-3.2.4 (K2) 比較不同審查類型的異同。
- FL-3.2.5 (K1) 回憶促成審查成功的因素。

</details>

## Quick Reference／考前速查

| 概念 | 判斷線索 |
| --- | --- |
| Static Testing / Dynamic Testing | 不必執行軟體，可直接發現缺陷／執行軟體，觀察失效後再分析缺陷 |
| Review / Static Analysis | 人能閱讀理解的產物可審查／工具分析需有可檢查的結構 |
| Anomaly / Defect | 審查發現的異常須先分析，再判定是否為缺陷 |
| Early and Frequent Feedback | 及早釐清需求、減少重工，優先處理高價值功能與風險 |

| Review process | 記憶線索 |
| --- | --- |
| Planning | 定目的、範圍與結束準則 |
| Review initiation | 確認人員、角色與資料都已就緒 |
| Individual review | 各自檢查並記錄異常、建議與問題 |
| Communication and analysis | 討論異常，決定狀態、負責人與後續行動 |
| Fixing and reporting | 記錄缺陷、追蹤修正、報告結果 |

| Review role | 職責線索 |
| --- | --- |
| Manager | 決定審查對象並提供資源 |
| Author | 建立與修正工作產物 |
| Moderator | 主持會議、協調討論、掌握時間 |
| Scribe | 彙整異常並記錄會議資訊 |
| Reviewer | 執行審查 |
| Review leader | 對審查負總責，安排人、時、地 |

| Review type | 題目常見線索 |
| --- | --- |
| Informal review | 無規定流程，不要求正式書面輸出 |
| Walkthrough | 由作者帶領，事前個別審查可做可不做 |
| Technical review | 具技術資格者審查，Moderator 帶領，取得共識並做技術決策 |
| Inspection | 最正式，走完整流程並收集指標；作者不可兼任 Review Leader 或 Scribe |

## 3.1. Static Testing Basics／靜態測試基礎

**Key takeaway:** Static testing evaluates work products without executing the software, through reviews or tool-assisted static analysis.

In contrast to dynamic testing, in static testing the software under test does not need to be executed. Code, process specification, system architecture specification or other work products are evaluated through manual examination (e.g., reviews) or with the help of a tool (e.g., static analysis). Test objectives include improving quality, detecting defects and assessing characteristics like readability, completeness, correctness, testability and consistency. Static testing can be applied for both verification and validation.

Testers, business representatives (Product Owner, business analyst etc.) and developers work together during example mappings, collaborative user story writing and backlog refinement sessions to ensure that user stories and related work products meet defined criteria, e.g., the Definition of Ready (see section 5.1.3). Review techniques can be applied to ensure user stories are complete and understandable and include testable acceptance criteria. By asking the right questions, testers explore, challenge and help improve the proposed user stories.

Static analysis can identify problems prior to dynamic testing while often requiring less effort, since no test cases are required, and tools (see chapter 6) are typically used. Static analysis is often incorporated into CI frameworks (see section 2.1.4). While largely used to detect specific code defects, static analysis is also used to evaluate maintainability and security. Spelling checkers and readability tools are other examples of static analysis tools.

<details>
<summary>繁體中文對照</summary>

與動態測試不同，靜態測試不必執行受測軟體。程式碼、流程規格、系統架構規格或其他工作產物，可透過人工檢查（如審查）或藉助工具（如靜態分析）評估。測試目標包括改善品質、找出缺陷，以及評估可讀性、完整性、正確性、可測試性與一致性等特性。靜態測試可用於 Verification 與 Validation。

測試人員、業務代表（如 Product Owner、商業分析師）與開發人員透過 Example Mapping、共同撰寫 User Story 及 Backlog Refinement，確保 User Story 與相關工作產物達到既定準則，例如 Definition of Ready（見 5.1.3）。可運用審查技術確認 User Story 完整、易懂，且包含可測試的 Acceptance Criteria。測試人員透過適切的提問探究、挑戰並協助改善所提出的 User Story。

靜態分析能在動態測試前找出問題，而且通常較省力，因為不需要測試案例，並且通常有工具輔助（見第六章）。靜態分析也經常納入 CI 流程（見 2.1.4）。除了常用來偵測特定程式碼缺陷，也可用來評估可維護性與資訊安全性。拼字檢查及可讀性工具也是靜態分析工具的例子。

</details>

### 3.1.1. Work Products Examinable by Static Testing／可用靜態測試檢查的工作產物

**Key takeaway:** Reviews require readable work products, while static analysis requires a structure that tools can check.

Almost any work product can be examined using static testing. Examples include requirement specification documents, source code, test plans, test cases, product backlog items, test charters, project documentation, contracts and models.

Any work product that can be read and understood can be the subject of a review. However, for static analysis, work products need a structure against which they can be checked (e.g., models, code or text with a formal syntax).

Work products that are not appropriate for static testing include those that are difficult to interpret by human beings and that should not be analyzed by tools (e.g., 3rd party executable code due to legal reasons).

<details>
<summary>繁體中文對照</summary>

幾乎所有工作產物都可用靜態測試檢查，例如需求規格文件、原始碼、測試計畫、測試案例、Product Backlog 項目、Test Charter、專案文件、契約與模型。

人能閱讀並理解的工作產物，都可以成為審查對象。不過，靜態分析需要工作產物具有可依據檢查的結構，例如模型、程式碼或具正式語法的文字。

不適合靜態測試的工作產物包括人不容易解讀，且不應使用工具分析的產物，例如因法律因素而不應分析的第三方可執行程式碼。

</details>

### 3.1.2. Value of Static Testing／靜態測試的價值

**Key takeaway:** Finding defects early can lower rework costs while reviews build shared understanding and confidence.

Static testing can detect defects in the earliest phases of the SDLC, fulfilling the principle of early testing (see section 1.3). It can also identify defects which cannot be detected by dynamic testing (e.g., unreachable code, design patterns not implemented as desired, defects in non-executable work products).

Static testing provides the ability to evaluate the quality of, and to build confidence in work products. By verifying the documented requirements, the stakeholders can also make sure that these requirements describe their actual needs. Since static testing can be performed early in the SDLC, a shared understanding can be created among the involved stakeholders. Communication will also be improved between the involved stakeholders. For this reason, it is recommended to involve a wide variety of stakeholders in static testing.

Even though reviews can be costly to implement, the overall project costs are usually much lower than when no reviews are performed because less time and effort needs to be spent on fixing defects later in the project.

Certain code defects can be detected using static analysis more efficiently than in dynamic testing, usually resulting in both fewer code defects and a lower overall development effort.

<details>
<summary>繁體中文對照</summary>

靜態測試可在 SDLC 最早期找出缺陷，實踐及早測試原則（見 1.3）。也能發現動態測試無法偵測的缺陷，例如無法到達的程式碼、未按預期實作的設計模式，以及不可執行工作產物中的缺陷。

靜態測試可用於評估工作產物品質，並建立對產物的信心。藉由核對已記錄的需求，利害關係人也能確認文件是否反映實際需要。由於可以在 SDLC 早期進行，參與者能及早建立共同理解並改善溝通，因此建議讓不同類型的利害關係人參與。

審查本身可能成本不低，但因為日後修正缺陷所需的時間與投入較少，整體專案成本通常比沒有審查低得多。

某些程式碼缺陷用靜態分析比用動態測試更容易有效發現，通常可減少程式碼缺陷及整體開發投入。

</details>

### 3.1.3. Differences between Static Testing and Dynamic Testing／靜態與動態測試的差異

**Key takeaway:** Static testing can identify defects directly, while dynamic testing reveals failures by execution and requires analysis to locate their causes.

Static testing and dynamic testing practices complement each other. They have similar objectives, such as supporting the detection of defects in work products (see section 1.1.1), but there are also some differences, such as:

- Static testing and dynamic testing (with analysis of failures) can both lead to the detection of defects, however there are some defect types that can only be found by either static or dynamic testing.
- Static testing finds defects directly, while dynamic testing causes failures from which the associated defects are determined through subsequent analysis
- Static testing may more easily detect defects that lay on paths through the code that are rarely executed or hard to reach using dynamic testing
- Static testing can be applied to non-executable work products, while dynamic testing can only be applied to executable work products
- Static testing can be used to measure quality characteristics that are not dependent on executing code (e.g., maintainability), while dynamic testing can be used to measure quality characteristics that are dependent on executing code (e.g., performance efficiency)

Typical defects that are easier and/or cheaper to find through static testing include:

- Defects in requirements (e.g., inconsistencies, ambiguities, contradictions, omissions, inaccuracies, duplications)
- Design defects (e.g., inefficient database structures, poor modularization)
- Certain types of coding defects (e.g., variables with undefined values, undeclared variables, unreachable or duplicated code, excessive code complexity)
- Deviations from standards (e.g., lack of adherence to naming conventions in coding standards)
- Incorrect interface specifications (e.g., mismatched number, type or order of parameters)
- Specific types of security vulnerabilities (e.g., buffer overflows)
- Gaps or inaccuracies in test basis coverage (e.g., missing tests for an acceptance criterion)

<details>
<summary>繁體中文對照</summary>

靜態測試與動態測試彼此互補。兩者有類似目標，例如協助發現工作產物中的缺陷（見 1.1.1），也有以下差異：

- 靜態測試和動態測試（配合失效分析）都有助於找出缺陷，但有些缺陷類型只能透過其中一種測試發現。
- 靜態測試直接找出缺陷；動態測試則透過執行使失效出現，再經後續分析找出相關缺陷。
- 對於很少執行或動態測試難以到達的程式路徑，靜態測試可能更容易發現其中的缺陷。
- 靜態測試可用於不可執行的工作產物；動態測試只能用於可執行的產物。
- 靜態測試可衡量不依賴程式執行的品質特性（如可維護性）；動態測試可衡量依賴執行的特性（如效能效率）。

用靜態測試比較容易或以較低成本發現的典型缺陷包括：

- 需求缺陷，如不一致、歧義、矛盾、遺漏、不正確或重複。
- 設計缺陷，如效率不佳的資料庫結構或不良的模組化。
- 特定程式碼缺陷，如變數值未定義、變數未宣告、不可到達或重複的程式碼，以及過高的程式碼複雜度。
- 偏離標準，如不遵循程式碼標準中的命名慣例。
- 不正確的介面規格，如參數數量、型別或順序不符。
- 特定類型的資安漏洞，如 Buffer Overflow。
- 測試依據的覆蓋有缺漏或不精確，如某項 Acceptance Criterion 缺少對應測試。

</details>

## 3.2. Feedback and Review Process／回饋與審查流程

**Key takeaway:** Early stakeholder feedback and a review process suited to the work product help teams detect and address quality problems.

### 3.2.1. Benefits of Early and Frequent Stakeholder Feedback／及早且頻繁取得利害關係人回饋的好處

**Key takeaway:** Frequent feedback exposes misunderstandings early and lets teams focus on stakeholder value and identified risks.

Early and frequent feedback allows for the early communication of potential quality problems. If there is little stakeholder involvement during the SDLC, the product being developed might not meet the stakeholder’s original or current vision. A failure to deliver what the stakeholder wants can result in costly rework, missed deadlines, blame games, and might even lead to complete project failure.

Frequent stakeholder feedback throughout the SDLC can prevent misunderstandings about requirements and ensure that changes to requirements are understood and implemented earlier. This helps the development team to improve their understanding of what they are building. It allows them to focus on those features that deliver the most value to the stakeholders and that have the most positive impact on identified risks.

<details>
<summary>繁體中文對照</summary>

及早且頻繁的回饋能讓團隊及早溝通潛在品質問題。如果利害關係人在 SDLC 中參與不多，開發中的產品可能不符合其原先或目前的構想。未交付他們想要的產品，可能導致高成本的重工、延期、互相究責，甚至整個專案失敗。

在整個 SDLC 持續取得利害關係人回饋，可避免誤解需求，並讓需求變更更早被理解與實作。這能幫助開發團隊理解自己在打造什麼，並專注於最能為利害關係人帶來價值、也最有助於處理已識別風險的功能。

</details>

### 3.2.2. Review Process Activities／審查流程活動

**Key takeaway:** A review moves from planning and preparation through individual examination, anomaly analysis, and fixing and reporting.

The ISO/IEC 20246 standard defines a generic review process that provides a structured but flexible framework from which a specific review process may be tailored to a particular situation. If the required review is more formal, then more of the tasks described for the different activities will be needed.

The size of many work products makes them too large to be covered by a single review. The review process may be invoked multiple times to complete the review for the entire work product.

The activities in the review process are:

- Planning. During the planning phase, the scope of the review, which comprises the purpose, the work product to be reviewed, quality characteristics to be evaluated, areas to focus on, exit criteria, supporting information such as standards, effort and the timeframes for the review, shall be defined.
- Review initiation. During review initiation, the goal is to make sure that everyone and everything involved is prepared to start the review. This includes making sure that every participant has access to the work product under review, understands their role and responsibilities and receives everything needed to perform the review.
- Individual review. Every reviewer performs an individual review to assess the quality of the work product under review, and to identify anomalies, recommendations, and questions by applying one or more review techniques (e.g., checklist-based reviewing, scenario-based reviewing). The ISO/IEC 20246 standard provides more depth on different review techniques. The reviewers log all their identified anomalies, recommendations, and questions.
- Communication and analysis. Since the anomalies identified during a review are not necessarily defects, all these anomalies need to be analyzed and discussed. For every anomaly, the decision should be made on its status, ownership and required actions. This is typically done in a review meeting, during which the participants also decide what the quality level of reviewed work product is and what follow-up actions are required. A follow-up review may be required to complete actions.
- Fixing and reporting. For every defect, a defect report should be created so that corrective actions can be followed up. Once the exit criteria are reached, the work product can be accepted. The review results are reported.

<details>
<summary>繁體中文對照</summary>

ISO/IEC 20246 定義了通用的審查流程，提供具結構且有彈性的框架，可依情境調整成具體流程。審查越正式，就越需要執行各活動中描述的更多任務。

許多工作產物規模太大，無法在一次審查中涵蓋，因此可以多次執行審查流程來完成整份工作產物的審查。

審查流程的活動如下：

- 規劃（Planning）：定義審查範圍，包括目的、待審的工作產物、要評估的品質特性、重點區域、結束準則、標準等輔助資料、投入工時與時間安排。
- 啟動審查（Review Initiation）：確保相關人員與資料都準備就緒。每位參與者都要能取得待審工作產物、了解自己的角色與職責，並收到執行審查所需的資料。
- 個別審查（Individual Review）：每位審查者各自評估工作產物品質，運用一種或多種技術（如檢查表式或情境式審查）找出異常、提出建議與問題。ISO/IEC 20246 對各種審查技術有更深入的說明。審查者須記錄所有發現的異常、建議與問題。
- 溝通與分析（Communication and Analysis）：審查發現的異常不一定是缺陷，因此都需經過分析及討論。每項異常應決定狀態、負責人與必要行動。這通常在審查會議中完成，參與者也會判定工作產物的品質水準及後續行動。可能還需後續審查以完成這些行動。
- 修正與報告（Fixing and Reporting）：每項缺陷都應建立缺陷報告，以追蹤修正行動。達到結束準則後即可接受工作產物，並報告審查結果。

</details>

### 3.2.3. Roles and Responsibilities in Reviews／審查角色與職責

**Key takeaway:** The review leader owns the overall review, while the moderator keeps meetings effective and the other roles supply resources, review, fix, or record.

Reviews involve various stakeholders, who may take on several roles. The principal roles and their responsibilities are:

- Manager – decides what is to be reviewed and provides resources, such as staff and time for the review
- Author – creates and fixes the work product under review
- Moderator (also known as the facilitator) – ensures the effective running of review meetings, including mediation, time management, and a safe review environment in which everyone can speak freely
- Scribe (also known as recorder) – collates anomalies from reviewers and records review information, such as decisions and new anomalies found during the review meeting
- Reviewer – performs reviews. A reviewer may be someone working on the project, a subject matter expert, or any other stakeholder
- Review leader – takes overall responsibility for the review such as deciding who will be involved, and organizing when and where the review will take place

Other, more detailed roles are possible, as described in the ISO/IEC 20246 standard.

<details>
<summary>繁體中文對照</summary>

審查涉及各種利害關係人，同一人可能擔任多個角色。主要角色及其職責如下：

- 管理者（Manager）：決定要審查什麼，提供人力與時間等資源。
- 作者（Author）：建立並修正待審工作產物。
- 主持人（Moderator，又稱 Facilitator）：確保審查會議有效進行，包括協調、管理時間，以及營造讓所有人能自在發言的安全環境。
- 記錄者（Scribe，又稱 Recorder）：彙整審查者提出的異常，記錄審查資訊，如會議決策及新發現的異常。
- 審查者（Reviewer）：執行審查，可以是專案成員、領域專家或其他利害關係人。
- 審查負責人（Review Leader）：為整體審查負責，例如決定參與人員、安排審查的時間與地點。

也可設置其他更細分的角色，如 ISO/IEC 20246 所述。

</details>

### 3.2.4. Review Types／審查類型

**Key takeaway:** Distinguish the review types by their formality, leadership, and objectives.

There exist many review types ranging from informal reviews to formal reviews. The required level of formality depends on factors such as the SDLC being followed, the maturity of the development process, the criticality and complexity of the work product being reviewed, legal or regulatory requirements, and the need for an audit trail. The same work product can be reviewed with different review types, e.g., first an informal one and later a more formal one.

Selecting the right review type is key to achieving the required review objectives (see section 3.2.5). The selection is not only based on the objectives, but also on factors such as the project needs, available resources, work product type and risks, business domain, and company culture.

Some commonly used review types are:

- Informal review. Informal reviews do not follow a defined process and do not require a formal documented output. The main objective is detecting anomalies.
- Walkthrough. A walkthrough, which is led by the author, can serve many objectives, such as evaluating quality and building confidence in the work product, educating reviewers, gaining consensus, generating new ideas, motivating and enabling authors to improve and detecting anomalies. Reviewers might perform an individual review before the walkthrough, but this is not required.
- Technical Review. A technical review is performed by technically qualified reviewers and led by a moderator. The objectives of a technical review are to gain consensus and make decisions regarding a technical problem, but also to detect anomalies, evaluate quality and build confidence in the work product, generate new ideas, and to motivate and enable authors to improve.
- Inspection. As inspections are the most formal type of review, they follow the complete generic process (see section 3.2.2). The main objective is to find the maximum number of anomalies. Other objectives are to evaluate quality, build confidence in the work product, and to motivate and enable authors to improve. Metrics are collected and used to improve the SDLC, including the inspection process. In inspections, the author cannot act as the review leader or scribe.

<details>
<summary>繁體中文對照</summary>

從非正式到正式，審查有許多類型。所需的正式程度取決於採用的 SDLC、開發流程成熟度、待審產物的重要性與複雜度、法律或法規要求，以及是否需要稽核軌跡。同一產物可用不同類型審查，例如先做非正式審查，之後再做較正式的審查。

選擇合適類型是達成審查目標的關鍵（見 3.2.5）。除了目標，也要考慮專案需要、可用資源、產物類型與風險、業務領域及公司文化等因素。

常用類型包括：

- 非正式審查（Informal Review）：不遵循既定流程，也不要求正式的文件輸出。主要目標是找出異常。
- 走查（Walkthrough）：由作者帶領，目標可以包括評估品質、建立對產物的信心、教導審查者、取得共識、產生新想法、鼓勵並協助作者改善、找出異常。審查者可事先個別審查，但並非必要。
- 技術審查（Technical Review）：由具技術資格的審查者執行，由 Moderator 帶領。目標是針對技術問題取得共識並作決策，也包括找出異常、評估品質、建立對產物的信心、產生新想法，以及鼓勵並協助作者改善。
- 檢查（Inspection）：最正式的審查類型，採用完整的通用流程（見 3.2.2）。主要目標是找出儘可能多的異常，也可用於評估品質、建立對產物的信心，及鼓勵並協助作者改善。會收集指標，用來改善 SDLC 與 Inspection 流程。作者不能擔任 Review Leader 或 Scribe。

</details>

### 3.2.5. Success Factors for Reviews／審查成功因素

**Key takeaway:** Successful reviews have clear objectives, measurable exit criteria, prepared participants, and support for learning and improvement.

There are several factors that determine the success of reviews, which include:

- Defining clear objectives and measurable exit criteria. Evaluation of participants should never be an objective
- Choosing the appropriate review type to achieve the given objectives, and to suit the type of work product, the review participants, the project needs and context
- Performing reviews on small chunks, so that reviewers do not lose concentration during an individual review and/or the review meeting (when held)
- Providing feedback from reviews to stakeholders and authors so they can improve the product and their activities (see section 3.2.1)
- Providing adequate time to participants to prepare for the review
- Support from management for the review process
- Making reviews part of the organization’s culture, to promote learning and process improvement
- Providing adequate training for all participants so they know how to fulfil their role
- Facilitating meetings

<details>
<summary>繁體中文對照</summary>

影響審查是否成功的因素包括：

- 設定明確目標與可衡量的結束準則；評估參與者本身絕不應成為審查目標。
- 選擇能達成目標，且適合工作產物類型、參與者、專案需要與情境的審查類型。
- 將產物拆成小部分來審查，讓審查者在個別審查及審查會議（若有）中維持專注。
- 將審查回饋提供給利害關係人及作者，讓他們能改善產品與工作方式（見 3.2.1）。
- 給參與者充足的準備時間。
- 取得管理階層對審查流程的支持。
- 將審查融入組織文化，促進學習與流程改善。
- 為所有參與者提供足夠訓練，使其知道如何履行自身職責。
- 主持並引導會議。

</details>
