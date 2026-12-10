# 4. Test Analysis and Design – 390 minutes／測試分析與設計（390 分鐘）

[章節索引](index.md)

> 來源：[ISTQB® Certified Tester Foundation Level Syllabus v4.0.1（官方 PDF）](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=38)，2024-09-15，pp. 38–46。© International Software Testing Qualifications Board (ISTQB®)。本文為非商業學習用英文原文摘錄，繁體中文為學習用譯文。

## Keywords／關鍵字

acceptance criteria, acceptance test-driven development, black-box test technique, boundary value analysis, branch coverage, checklist-based testing, collaboration-based test approach, coverage, coverage item, decision table testing, equivalence partitioning, error guessing, experience-based test technique, exploratory testing, state transition testing, statement coverage, test technique, white-box test technique

<details>
<summary>繁體中文對照</summary>

驗收準則（acceptance criteria）、驗收測試驅動開發（acceptance test-driven development）、黑箱測試技術（black-box test technique）、邊界值分析（boundary value analysis）、分支覆蓋（branch coverage）、檢查表式測試（checklist-based testing）、協作式測試方法（collaboration-based test approach）、覆蓋率（coverage）、覆蓋項目（coverage item）、決策表測試（decision table testing）、等價類別劃分（equivalence partitioning）、錯誤猜測（error guessing）、經驗型測試技術（experience-based test technique）、探索式測試（exploratory testing）、狀態轉移測試（state transition testing）、敘述覆蓋（statement coverage）、測試技術（test technique）、白箱測試技術（white-box test technique）。

</details>

## Learning Objectives for Chapter 4／第四章學習目標

**4.1 Test Techniques Overview／測試技術概覽**

- FL-4.1.1 (K2) Distinguish black-box test techniques, white-box test techniques and experience-based test techniques

<details>
<summary>繁體中文對照</summary>

- FL-4.1.1 (K2) 區分黑箱、白箱與經驗型測試技術。

</details>

**4.2 Black-box Test Techniques／黑箱測試技術**

- FL-4.2.1 (K3) Use equivalence partitioning to derive test cases
- FL-4.2.2 (K3) Use boundary value analysis to derive test cases
- FL-4.2.3 (K3) Use decision table testing to derive test cases
- FL-4.2.4 (K3) Use state transition testing to derive test cases

<details>
<summary>繁體中文對照</summary>

- FL-4.2.1 (K3) 用等價類別劃分推導測試案例。
- FL-4.2.2 (K3) 用邊界值分析推導測試案例。
- FL-4.2.3 (K3) 用決策表測試推導測試案例。
- FL-4.2.4 (K3) 用狀態轉移測試推導測試案例。

</details>

**4.3 White-box Test Techniques／白箱測試技術**

- FL-4.3.1 (K2) Explain statement testing
- FL-4.3.2 (K2) Explain branch testing
- FL-4.3.3 (K2) Explain the value of white-box testing

<details>
<summary>繁體中文對照</summary>

- FL-4.3.1 (K2) 解釋敘述測試。
- FL-4.3.2 (K2) 解釋分支測試。
- FL-4.3.3 (K2) 解釋白箱測試的價值。

</details>

**4.4 Experience-based Test Techniques／經驗型測試技術**

- FL-4.4.1 (K2) Explain error guessing
- FL-4.4.2 (K2) Explain exploratory testing
- FL-4.4.3 (K2) Explain checklist-based testing

<details>
<summary>繁體中文對照</summary>

- FL-4.4.1 (K2) 解釋錯誤猜測。
- FL-4.4.2 (K2) 解釋探索式測試。
- FL-4.4.3 (K2) 解釋檢查表式測試。

</details>

**4.5 Collaboration-based Test Approaches／協作式測試方法**

- FL-4.5.1 (K2) Explain how to write user stories in collaboration with developers and business representatives
- FL-4.5.2 (K2) Classify the different options for writing acceptance criteria
- FL-4.5.3 (K3) Use acceptance test-driven development (ATDD) to derive test cases

<details>
<summary>繁體中文對照</summary>

- FL-4.5.1 (K2) 解釋如何與開發人員及業務代表協作撰寫 User Story。
- FL-4.5.2 (K2) 分類不同的 Acceptance Criteria 撰寫方式。
- FL-4.5.3 (K3) 用 ATDD 推導測試案例。

</details>

## Quick Reference／考前速查

| 概念 | 判斷線索 |
| --- | --- |
| Black-box / White-box / Experience-based | 依規格行為／依內部結構／依測試人員知識與經驗 |
| Equivalence Partitioning | 每個有效與無效分區至少測一次；Each Choice 不要求測遍組合 |
| Boundary Value Analysis | 只用於有序分區；2-value 取邊界值與相鄰分區最近值，3-value 取邊界值與兩側最近值 |
| Decision Table Testing | 每欄是一條規則；覆蓋率分母只計可行規則 |
| State Transition Testing | 分清楚覆蓋的是狀態、有效轉移，還是包含無效轉移的所有轉移 |
| Statement / Branch Coverage | 數可執行敘述／數控制流分支；100% branch 涵蓋 100% statement，反之不成立 |
| Error Guessing / Exploratory / Checklist-based | 依常見失效猜測／邊學邊設計、執行及評估／依可獨立檢查的清單項目測試 |
| Acceptance Criteria / ATDD | 用情境或規則寫清楚驗收條件／實作前從驗收準則推導範例與測試 |

## 4.1. Test Techniques Overview／測試技術概覽

**Key takeaway:** Test techniques turn analysis and design into a systematic selection of test conditions, coverage items, and data.

