# 6. Test Tools – 20 minutes／測試工具（20 分鐘）

[章節索引](index.md)

> 來源：[ISTQB® Certified Tester Foundation Level Syllabus v4.0.1（官方 PDF）](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=58)，2024-09-15，pp. 58–60。© International Software Testing Qualifications Board (ISTQB®)。本文為非商業學習用英文原文摘錄，繁體中文為學習用譯文。

## Keywords／關鍵字

**Takeaway:** Test automation is the key term for this chapter.

test automation

<details>
<summary>繁體中文對照</summary>

測試自動化（test automation）

</details>

## Learning Objectives for Chapter 6／第六章學習目標

**Takeaway:** Be able to explain how tools support testing (K2) and recall automation benefits and risks (K1).

**6.1 Tool Support for Testing**

- FL-6.1.1 (K2) Explain how different types of test tools support testing

**6.2 Benefits and Risks of Test Automation**

- FL-6.2.1 (K1) Recall the benefits and risks of test automation

<details>
<summary>繁體中文對照</summary>

**6.1 測試工具的支援**

- FL-6.1.1 (K2) 解釋不同類型的測試工具如何支援測試

**6.2 測試自動化的效益與風險**

- FL-6.2.1 (K1) 回想測試自動化的效益與風險

</details>

## 6.1. Tool Support for Testing／測試工具的支援

**Takeaway:** Identify a tool by the testing activity it supports, such as designing tests, executing them, or measuring coverage.

| 工具類型速查 | 繁中提示 |
| --- | --- |
| Test management tools | 管理需求、測試與缺陷 |
| Static testing tools | 支援審查與靜態分析 |
| Test design and test implementation tools | 產生測案、資料與程序 |
| Test execution and test coverage tools | 執行測試與衡量覆蓋率 |
| Non-functional testing tools | 執行難以手動完成的非功能測試 |
| DevOps tools | 支援交付管線、建置與 CI/CD |
| Collaboration tools | 協助溝通 |
| Tools supporting scalability and deployment standardization | 擴充規模與統一部署方式 |
| Any other tool that assists in testing | 依實際用途判斷，例如試算表 |

Test tools support and facilitate many test activities. Examples include, but are not limited to:

- Test management tools – increase the test process efficiency by facilitating management of the SDLC, requirements, tests, defects, configuration
- Static testing tools – support the tester in performing reviews and static analysis
- Test design and test implementation tools – facilitate generation of test cases, test data and test procedures
- Test execution and test coverage tools – facilitate automated test execution and coverage measurement
- Non-functional testing tools – allow the tester to perform non-functional testing that is difficult or impossible to perform manually
- DevOps tools – support the DevOps delivery pipeline, workflow tracking, automated build process(es), CI/CD
- Collaboration tools – facilitate communication
- Tools supporting scalability and deployment standardization (e.g., virtual machines, containerization tools)
- Any other tool that assists in testing (e.g., a spreadsheet is a test tool in the context of testing)

<details>
<summary>繁體中文對照</summary>

測試工具能支援多種測試活動，讓這些活動更容易進行。例子包括但不限於：

- 測試管理工具（Test management tools）：協助管理 SDLC、需求、測試、缺陷與組態，提高測試流程的效率。
- 靜態測試工具（Static testing tools）：支援測試人員執行審查（review）與靜態分析（static analysis）。
- 測試設計與實作工具（Test design and test implementation tools）：協助產生測試案例、測試資料與測試程序。
- 測試執行與覆蓋工具（Test execution and test coverage tools）：協助自動執行測試與衡量覆蓋率（coverage）。
- 非功能測試工具（Non-functional testing tools）：讓測試人員能執行難以或無法手動進行的非功能測試。
- DevOps 工具（DevOps tools）：支援 DevOps 交付管線、工作流程追蹤、自動建置流程與 CI/CD。
- 協作工具（Collaboration tools）：協助溝通。
- 支援擴充性與部署標準化的工具，例如虛擬機與容器化工具。
- 任何其他能協助測試的工具，例如試算表用於測試時也算是測試工具。

</details>

## 6.2. Benefits and Risks of Test Automation／測試自動化的效益與風險