Test techniques support the tester in test analysis (what to test) and in test design (how to test). Test techniques help to develop a relatively small, but sufficient, set of test cases in a systematic way. Test techniques also help the tester to define test conditions, identify coverage items, and identify test data during the test analysis and design. Further information on test techniques can be found in the ISO/IEC/IEEE 29119-4 standard, and in (Beizer 1990, Craig 2002, Copeland 2004, Koomen 2006, Jorgensen 2014, Ammann 2016, Forgács 2019).

In this syllabus, test techniques are classified as black-box, white-box, and experience-based.

Black-box test techniques (also known as specification-based techniques) are based on an analysis of the specified behavior of the test object without reference to its internal structure. Therefore, the test cases are independent of how the software is implemented. Consequently, if the implementation changes, but the required behavior stays the same, then the test cases are still useful.

White-box test techniques (also known as structure-based techniques) are based on an analysis of the test object’s internal structure and processing. As the test cases are dependent on how the software is designed, they can only be created after the design or implementation of the test object.

Experience-based test techniques effectively use the knowledge and experience of testers for the design and implementation of test cases. The effectiveness of these test techniques depends heavily on the tester’s skills. Experience-based test techniques can detect defects that may be missed using the black-box test techniques and white-box test techniques. Hence, experience-based test techniques are complementary to the black-box test techniques and white-box test techniques.

<details>
<summary>繁體中文對照</summary>

測試技術支援測試分析（測什麼）與測試設計（怎麼測），讓測試人員有系統地建立數量相對少、但足以達成目標的測試案例，也協助定義測試條件、辨識覆蓋項目與測試資料。可參考 ISO/IEC/IEEE 29119-4 及 Beizer 1990、Craig 2002、Copeland 2004、Koomen 2006、Jorgensen 2014、Ammann 2016、Forgács 2019。

本課綱將測試技術分為黑箱、白箱及經驗型。

黑箱測試技術（又稱以規格為基礎的技術）分析測試對象的規定行為，不參考內部結構。因此案例不依賴軟體的實作方式；只要要求的行為不變，即使實作改變，原案例仍可使用。

白箱測試技術（又稱以結構為基礎的技術）分析測試對象的內部結構與處理方式。案例依賴軟體的設計，因此要等測試對象完成設計或實作後才能建立。

經驗型測試技術運用測試人員的知識與經驗來設計及實作測試案例。成效高度取決於測試人員的技能，可找出黑箱與白箱技術可能漏掉的缺陷，因此能補足兩者。

</details>

## 4.2. Black-Box Test Techniques／黑箱測試技術

**Key takeaway:** Select a black-box technique based on whether the specification describes partitions, boundaries, combinations, or state changes.

Commonly used black-box test techniques discussed in the following sections are:

- Equivalence Partitioning
- Boundary Value Analysis
- Decision Table Testing
- State Transition Testing

<details>
<summary>繁體中文對照</summary>

下列各節討論常用的黑箱測試技術：

- 等價類別劃分（Equivalence Partitioning）
- 邊界值分析（Boundary Value Analysis）
- 決策表測試（Decision Table Testing）
- 狀態轉移測試（State Transition Testing）

</details>

### 4.2.1. Equivalence Partitioning／等價類別劃分

**Key takeaway:** Cover every identified equivalence partition, including invalid partitions, using representative values.

Equivalence Partitioning (EP) divides data into partitions (known as equivalence partitions) based on the expectation that all the elements of a given partition are to be processed in the same way by the test object. The theory behind this technique is that if a test case, that tests one value from an equivalence partition, detects a defect, this defect should also be detected by test cases that test any other value from the same partition. Therefore, one test for each partition is sufficient.

Equivalence partitions can be identified for any data element related to the test object, including inputs, outputs, configuration items, internal values, time-related values, and interface parameters. The partitions may be continuous or discrete, ordered or unordered, finite or infinite. The partitions must not overlap and must be non-empty sets.

For simple test items, EP can be easy, but in practice, understanding how the test object will treat different values is often complicated. Therefore, partitioning should be done with care.

A partition containing valid values is called a valid partition. A partition containing invalid values is called an invalid partition. The definitions of valid and invalid values may vary among teams and organizations. For example, valid values may be interpreted as those that should be processed by the test object or as those for which the specification defines their processing. Invalid values may be interpreted as those that should be ignored or rejected by the test object or as those for which no processing is defined in the test object specification.

In EP, the coverage items are the equivalence partitions. To achieve 100% coverage with this test technique, test cases must exercise all identified partitions (including invalid partitions) by covering each partition at least once. Coverage is measured as the number of partitions exercised by at least one test case, divided by the total number of identified partitions, and is expressed as a percentage.

Many test items include multiple sets of partitions (e.g., test items with more than one input parameter), which means that a test case will cover partitions from different sets of partitions. The simplest coverage criterion in the case of multiple sets of partitions is called Each Choice coverage (Ammann 2016). Each Choice coverage requires test cases to exercise each partition from each set of partitions at least once. Each Choice coverage does not take into account combinations of partitions.

<details>
<summary>繁體中文對照</summary>

等價類別劃分（EP）根據測試對象預期會以相同方式處理某些資料，將資料劃為等價分區。其理論是：若測試分區內某個值能發現缺陷，測試同一分區任何其他值也應能發現該缺陷。因此每個分區測一次就足夠。

與測試對象有關的資料都可能有等價分區，包括輸入、輸出、組態項目、內部值、時間相關值與介面參數。分區可為連續或離散、有序或無序、有限或無限；彼此不得重疊，也不得為空集合。

對簡單的測試項目，EP 可能不難；實務上要了解測試對象如何處理不同的值往往很複雜，因此劃分時應仔細判斷。

包含有效值的分區稱為有效分區，包含無效值的則稱為無效分區。有效與無效的定義可能因團隊或組織而異。例如，有效值可指測試對象應處理的值，或規格已有定義處理方式的值；無效值可指應被忽略或拒絕的值，或規格未定義處理方式的值。

EP 的覆蓋項目是等價分區。要達到 100% 覆蓋，每個辨識出的分區（包括無效分區）都必須至少測試一次。覆蓋率是至少被一個案例測到的分區數除以辨識出的分區總數，以百分比表示。

許多測試項目有多組分區，例如有多個輸入參數，此時一個案例會涵蓋不同組的分區。最簡單的準則是 Each Choice Coverage（Ammann 2016）：每組中的每個分區至少測一次，不考慮分區的組合。

</details>

### 4.2.2. Boundary Value Analysis／邊界值分析

**Key takeaway:** Use 2-value or 3-value BVA to test boundaries of ordered partitions and their nearest neighbors.

Boundary Value Analysis (BVA) is a test technique based on exercising the boundaries of equivalence partitions. Therefore, BVA can only be used for ordered partitions. The minimum and maximum values of a partition are its boundary values. In the case of BVA, if two elements belong to the same partition, all elements between them must also belong to that partition.

BVA focuses on the boundary values of the partitions because developers are more likely to make errors with these boundary values. Typical defects found by BVA are located where implemented boundaries are misplaced to positions above or below their intended positions or are omitted altogether.

This syllabus covers two versions of the BVA: 2-value and 3-value BVA. They differ in terms of coverage items per boundary that need to be exercised to achieve 100% coverage.

In 2-value BVA (Craig 2002, Myers 2011), for each boundary value there are two coverage items: this boundary value and its closest neighbor belonging to the adjacent partition. To achieve 100% coverage with 2-value BVA, test cases must exercise all coverage items, i.e., all identified boundary values. Coverage is measured as the number of boundary values that were exercised, divided by the total number of identified boundary values, and is expressed as a percentage.

In 3-value BVA (Koomen 2006, O’Regan 2019), for each boundary value there are three coverage items: this boundary value and both its neighbors. Therefore, in 3-value BVA some of the coverage items may not be boundary values. To achieve 100% coverage with 3-value BVA, test cases must exercise all coverage items, i.e., identified boundary values and their neighbors. Coverage is measured as the number of boundary values and their neighbors exercised, divided by the total number of identified boundary values and their neighbors, and is expressed as a percentage.

3-value BVA is more rigorous than 2-value BVA as it may detect defects overlooked by 2-value BVA. For example, if the decision “if (x ≤ 10) …” is incorrectly implemented as “if (x = 10) …”, no test data derived from the 2-value BVA (x = 10, x = 11) can detect the defect. However, x = 9, derived from the 3-value BVA, is likely to detect it.

<details>
<summary>繁體中文對照</summary>

邊界值分析（BVA）測試等價分區的邊界，所以只能用於有序分區。分區最小值與最大值是邊界值。若兩個元素同屬一個分區，它們之間的所有元素也都必須屬於該分區。

BVA 聚焦於分區邊界，因為開發人員較容易在這些值上出錯。典型缺陷包括實作的邊界偏高、偏低或完全遺漏。

課綱介紹 2-value 與 3-value BVA，差別在於要達成 100% 覆蓋時，每個邊界必須測到的覆蓋項目。

2-value BVA（Craig 2002、Myers 2011）中，每個邊界值有兩個覆蓋項目：該邊界值及相鄰分區最接近它的值。要達成 100% 覆蓋，案例必須測到所有覆蓋項目，也就是辨識出的所有邊界值。覆蓋率是測到的邊界值數除以辨識出的邊界值總數，以百分比表示。

3-value BVA（Koomen 2006、O’Regan 2019）中，每個邊界值有三個覆蓋項目：該值與兩側最接近它的值。因此有些覆蓋項目可能不是邊界值。要達成 100% 覆蓋，必須測到所有辨識出的邊界值及其相鄰值。分子為已測到的邊界值與相鄰值數，分母為已辨識的邊界值與相鄰值總數，以百分比表示。

3-value BVA 較嚴謹，可能發現 2-value BVA 漏掉的缺陷。例如，若把 `if (x ≤ 10) …` 誤寫為 `if (x = 10) …`，2-value BVA 的 `x = 10`、`x = 11` 都無法發現此缺陷，但 3-value BVA 取出的 `x = 9` 有機會發現。

</details>

### 4.2.3. Decision Table Testing／決策表測試

**Key takeaway:** Derive a test for each feasible rule needed for coverage, where a rule maps a condition combination to expected actions.

Decision tables are used for testing the implementation of requirements that specify how different combinations of conditions result in different outcomes. Decision tables are an effective way of recording complex logic, such as business rules.

When creating decision tables, the conditions and the resulting actions of the system are defined. These form the rows of the table. Each column corresponds to a decision rule that defines a unique combination of conditions, along with the associated actions. In limited-entry decision tables all the values of the conditions and actions (except for irrelevant or infeasible ones; see below) are shown as Boolean values (true or false). Alternatively, in extended-entry decision tables some or all the conditions and actions may also take on multiple values (e.g., ranges of numbers, equivalence partitions, discrete values).

The notation for conditions is as follows: “T” (true) means that the condition is satisfied. “F” (false) means that the condition is not satisfied. “–” means that the value of the condition is irrelevant for the action outcome. “N/A” means that the condition is infeasible for a given rule. For actions: “X” means that the action should occur. Blank means that the action should not occur. Other notations may also be used.

A full decision table has enough columns to cover every combination of conditions. The table can be simplified by deleting columns containing infeasible combinations of conditions. The table can also be minimized by merging columns, in which some conditions do not affect the outcome, into a single column. Decision table minimization algorithms are out of scope of this syllabus.