**Takeaway:** Automation can make testing faster and more repeatable, but the benefits depend on the effort to adopt and maintain the tool and on how well it fits the work.

| 類別 | 考前速查 |
| --- | --- |
| Benefits／效益 | 節省重複作業時間、減少人為錯誤、提高評估客觀性、方便取得測試資訊、更早發現缺陷並加快回饋、騰出時間設計更深入的測試 |
| Risks／風險 | 期待過高、低估導入與維護成本、在適合手動測試時使用工具、過度依賴工具、供應商依賴、開源維護風險、平台不相容、不符法規或安全標準 |

Simply acquiring a tool does not guarantee success. Each new tool will require effort to achieve real and lasting benefits (e.g., for tool introduction, maintenance and training). There are also some risks, which need analysis and mitigation.

Potential benefits of using test automation include:

- Time saved by reducing repetitive manual work (e.g., execute regression tests, re-enter the same test data, compare expected results vs actual results, and check against coding standards)
- Prevention of simple human errors through greater consistency and repeatability (e.g., tests are consistently derived from requirements, test data is created in a systematic manner, and tests are executed by a tool in the same order with the same frequency)
- More objective assessment (e.g., coverage) and providing measures that are too complicated for humans to determine
- Easier access to information about testing to support test management and test reporting (e.g., statistics, graphs, and aggregated data about test progress, failure rates, and test execution duration)
- Reduced test execution times to provide earlier defect detection, faster feedback and faster time to market
- More time for testers to design new, deeper and more effective tests

Potential risks of using test automation include:

- Unrealistic expectations about the benefits of a tool (including functionality and ease of use).
- Inaccurate estimations of time, costs, effort required to introduce a tool, maintain test scripts and change the existing manual test process.
- Using a test tool when manual testing is more appropriate.
- Relying on a tool too much, e.g., ignoring the need of human critical thinking.
- The dependency on the tool vendor which may go out of business, retire the tool, sell the tool to a different vendor or provide poor support (e.g., responses to queries, upgrades, and defect fixes).
- Using an open-source software which may be abandoned, meaning that no further updates are available, or its internal components may require quite frequent updates as a further development.
- The automation tool is not compatible with the development platform.
- Choosing an unsuitable tool that did not comply with the regulatory requirements and/or safety standards.

<details>
<summary>繁體中文對照</summary>

光是取得工具並不能保證成功。每項新工具都需要投入心力（例如導入、維護與培訓），才能帶來實際且持續的效益。工具也會帶來一些需要分析與降低的風險。

使用測試自動化的潛在效益包括：

- 減少重複的手動作業以節省時間，例如執行迴歸測試（regression tests）、再次輸入相同的測試資料、比較預期與實際結果，以及檢查是否符合程式碼規範。
- 透過提高一致性與可重複性來避免簡單的人為錯誤，例如用一致的方式從需求推導測試、系統化地建立測試資料，以及由工具依相同順序和頻率執行測試。
- 提供更客觀的評估（例如覆蓋率），也能提供人工難以計算的度量值。
- 更容易取得測試資訊來支援測試管理與報告，例如測試進度、失敗率與測試執行耗時的統計資料、圖表及彙總資料。
- 縮短測試執行時間，讓團隊更早發現缺陷、更快取得回饋，並縮短產品上市所需時間。
- 讓測試人員有更多時間設計新的、更深入且更有效的測試。

使用測試自動化的潛在風險包括：

- 對工具的效益抱持不切實際的期待，包括對其功能與易用性的期待。
- 未能準確估算導入工具、維護測試腳本，以及變更現有手動測試流程所需的時間、成本與心力。
- 在手動測試更合適的情況下使用測試工具。
- 過度依賴工具，例如忽略人仍須運用批判性思考。
- 依賴工具供應商；供應商可能歇業、停止提供工具、將工具出售給其他供應商，或提供不佳的支援（例如回覆問題、提供升級與修正缺陷）。
- 使用的開源軟體可能停止維護，因而不再有更新；也可能在持續開發過程中，需要相當頻繁地更新內部元件。
- 自動化工具與開發平台不相容。
- 選用不符合適用法規要求或安全標準的工具。

</details>