In decision table testing, the coverage items are the columns containing feasible combinations of conditions. To achieve 100% coverage with this technique, test cases must exercise all these columns. Coverage is measured as the number of exercised columns, divided by the total number of feasible columns, and is expressed as a percentage.

The strength of decision table testing is that it provides a systematic approach to identify all the combinations of conditions, some of which might otherwise be overlooked. It also helps to find any gaps or contradictions in the requirements. If there are many conditions, exercising all the decision rules may be time consuming, since the number of rules grows exponentially with the number of conditions. In such a case, to reduce the number of rules that need to be exercised, a minimized decision table or a risk-based approach may be used.

<details>
<summary>繁體中文對照</summary>

決策表用於測試條件組合會產生何種結果的需求，也很適合記錄業務規則等複雜邏輯。

建立決策表時，先定義條件與系統應採取的動作，列為表格的各列。每個欄對應一條決策規則，定義一個獨特的條件組合及相關動作。Limited-entry Decision Table 以布林值表示條件與動作（除了無關或不可行的情況，見下文）；Extended-entry Decision Table 則容許部分或所有條件及動作有多種取值，如數值範圍、等價分區或離散值。

就條件而言，`T` 表示成立、`F` 表示不成立、`–` 表示該條件值不影響動作結果，`N/A` 表示該條件對此規則不可行。就動作而言，`X` 表示應執行，空白表示不應執行。也可使用其他記號。

完整決策表有足夠的欄涵蓋所有條件組合。可刪除不可行組合所在的欄；若某些條件不影響結果，也可將相關欄合併以縮減表格。決策表最小化演算法不在本課綱範圍內。

覆蓋項目是含有可行條件組合的欄。要達到 100% 覆蓋，案例必須測到所有這些欄。覆蓋率是已測到的欄數除以可行欄總數，以百分比表示。

決策表測試可有系統地找出所有條件組合，包括容易漏掉的組合，也能找出需求缺漏或矛盾。條件多時，規則數呈指數成長，全部測試可能很耗時；可改用縮減後的決策表或風險導向方法來減少需測的規則。

</details>

### 4.2.4. State Transition Testing／狀態轉移測試

**Key takeaway:** Design event sequences against a state model and distinguish state, valid-transition, and all-transition coverage.

A state diagram models the behavior of a system by showing its possible states and valid state transitions. A transition is initiated by an event, which may be additionally qualified by a guard condition. The transitions are assumed to be instantaneous and may sometimes result in the software taking action. The common transition labeling syntax is as follows: “event [guard condition] / action”. Guard conditions and actions can be omitted if they do not exist or are irrelevant for the tester.

A state table is a model equivalent to a state diagram. Its rows represent states, and its columns represent events (together with guard conditions if they exist). Table entries (cells) represent transitions, and contain the target state, as well as the resulting actions, if defined. In contrast to the state diagram, the state table explicitly shows invalid transitions, which are represented by empty cells.

A test case based on a state diagram or state table is usually represented as a sequence of events, which results in a sequence of state changes (and actions, if needed). One test case may, and usually will, cover several transitions between states.

There exist many coverage criteria for state transition testing. This syllabus discusses three of them.

In all states coverage, the coverage items are the states. To achieve 100% all states coverage, test cases must ensure that all the states are exercised. Coverage is measured as the number of exercised states divided by the total number of states and is expressed as a percentage.

In valid transitions coverage (also called 0-switch coverage), the coverage items are single valid transitions. To achieve 100% valid transitions coverage, test cases must exercise all the valid transitions. Coverage is measured as the number of exercised valid transitions divided by the total number of valid transitions and is expressed as a percentage.

In all transitions coverage, the coverage items are all the transitions shown in a state table. To achieve 100% all transitions coverage, test cases must exercise all the valid transitions and attempt to execute invalid transitions. Testing only one invalid transition in a single test case helps to avoid defect masking, i.e., a situation in which one defect prevents the detection of another. Coverage is measured as the number of valid and invalid transitions exercised or attempted to be covered by executed test cases, divided by the total number of valid and invalid transitions, and is expressed as a percentage.

All states coverage is weaker than valid transitions coverage, because it can typically be achieved without exercising all the transitions. Valid transitions coverage is the most widely used coverage criterion. Achieving full valid transitions coverage guarantees full all states coverage. Achieving full all transitions coverage guarantees both full all states coverage and full valid transitions coverage and should be a minimum requirement for mission and safety-critical software.

<details>
<summary>繁體中文對照</summary>

狀態圖以可能的狀態與有效轉移描述系統行為。轉移由事件觸發，可加上守衛條件（Guard Condition）限制。轉移視為瞬間完成，且有時會使軟體執行動作。常見標記語法為 `event [guard condition] / action`。條件或動作若不存在，或與測試無關，可以省略。

狀態表和狀態圖是等價模型。列代表狀態，欄代表事件及存在的守衛條件，儲存格代表轉移，包含目標狀態與已定義的動作。不同於狀態圖，狀態表用空白儲存格明確表示無效轉移。

根據狀態圖或狀態表設計的案例通常是一連串事件，會產生一連串狀態變化，以及必要的動作。一個案例可以且通常會涵蓋數個轉移。

狀態轉移測試有多種覆蓋準則，本課綱討論其中三種。

所有狀態覆蓋的項目是狀態。要達成 100% 覆蓋，案例須到達所有狀態。覆蓋率是已涵蓋狀態數除以狀態總數，以百分比表示。

有效轉移覆蓋（也稱 0-switch Coverage）的項目是單次有效轉移。要達成 100% 覆蓋，須測到所有有效轉移。覆蓋率是已測有效轉移數除以有效轉移總數，以百分比表示。

所有轉移覆蓋的項目是狀態表中的所有轉移。要達成 100% 覆蓋，須執行所有有效轉移並嘗試所有無效轉移。每個案例只測一個無效轉移，有助於避免缺陷遮蔽（Defect Masking），也就是某個缺陷阻礙另一個缺陷被發現。覆蓋率是已執行或嘗試的有效與無效轉移數除以兩者總數，以百分比表示。

所有狀態覆蓋比有效轉移覆蓋弱，因為通常不必測完所有轉移就能達成。有效轉移覆蓋是最常用的準則。100% 有效轉移覆蓋保證 100% 所有狀態覆蓋。100% 所有轉移覆蓋同時保證前兩者，也是任務關鍵和安全關鍵軟體應採用的最低要求。

</details>

## 4.3. White-Box Test Techniques／白箱測試技術

**Key takeaway:** Statement and branch testing measure how much of the executable structure is exercised.

Because of their popularity and simplicity, this section focuses on two code-related white-box test techniques:

- Statement testing
- Branch testing

There are more rigorous white-box test techniques that are used in some safety-critical, mission-critical, or high-integrity environments to achieve more thorough code coverage. There are also white-box test techniques used in higher test levels (e.g., API testing), or using coverage not related to code (e.g., neuron coverage in neural network testing). These techniques are not discussed in this syllabus.

<details>
<summary>繁體中文對照</summary>

由於普及且簡單，本節聚焦於兩種與程式碼相關的白箱測試技術：

- 敘述測試（Statement Testing）
- 分支測試（Branch Testing）

部分安全關鍵、任務關鍵或高完整性環境會使用更嚴謹的白箱技術，達到更全面的程式碼覆蓋。也有用於較高測試層級的白箱技術（如 API 測試），或採用非程式碼覆蓋的技術（如神經網路測試中的神經元覆蓋）。本課綱不討論這些技術。

</details>

### 4.3.1. Statement Testing and Statement Coverage／敘述測試與敘述覆蓋

**Key takeaway:** Statement coverage counts executable statements exercised, without guaranteeing that all decisions or defects have been tested.

In statement testing, the coverage items are executable statements. The aim is to design test cases that exercise statements in the code until an acceptable level of coverage is achieved. Coverage is measured as the number of statements exercised by the test cases divided by the total number of executable statements in the code, and is expressed as a percentage.

When 100% statement coverage is achieved, it ensures that all executable statements in the code have been exercised at least once. In particular, this means that each statement with a defect will be executed, which may cause a failure demonstrating the presence of the defect. However, exercising a statement with a test case will not detect defects in all cases. For example, it may not detect defects that are data dependent (e.g., a division by zero that only fails when a denominator is set to zero). Also, 100% statement coverage does not ensure that all the decision logic has been tested as, for instance, it may not exercise all the branches (see chapter 4.3.2) in the code.

<details>
<summary>繁體中文對照</summary>

敘述測試以可執行敘述為覆蓋項目，目標是設計案例執行程式碼中的敘述，直到達到可接受的覆蓋程度。覆蓋率是案例執行過的敘述數除以程式碼中可執行敘述總數，以百分比表示。

100% 敘述覆蓋表示所有可執行敘述至少執行過一次。有缺陷的敘述也會執行，可能引發失效而暴露缺陷，但並不一定能測出缺陷，例如只有分母為零才出現的除以零失效。100% 敘述覆蓋也不保證所有決策邏輯都已測試，例如可能還有未執行的分支（見 4.3.2）。

</details>

### 4.3.2. Branch Testing and Branch Coverage／分支測試與分支覆蓋

**Key takeaway:** Full branch coverage implies full statement coverage, but does not guarantee that every path has been executed.

A branch is a transfer of control between two nodes in the control flow graph, which shows the possible sequences in which source code statements are executed in the test object. Each transfer of control can be either unconditional (i.e., straight-line code) or conditional (i.e., a decision outcome).

In branch testing the coverage items are branches and the aim is to design test cases to exercise branches in the code until an acceptable level of coverage is achieved. Coverage is measured as the number of branches exercised by the test cases divided by the total number of branches and is expressed as a percentage.

When 100% branch coverage is achieved, all branches in the code, unconditional and conditional, are exercised by test cases. Conditional branches typically correspond to a true or false outcome from an “if...then” decision, an outcome from a switch/case statement, or a decision to exit or continue in a loop. However, exercising a branch with a test case will not detect defects in all cases. For example, it may not detect defects requiring the execution of a specific path in a code.

Branch coverage subsumes statement coverage. This means that any set of test cases achieving 100% branch coverage also achieves 100% statement coverage (but not vice versa).

<details>
<summary>繁體中文對照</summary>

分支是控制流程圖（Control Flow Graph）中兩個節點之間的控制轉移。流程圖顯示測試對象原始碼敘述可能的執行順序。每次轉移可以是無條件的（直線程式碼）或有條件的（決策的某個結果）。

分支測試以分支為覆蓋項目，設計測試案例執行分支，直到達到可接受的覆蓋程度。覆蓋率是案例執行過的分支數除以分支總數，以百分比表示。

100% 分支覆蓋表示條件與無條件分支都已由測試案例執行。條件分支通常對應 `if...then` 的真或假、`switch/case` 的一個結果，或迴圈要繼續還是離開的決策。但執行分支不一定能找出缺陷，例如必須執行特定程式路徑才會顯現的缺陷。

分支覆蓋涵蓋敘述覆蓋。因此任何達到 100% 分支覆蓋的案例集合，也會達到 100% 敘述覆蓋；反過來則不一定。

</details>

### 4.3.3. The Value of White-box Testing／白箱測試的價值

**Key takeaway:** White-box testing measures implementation coverage, but may miss an omitted requirement that has no corresponding implementation.

A fundamental strength that all white-box test techniques share is that the entire software implementation is taken into account during testing, which facilitates defect detection even when the software specification is vague, outdated or incomplete. A corresponding weakness is that if the software does not implement one or more requirements, white-box testing may not detect the resulting defects of omission (Watson 1996).

White-box test techniques can be used in static testing (e.g., during dry runs of code). They are well suited to reviewing code not yet ready for execution (Hetzel 1988), pseudocode and other high-level or top-down logic which can be modeled with a control flow graph.

Performing only black-box testing does not provide a measure of actual code coverage. White-box coverage measures provide an objective measurement of coverage and the necessary information to allow additional tests to be generated to increase this coverage, and subsequently increase confidence in the code.

<details>
<summary>繁體中文對照</summary>

白箱技術的共同優點是測試時考量整體軟體實作，即使規格不明確、過時或不完整，也有助於發現缺陷。相對的弱點是，如果軟體漏做了一項以上的需求，可能無法發現由此產生的遺漏缺陷（Watson 1996）。

白箱技術可用於靜態測試，例如人工推演程式。也適合審查尚無法執行的程式碼（Hetzel 1988）、虛擬碼，以及可用控制流程圖建模的高階或由上而下的邏輯。

只做黑箱測試無法得知實際程式碼覆蓋率。白箱覆蓋指標提供客觀衡量與必要資訊，讓團隊能補充測試、提高覆蓋率，進而增加對程式碼的信心。

</details>

## 4.4. Experience-based Test Techniques／經驗型測試技術

**Key takeaway:** Experience-based techniques use prior knowledge and ongoing learning to investigate potential defects.

Commonly used experience-based test techniques discussed in the following sections are:

- Error guessing
- Exploratory testing
- Checklist-based testing

<details>
<summary>繁體中文對照</summary>

下列各節討論常用的經驗型測試技術：

- 錯誤猜測（Error Guessing）
- 探索式測試（Exploratory Testing）
- 檢查表式測試（Checklist-based Testing）

</details>

### 4.4.1. Error Guessing／錯誤猜測

**Key takeaway:** Error guessing uses knowledge of past behavior and typical mistakes and failures to decide what to test.

Error guessing is a test technique used to anticipate the occurrence of errors, defects, and failures, based on the tester’s knowledge, including:

- How the application has worked in the past
- The types of errors the developers tend to make and the types of defects that result from these errors
- The types of failures that have occurred in other, similar applications

In general, errors, defects and failures may be related to: input (e.g., correct input not accepted, parameters wrong or missing), output (e.g., wrong format, wrong result), logic (e.g., missing cases, wrong operator), computation (e.g., incorrect operand, wrong computation), interfaces (e.g., parameter mismatch, incompatible types), or data (e.g., incorrect initialization, wrong type).

Fault attacks are a way to implement error guessing. This test technique requires the tester to create or acquire a list of possible errors, defects and failures, and to design tests that will identify defects associated with the errors, expose the defects, or cause the failures. These lists can be built based on experience, defect and failure data, or from common knowledge about why software fails.

See (Whittaker 2002, Whittaker 2003, Andrews 2006) for more information on error guessing and fault attacks.

<details>
<summary>繁體中文對照</summary>

錯誤猜測依測試人員的知識，推測 Error、Defect 與 Failure 可能出現在哪裡。這些知識包括：

- 應用程式過往如何運作。
- 開發人員容易犯的錯誤類型及其造成的缺陷類型。
- 其他相似應用程式曾發生的失效類型。

一般而言，錯誤、缺陷與失效可能涉及輸入（如有效輸入不被接受、參數錯誤或缺少）、輸出（如格式或結果錯誤）、邏輯（如漏掉某個情況、運算子錯誤）、計算（如運算元不正確、算式錯誤）、介面（如參數不符、型別不相容）或資料（如初始化不正確、型別錯誤）。

Fault Attack 是落實錯誤猜測的一種方式。測試人員建立或取得可能的錯誤、缺陷及失效清單，再設計測試來找出與錯誤相關的缺陷、暴露缺陷或引發失效。清單可以依據經驗、缺陷與失效資料，或軟體通常為何失效的知識來建立。

關於錯誤猜測與 Fault Attack，可參考 Whittaker 2002、Whittaker 2003、Andrews 2006。

</details>

### 4.4.2. Exploratory Testing／探索式測試

**Key takeaway:** Exploratory testing combines learning, design, execution, and evaluation, optionally within a time-boxed session guided by a charter.

In exploratory testing, tests are simultaneously designed, executed, and evaluated while the tester learns about the test object. The testing is used to learn more about the test object, to explore it more deeply with focused tests, and to create tests for untested areas.

Exploratory testing is sometimes performed using session-based testing to structure the testing. In a session-based approach, exploratory testing is performed within a defined time box. The tester uses a test charter containing test objectives to guide the testing. The test session is usually followed by a debriefing that involves a discussion between the tester and stakeholders interested in the test results of the test session. In this approach test objectives may be treated as high-level test conditions. Coverage items are identified and exercised during the test session. The tester may use test session sheets to document the steps followed and the discoveries made.

Exploratory testing is useful when there are few or inadequate specifications or there is significant time pressure on the testing. Exploratory testing is also useful to complement other more formal test techniques. Exploratory testing will be more effective if the tester is experienced, has domain knowledge and has a high degree of essential skills, like analytical skills, curiosity and creativeness (see section 1.5.1).

Exploratory testing can incorporate the use of other test techniques (e.g., equivalence partitioning). More information about exploratory testing can be found in (Kaner 1999, Whittaker 2009, Hendrickson 2013).

<details>
<summary>繁體中文對照</summary>

探索式測試讓測試人員在了解測試對象的同時設計、執行與評估測試。測試用來加深對測試對象的了解、針對重點深入探索，並為未測區域建立測試。

有時可用 Session-based Testing 為探索提供結構，在固定時限（Time Box）內執行，由包含測試目標的 Test Charter 引導。結束後通常會做 Debrief，由測試人員和關心結果的利害關係人討論。目標可視為高階測試條件，覆蓋項目則在測試期間辨識並執行。測試人員可用測試工作表記錄步驟及發現。

規格很少或不充分、或測試時程很緊時，探索式測試很有用，也能補足較正式的測試技術。測試人員若具經驗、領域知識、分析能力、好奇心與創造力等關鍵技能，成效會更好（見 1.5.1）。

探索式測試可結合其他測試技術，例如等價類別劃分。更多資訊可參考 Kaner 1999、Whittaker 2009、Hendrickson 2013。

</details>

### 4.4.3. Checklist-Based Testing／檢查表式測試

**Key takeaway:** Keep checklist items independently checkable and update them as defect patterns change.

In checklist-based testing, a tester designs, implements, and executes tests to cover test conditions from a checklist. Checklists can be built based on experience, knowledge about what is important for the user, or an understanding of why and how software fails. Checklists should not contain items that can be checked automatically, items better suited as entry criteria, exit criteria, or items that are too general (Brykczynski 1999).

Checklist items are often phrased in the form of a question. It should be possible to check each item separately and directly. These items may refer to requirements, graphical interface properties, quality characteristics or other forms of test conditions. Checklists can be created to support various test types, including functional and non-functional testing (e.g., 10 heuristics for usability testing (Nielsen 1994)).

Some checklist entries may gradually become less effective over time because the developers will learn to avoid making the same errors. New entries may also need to be added to reflect newly found high severity defects. Therefore, checklists should be regularly updated based on defect analysis. However, care should be taken to avoid letting the checklist become too long (Gawande 2009).

In the absence of detailed test cases, checklist-based testing can provide guidelines and some degree of consistency for the testing. If the checklists are high-level, some variability in the actual testing is likely to occur, resulting in potentially greater coverage but less repeatability.

<details>
<summary>繁體中文對照</summary>

檢查表式測試依清單所列的測試條件來設計、實作及執行測試。清單可依經驗、對使用者重視之處的理解，或對軟體失效原因及方式的認識建立。不應納入能自動檢查、較適合列為進入或結束準則，或過於籠統的項目（Brykczynski 1999）。

項目常以問題呈現，每項都應能獨立、直接檢查。項目可涉及需求、圖形介面屬性、品質特性或其他測試條件。可用清單支援功能與非功能等不同測試類型，例如易用性測試的十項啟發式原則（Nielsen 1994）。

開發人員學會避免重複犯錯後，某些項目可能逐漸失去效用。新發現的高嚴重度缺陷也可能需要新增項目，因此應依缺陷分析定期更新，但要避免清單過長（Gawande 2009）。

沒有詳細測試案例時，檢查表可提供指引及一定程度的一致性。若清單偏高階，實際執行會有較多變化，可能提升覆蓋範圍，但會降低可重複性。

</details>

## 4.5. Collaboration-based Test Approaches／協作式測試方法

**Key takeaway:** Collaboration and communication help prevent defects as well as support their detection.

Each of the above-mentioned test techniques (see sections 4.2, 4.3, 4.4) has a particular objective with respect to defect detection. Collaboration-based approaches, on the other hand, focus also on defect avoidance by collaboration and communication.

<details>
<summary>繁體中文對照</summary>

前述技術（見 4.2、4.3、4.4）各有特定的缺陷偵測目標。協作式方法也著重透過協作及溝通來避免缺陷。

</details>

### 4.5.1. Collaborative User Story Writing／協作撰寫 User Story

**Key takeaway:** Business, development, and testing perspectives help turn a user story into shared, testable expectations.

| 3 C’s | 記憶線索 |
| --- | --- |
| Card | 記載故事的媒介 |
| Conversation | 討論軟體會如何使用 |
| Confirmation | 用驗收準則確認 |

| INVEST | 記憶線索 |
| --- | --- |
| Independent | 可以獨立處理 |
| Negotiable | 細節可協商 |
| Valuable | 對使用者或購買者有價值 |
| Estimable | 可估算工作量 |
| Small | 範圍夠小 |
| Testable | 結果可測試 |

A user story represents a feature that will be valuable to either a user or purchaser of a system or software. User stories have three critical aspects (Jeffries 2000), called together the “3 C’s”:

- Card – the medium describing a user story (e.g., an index card, an entry in an electronic board)
- Conversation – explains how the software will be used (can be documented or verbal)
- Confirmation – the acceptance criteria (see section 4.5.2)

The most common format for a user story is “As a [role], I want [goal to be accomplished], so that I can [resulting business value for the role]”, followed by the acceptance criteria.

Collaborative authorship of the user story can use techniques such as brainstorming and mind mapping. The collaboration allows the team to obtain a shared vision of what should be delivered, by taking into account three perspectives: business, development and testing.

Good user stories should be: Independent, Negotiable, Valuable, Estimable, Small and Testable (INVEST). If a stakeholder does not know how to test a user story, this may indicate that the user story is not clear enough, or that it does not reflect something valuable to them, or that the stakeholder just needs help in testing (Wake 2003).

<details>
<summary>繁體中文對照</summary>

User Story 代表對系統或軟體的使用者或購買者有價值的功能。它有三項重要要素，合稱「3 C’s」（Jeffries 2000）：

- Card：描述故事的媒介，例如索引卡或電子看板中的項目。
- Conversation：說明軟體會如何使用，可以書面記錄或口頭討論。
- Confirmation：驗收準則（見 4.5.2）。

最常用的格式是「身為［角色］，我想要［達成目標］，以便［該角色獲得的業務價值］」，後接驗收準則。

協作撰寫 User Story 時可用腦力激盪、心智圖等技術，透過整合業務、開發與測試三種觀點，對要交付的內容建立共同理解。

好的 User Story 應具備 INVEST：獨立、可協商、有價值、可估算、夠小、可測試。若利害關係人不知道如何測試，可能表示故事不夠清楚、沒有反映他們重視的事情，或只是他們需要測試上的協助（Wake 2003）。

</details>

### 4.5.2. Acceptance Criteria／驗收準則

**Key takeaway:** Well-defined acceptance criteria state what stakeholders will accept and can be written as scenarios or rules.

Acceptance criteria for a user story are the conditions that an implementation of the user story must meet to be accepted by stakeholders. From this perspective, acceptance criteria may be viewed as the test conditions that should be exercised by the tests. Acceptance criteria are usually a result of the Conversation (see section 4.5.1).

Acceptance criteria are used to:

- Define the scope of the user story
- Reach consensus among the stakeholders
- Describe both positive and negative scenarios
- Serve as a basis for the user story acceptance testing (see section 4.5.3)
- Allow accurate planning and estimation

There are several ways to write acceptance criteria for a user story. The two most common formats are:

- Scenario-oriented (e.g., Given/When/Then format used in BDD, see section 2.1.3)
- Rule-oriented (e.g., bullet point verification list, or tabulated form of input-output mapping)

Most acceptance criteria can be documented in one of these two formats. However, the team may use another, custom format, as long as the acceptance criteria are well-defined and unambiguous.

<details>
<summary>繁體中文對照</summary>

User Story 的驗收準則，是實作必須滿足才能獲得利害關係人接受的條件。從這個角度看，驗收準則可視為測試應涵蓋的測試條件，通常由 Conversation 產生（見 4.5.1）。

驗收準則用於：

- 定義 User Story 範圍。
- 讓利害關係人達成共識。
- 描述正向與負向情境。
- 作為 User Story 驗收測試的依據（見 4.5.3）。
- 讓團隊能準確規劃與估算。

可用多種方式撰寫。最常見的兩種格式是：

- 情境導向（Scenario-oriented）：例如 BDD 的 Given/When/Then（見 2.1.3）。
- 規則導向（Rule-oriented）：例如條列式驗證清單，或以表格對照輸入與輸出。

多數驗收準則可用其中一種格式記錄；只要定義明確且沒有歧義，團隊也可以採用自訂格式。

</details>

### 4.5.3. Acceptance Test-driven Development (ATDD)／驗收測試驅動開發

**Key takeaway:** In ATDD, collaborators clarify a story and derive stakeholder-readable acceptance tests before implementation.

ATDD is a test-first approach (see section 2.1.3). Test cases are created prior to implementing the user story. The test cases are created by team members with different perspectives, e.g., customers, developers, and testers (Adzic 2009). Test cases may be executed manually or automated.

The first step is a specification workshop where the user story and (if not yet defined) its acceptance criteria are analyzed, discussed, and written by the team members. Incompleteness, ambiguities, or defects in the user story are resolved during this process. The next step is to create the test cases. This can be done by the team as a whole or by the tester individually. The test cases are based on the acceptance criteria and can be seen as examples of how the software works. This will help the team implement the user story correctly.

Since examples and tests are the same, these terms are often used interchangeably. During the test design the test techniques described in sections 4.2, 4.3 and 4.4 may be applied.

Typically, the first test cases are positive, confirming the correct behavior without exceptions or error conditions, and comprising the sequence of activities executed if everything goes as expected. After the positive test cases are done, the team should perform negative testing. Finally, the team should cover non-functional quality characteristics (e.g., performance efficiency, usability). Test cases should be expressed in a way that is understandable for the stakeholders. Typically, test cases contain sentences in natural language involving the necessary preconditions (if any), the inputs, and the postconditions.

The test cases must cover all the characteristics of the user story and should not go beyond the story. However, the acceptance criteria may detail some of the issues described in the user story. In addition, no two test cases should describe the same characteristics of the user story.

When captured in a format supported by a test automation framework, the developers can automate the test cases by writing the supporting code as they implement the feature described by a user story. The acceptance tests then become executable requirements.

<details>
<summary>繁體中文對照</summary>

ATDD 是先寫測試的開發方法（見 2.1.3）。在實作 User Story 前，由具不同觀點的團隊成員，例如客戶、開發人員及測試人員，共同建立測試案例（Adzic 2009）。案例可以人工或自動執行。

首先舉行規格工作坊，由成員分析、討論及撰寫 User Story，並在尚未定義時一起撰寫驗收準則。過程中釐清故事的不完整、歧義或缺陷。接著由整個團隊或測試人員個別建立測試案例。案例依據驗收準則，也就是軟體應如何運作的範例，用以協助團隊正確實作故事。

範例與測試在此相同，兩個詞經常互用。設計時可採用 4.2、4.3 與 4.4 節的測試技術。

通常先寫正向案例，檢查沒有例外或錯誤時的正確行為及順序。完成後做負向測試，最後涵蓋非功能品質特性，如效能效率及易用性。案例應讓利害關係人看得懂，通常以自然語言表達必要的前置條件（如有）、輸入與後置條件。

案例必須涵蓋 User Story 的所有特性，不應超出其範圍；驗收準則可以細化故事描述的部分事項。此外，不應有兩個案例描述故事的相同特性。

若使用自動化測試框架支援的格式記錄案例，開發人員可在實作故事功能的同時，撰寫支援程式碼使案例自動化。這時驗收測試就成為可執行的需求。

</details>
