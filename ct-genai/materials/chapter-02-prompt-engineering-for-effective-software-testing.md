# 2 Prompt Engineering for Effective Software Testing

Source: [ISTQB official download](https://istqb.org/?download_id=6295&sdm_process_download=1) · [Local PDF](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf). Figures and original layout are available in the PDF.

[Back to syllabus contents](ISTQB_CT-GenAI_Syllabus_v1.1.md)

## Page 19

[View PDF page 19](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=19)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  2 Prompt Engineering for Effective Software Testing – 365
    minutes
Keywords
acceptance criteria, test script, test case, test condition, test data, test design, test report
Generative AI Specific Keywords

few-shot prompting, meta prompting, natural language processing, one-shot prompting, prompt, prompt
chaining, prompt engineering, system prompt, user prompt, zero-shot prompting

Learning Objectives and Hands-on Objectives for Chapter 2:

2.1 Effective Prompt Development
 GenAI-2.1.1                (K2)         Give examples of the structure of prompts used in generative AI for software
                                         testing
 HO-2.1.1                   (H0)         Observe several given prompts for software test tasks, identifying the
                                         components of role, context, instruction, input data, constraints and output
                                         format in each
 GenAI-2.1.2                (K2)         Differentiate core prompting techniques for software testing
 HO-2.1.2a                  (H0)         Observe demonstrations of prompt chaining, few-shot prompting, and meta
                                         prompting applied to software test tasks
 HO-2.1.2b                  (H1)         Identify which prompt engineering techniques are being used in given examples
 GenAI-2.1.3                (K2)         Distinguish between system prompts and user prompts


2.2 Applying Prompt Engineering Techniques to Software Test tasks
 GenAI-2.2.1                   (K3)         Apply generative AI to test analysis tasks
 HO-2.2.1a                    (H2)          Practice multimodal prompting to generate acceptance criteria for a user
                                            story based on a GUI wireframe
 HO-2.2.1b                    (H2)          Practice prompt chaining and human verification to progressively analyze a
                                            given user story and refine acceptance criteria
 GenAI-2.2.2                  (K3)          Apply generative AI to test design and test implementation tasks
 HO-2.2.2a                    (H2)          Practice functional test case generation from user stories with generative AI
                                            using prompt chaining, structured prompts and meta-prompting
 HO-2.2.2b                    (H2)          Use few-shot prompting technique to generate Gherkin style test conditions
                                            and test cases from user stories
 HO-2.2.2c                    (H2)          Use prompt chaining to prioritize test cases within a given test suite, taking
                                            into account their specific priorities and dependencies
 GenAI-2.2.3                  (K3)          Apply generative AI to automated regression testing




v1.1                                                           Page 19 of 71
                                                                                                                 27/04/2026
© International Software Testing Qualifications Board
```

## Page 20

[View PDF page 20](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=20)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)



 HO-2.2.3a                    (H2)          Practice few-shot prompting to create and manage keyword-driven test
                                            scripts
 HO-2.2.3b                    (H2)          Practice structured prompt engineering for test report analysis
 GenAI-2.2.4                  (K3)          Apply generative AI to test monitoring and control task
 HO-2.2.4                     (H0)          Observe test monitoring metrics prepared by generative AI from test data
 GenAI-2.2.5                  (K3)          Select and apply appropriate prompting techniques for a given context and
                                            test task
 HO-2.2.5                     (H1)          Select and apply context-appropriate prompting techniques for a given test
                                            task

2.3 Evaluate Generative AI Results and Refine Prompts for Software Test Tasks
 GenAI-2.3.1                  (K2)        Understand the metrics for evaluating the results of generative AI on test tasks
 HO-2.3.1                     (H0)        Observe how metrics can be used for evaluating the result of generative AI on
                                          a test task
 GenAI-2.3.2                  (K2)        Give examples of techniques for evaluating and iteratively refining prompts
 HO-2.3.2                     (H1)        Evaluate and optimize a prompt for a given test task




v1.1                                                          Page 20 of 71
                                                                                                                 27/04/2026
© International Software Testing Qualifications Board
```

## Page 21

[View PDF page 21](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=21)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




2.1 Effective Prompt Development
Effective prompt design improves the chance that GenAI tools perform software test tasks accurately and
efficiently and that testers obtain useful results from the LLMs. A structured prompt includes different
components (see section 2.1.1). Each of these components contributes to the clarity and precision of a
prompt that effectively communicates requirements and expectations to LLMs.
Various prompt engineering techniques enhance the effectiveness of prompts in software testing.
Techniques such as prompt chaining, few-shot prompting, and meta prompting help address complex
testing challenges (see section 2.1.2).
The combination of structured prompts (see section 2.1.1) with core prompting techniques is aimed at
achieving good results when querying an LLM for software testing tasks (see section 2.1.3).


                  2.1.1 Structure of Prompts for Generative AI in Software Testing
A structured prompt for software testing typically includes six components:
      •      Role: The role defines the perspective or persona that the GenAI model should take when
             generating a response. Specifying the role helps the LLM determine its responsibilities and adopt
             an appropriate tone or approach, such as acting as a tester, test manager, or test automation
             engineer.
      •      Context: Context provides the background information that the GenAI model needs to determine
             the test conditions. This includes details about the test object, the specific functionality to be
             tested, and any relevant contextual information.
      •      Instruction: Instructions are directives given to the GenAI that outline the specific task to be
             performed. Clear, imperative and concise instructions include a task description and any relevant
             requirements for the task.
      •      Input data: Input data includes any information needed to perform the task, such as user stories,
             acceptance criteria, screenshots, code, existing test cases or output examples. Providing detailed
             and structured input data helps the LLM to generate more accurate and context-aware results.
      •      Constraints: Constraints outline any restrictions or special considerations that the LLM should
             adhere to. Constraints help to specify how instructions should be applied to input data.
      •      Output format: Output specifications denote the expected format, structure or characteristics of
             the response. These indicators help shape the output of the LLM.
These components form the basic structure of the prompt. This structure should be combined with the
implementation of prompting techniques (see Section 2.1.2), depending on the task to be performed and
the LLM to be used.


  Hands-On Objective HO-2.1.1 (H0): Observe and analyze prompt components
  In a demonstration, several structured prompts are experimented with on an AI chatbot, each tailored to
  specific software testing tasks. These prompts follow a structured format consisting of six key
  components: role, context, instruction, input data, constraints, and output format. The demonstration


v1.1                                                    Page 21 of 71
                                                                                                     27/04/2026
© International Software Testing Qualifications Board
```

## Page 22

[View PDF page 22](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=22)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  aims to facilitate observation and analysis of these structured prompts, highlighting how each component
  contributes to providing accurate, relevant, and actionable insights to an LLM used for a software testing
  task.



                  2.1.2 Core Prompting Techniques for Software Testing
In recent years, many LLM prompting techniques have been proposed for different GenAI use cases
(Schulhoff 2024). Among these, three core prompting techniques are commonly used for test tasks with
GenAI in conjunction with the 6-component prompt structure described above (see section 2.1.1): prompt
chaining, few-shot prompting, and meta prompting.
      •      Prompt chaining involves breaking a task into a series of intermediate steps (multiple prompts).
             The result of each step is manually or automatically checked and refined before proceeding to the
             next step. This approach leads to greater accuracy as each response informs the next prompt.
             Prompt chaining is particularly useful in test processes where tasks are complicated and require
             decomposition into subtasks and systematic checking of intermediate LLM outputs. It also allows
             for dynamic interactions in test processes.
      •      Few-shot prompting involves providing the LLM with examples in the prompt. While zero-shot
             prompting (no example) relies on the model's pre-existing knowledge to generate a response,
             one-shot prompting provides one example to demonstrate the expected result for a given input.
             Few-shot prompts contain more than one example (a few) to further consolidate the desired
             response behavior of the model.
             This technique helps guide the model by providing a clear reference and ensuring that results are
             consistent and in line with expectations. Few-shot prompting is particularly effective for tasks
             where examples can illustrate the required behavior, allowing the model to generalize effectively
             and produce reliable results.
      •      Meta prompting leverages the AI's ability to generate or refine its own prompts. In an iterative
             cycle, the LLM can generate prompts that can be evaluated and refined by the tester. This
             approach optimizes prompt quality by taking advantage of the LLM’s knowledge about optimized
             prompts. Meta prompting is especially beneficial when efficiency and prompt optimization are
             critical, as it reduces the manual effort required to design effective prompts. Another advantage of
             meta prompting is that if the tester is unsure how to craft an effective prompt, they can collaborate
             with the LLM to co-create it. This reflects a form of pairing with the GenAI tool where the tester
             and the AI work together interactively to achieve a shared goal. This concept of pairing highlights
             a new way of collaborating with AI tools, enhancing both productivity and learning not only in
             prompt engineering, but also in pair programming and pair testing.
These prompting techniques can be used effectively in combination to improve LLM outcomes (see
section 2.2.5).




v1.1                                                    Page 22 of 71
                                                                                                      27/04/2026
© International Software Testing Qualifications Board
```

## Page 23

[View PDF page 23](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=23)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  Hands-On Objective HO-2.1.2a (H0): Observing and discussing prompt chaining, few-shot
  prompting, and meta prompting in software test tasks
  Participants will experience with prompt chaining, few-shot prompting, and meta prompting on an AI
  chatbot, each applied to specific software test tasks. The demonstration aims to explore and discuss
  these prompting techniques in the context of software testing, emphasizing how each technique
  contributes to the accuracy and completeness of LLM outputs.


  Hands-On Objective HO-2.1.2b (H1): Identifying prompt engineering techniques in given
  examples
  Participants will read a set of prompt examples related to software testing to identify the core prompting
  techniques applied. The focus is on recognizing techniques such as prompt chaining, one-shot
  prompting, and meta-prompting, while highlighting their distinct features and practical applications.
  This activity aims to deepen participants' understanding of how different prompting techniques enhance
  the effective use of GenAI in software testing.



                  2.1.3 System Prompt and User Prompt
System prompts and user prompts serve different purposes in interactions with LLMs, each playing a
distinct role in shaping the conversation. The system prompt is typically defined by the developer or
tester, to guide the overall behavior of the LLM, and is not visible or editable by the chatbot’s user in most
interfaces.
A system prompt acts as a predefined command set that defines the LLM's behavior, personality, and
operational parameters. Operational parameters determine how the LLM responds — for example, using
a formal tone, keeping answers concise, respecting domain-specific rules or avoiding certain behavior.
The system prompt sets the rules for the entire conversation. It may contain parts of a structured prompt
such as the role, context and constraints.
The system prompt stays constant throughout the interaction session and establishes the fundamental
framework for how the LLM should respond. For example, a system prompt might say: "You are a
professional software testing assistant. Always respond clearly, use formal language, and focus on
ISTQB-aligned practices. Avoid speculation and cite testing principles when relevant."
The user prompt, on the other hand, represents the actual input or question from the chatbot’s user. It
changes with each interaction and can include specific instructions, questions, or tasks that the chatbot’s
user wants the LLM to address. Unlike the system prompt, user prompts are directly visible and form the
immediate context for each response.
For example, a user prompt might be: “List the key differences between black-box and white-box testing
with examples.”
Typical usage involves setting the system prompt once at the start of the conversation, then sending
successive user prompts for each interaction. The LLM generates responses by considering both the
unchanging system prompt and the current user prompt together. For effective implementation, system
prompts should be clear and specific about the LLM's role and possible constraints. It may also contain
context and general instructions, e.g. regarding the expected output.


v1.1                                                    Page 23 of 71
                                                                                                  27/04/2026
© International Software Testing Qualifications Board
```

## Page 24

[View PDF page 24](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=24)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)



User prompts must be focused and well-structured, including explicit instructions as well as additional
relevant context and output format instructions.


2.2 Applying Prompt Engineering Techniques to Software Test Tasks
Applying prompt engineering techniques to software testing enables GenAI to support test tasks such as
test analysis, test design, test automation, test case prioritization, defect detection, coverage analysis, and
test monitoring and test control. By using and combining techniques such as prompt chaining, few-shot
prompting, and meta prompting, teams can tailor AI prompts to the specific test objectives, making outputs
more precise, relevant, and effective. High-quality input is crucial for meaningful GenAI results.


                  2.2.1 Test Analysis with Generative AI
GenAI can support test analysis tasks by generating and prioritizing test conditions, identifying defects in
the test basis and providing coverage analysis. The input data includes requirements, user stories,
technical specifications, GUI wireframes and other relevant information. The output consists of typical test
analysis work products, such as prioritized test conditions (e.g., acceptance criteria).
Here are some typical test analysis tasks that can be supported by GenAI:
      •      Identify potential defects in the test basis: GenAI can help analyze the test basis for
             inconsistencies, ambiguities, or incomplete information that could lead to defects. By comparing
             similar requirement patterns or applying knowledge from previous defect reports, the LLM can
             flag potential anomalies and suggest improvements.
      •      Generating test conditions based on the test basis, for example on requirements/user stories:
             LLMs can analyze requirements and user stories to generate test conditions. Using natural
             language processing, they can interpret the meaning of requirements and break them down into
             measurable, testable statements. This can help translate requirements into specific test
             conditions.
      •      Prioritize test conditions based on risk level: With information on the risk likelihood and risk
             impact of failure for each test condition, an LLM can help prioritize test effort. By considering
             aspects such as regulatory compliance, user-facing features (e.g., login functionality or payment
             processing), and historical defect data, the LLM can recommend priority levels.
      •      Support coverage analysis: By mapping requirements and user stories to test conditions, an
             LLM can perform coverage analysis to determine whether all aspects of the test basis are
             covered. This is particularly useful for projects with complex requirements, where gaps in
             coverage can lead to escaped defects.
      •      Suggest test techniques: GenAI can suggest relevant test techniques (e.g., boundary value
             analysis, equivalence partitioning) based on the type of requirement or user story being tested.
             This can help testers apply the most effective test techniques for specific test conditions.
The quality and relevance of inputs provided to the LLM in relation to the task to be completed directly
impact the accuracy and precision of the output generated by the LLM.




v1.1                                                    Page 24 of 71
                                                                                                    27/04/2026
© International Software Testing Qualifications Board
```

## Page 25

[View PDF page 25](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=25)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  Hands-On Objective 2.2.1a (H2): Practice creating structured multimodal prompts to generate
  acceptance criteria for a user story based on a GUI wireframe
  This is an exercise to practice writing structured prompts using multimodal input (text and image). The
  goal is to generate high quality (i.e. well-formed, clear and complete) acceptance criteria from a user
  story and a GUI wireframe. Other text elements can be added to provide context, such as constraints on
  input fields or business rules to be applied to data processing.
  The results obtained from the LLM are compared to assess the impact of different formulations of the
  structured prompt (role, context, instruction, textual and image input data, constraints, and output format)
  for a test analysis task.
  This exercise provides practical experience in the importance of prompt structuring, the contribution of
  precise instructions, and the importance of both textual and image contextual data in obtaining accurate
  and relevant results from the LLM.


  Hands-On Objective 2.2.1b (H2): Practice prompt chaining and human verification to
  progressively analyze a given user story and refine acceptance criteria
  This is an exercise to practice prompt chaining to analyze a given user story and refine acceptance
  criteria, first by identifying ambiguities, then by evaluating testability, and finally by evaluating
  completeness. This exercise encourages a step-by-step approach, refining the analysis at each step to
  ensure that the acceptance criteria are well-formed and actionable to achieve the test objectives. At each
  step, the results provided by the LLM are manually verified and corrected, if necessary, either by
  adjusting the output or through a prompt chaining process with the LLM. In this way, the next stage uses
  a clean result from the previous stage to address another aspect of improving the acceptance criteria.
  This exercise provides practical experience of the benefits of breaking down a complex task into
  subtasks, with human verification of the results of each stage.



                  2.2.2 Test Design and Test Implementation with Generative AI
As described in [ISTQB_CTFL_SYL], test design involves the elaboration and refinement of test
conditions, which are then translated into test cases and other testware. Test implementation entails the
creation or acquisition of the necessary testware to perform the tests.
Both manual tests and automated test scripts can be created, prioritized, and arranged within a test
execution schedule with the support of GenAI. GenAI can significantly support this large group of test
activities by assisting in the creation and evaluation of various testware, including test cases, test data,
test scripts, and test environments.
Here are some typical test design and test implementation tasks that can be supported by GenAI:
      •      Test case generation: Natural language processing enables GenAI to create draft test cases
             based on functional and non-functional requirements. When prompted with suitable information,
             an LLM can suggest test preconditions and inputs, expected results, and coverage criteria,
             producing test cases that meet different test objectives, from basic functional verification to
             complex end-to-end testing.


v1.1                                                    Page 25 of 71
                                                                                                   27/04/2026
© International Software Testing Qualifications Board
```

## Page 26

[View PDF page 26](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=26)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




      •      Test data synthesis: GenAI can create representative, data privacy-preserving synthetic test
             data that resembles production data, covering extreme situations and varied test conditions. This
             synthetic test data can be used for functional and non-functional testing. AI-generated test data
             can be tailored to application requirements, simulating realistic scenarios without exposing
             sensitive information.
      •      Automated test script generation: GenAI can generate manual test procedures and automated
             test scripts from structured test cases, interpreting test steps and translating them into code
             compatible with various test automation frameworks. These test scripts can be updated or
             extended based on new requirements.
      •      Test execution scheduling and prioritization: GenAI can analyze test cases and their
             interdependencies, optimizing test execution schedules based on priority, associated risks,
             resource availability and test objectives.


  Hands-On Objective 2.2.2a (H2): Practice functional test case generation from user stories with
  AI using prompt chaining, structured prompts and meta prompting
  This exercise focuses on developing functional test cases from user stories with GenAI, using prompt
  chaining, structured prompts, and meta prompting techniques to ensure thorough coverage. The first
  step is to create a prompt that instructs the AI to generate functional test cases based on given
  acceptance criteria following a specific output format. A second step is to verify the completeness of the
  generated test cases. Here, the prompt verifies that each acceptance criterion is covered by having the
  AI generate a table summarizing the coverage. Finally, a third step is to create a meta-prompt to aid in
  the creation of end-to-end test procedures. This meta-prompt helps refine the prompt to generate
  comprehensive end-to-end tests, encouraging iterative improvements to maximize effectiveness.
  This exercise enhances the understanding of using LLMs for test case generation, coverage validation,
  and end-to-end testing.


  Hands-On Objective 2.2.2b (H2): Use few-shot prompting technique to generate Gherkin style test
  conditions and test cases from user stories
  This exercise is about using few-shot prompting to generate Gherkin style test cases from given user
  stories. Starting with a review of predefined examples and Gherkin syntax, step 1 is to select n examples
  to include in the prompt, each with a user story, test conditions, and expected given-when-then style test
  cases to model the expected result. This prompt is then applied to a new user story, generating Gherkin
  scenarios that reflect the original test conditions. If the results are inaccurate, the prompt or examples
  should be refined.
  This exercise helps to gain experience in applying few-shot prompting techniques to realistic test design
  and test implementation tasks.


  Hands-On Objective 2.2.2c (H2): Use prompt chaining to prioritize test cases within a given test
  suite, taking into account their specific priorities and dependencies




v1.1                                                    Page 26 of 71
                                                                                                   27/04/2026
© International Software Testing Qualifications Board
```

## Page 27

[View PDF page 27](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=27)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  This exercise focuses on using GenAI to improve test case prioritization within a given test suite with
  associated risk analysis and dependencies between test cases. The session begins with a brief overview
  of different test approaches, such as risk-based, coverage-based, and requirements-based, and a review
  of the given test suite. Participants will then engage in creating prompts to generate actionable
  prioritization plans for various test prioritization strategies. The results of the LLM based on the prompt
  and the given input data should be manually verified to detect any errors in the LLM’s reasoning.
  The goal of this exercise is to experiment with GenAI on test tasks that require multi-criteria reasoning
  capabilities (here, the different risks and dependencies to be considered for test case prioritization).



                  2.2.3 Automated Regression Testing with Generative AI
As each new iteration or release is completed, the number of regression test cases to be run often
increases, making them ideal candidates for automation, particularly in Continuous Integration /
Continuous Delivery (CI/CD) pipelines due to the high frequency of test execution. GenAI can streamline
this process by assisting in the creation, maintenance, and optimization of automated regression test
suites. By dynamically adapting to codebase changes and performing impact analysis, GenAI can identify
which areas of the software are most likely to be affected by recent modifications, focusing regression
test efforts where they are most needed.
Here are some typical automated regression testing and test reporting activities that can be supported by
GenAI prompting:
      •      Automated test script implementation with keyword-driven automation: LLMs can be used
             to implement test scripts based on keyword-driven test automation frameworks, where pre-
             defined keywords represent common test steps. GenAI can map these keywords to specific test
             cases, generate test scripts and assist testers and test automation engineers in their work.
      •      Impact analysis and test optimization: GenAI can be used to analyze code changes in order to
             identify high-risk areas, thereby enabling targeted regression testing where it is most needed.
      •      Self-healing and adaptive tests: GenAI can be used to automatically adjust test scripts to
             handle minor UI or API changes, preventing unnecessary failures from small modifications and
             ensuring that test suites remain stable over time.
      •      Automated test reporting and insights: GenAI enables the generation of detailed, timely
             available test reports with success metrics, failures, and key insights, providing stakeholders with
             dashboards that highlight testing trends and offer predictive insights on potential failure points.
      •      Enhanced defect reporting and root cause analysis: GenAI can facilitate the automatic
             compilation of comprehensive defect reports with test logs, screenshots, and test environment
             data.
These activities can be applied to a variety of regression tests, including functional and non-functional
regression tests. However, the testers must be aware that GenAI can make mistakes. The generated
output must therefore be carefully checked, depending on the associated risk (see chapter 3).
Furthermore, GenAI can assist end-to-end GUI and API-based automated regression tests, each with its
distinctive challenges and solutions. GUI tests frequently become unstable due to recurrent changes to
the user interface. GenAI can automatically adapt test scripts to handle changes like dynamic locators


v1.1                                                    Page 27 of 71
                                                                                                      27/04/2026
© International Software Testing Qualifications Board
```

## Page 28

[View PDF page 28](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=28)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)



and modified interactions, reducing the need for manual intervention. API regression tests face
challenges such as changing request/response formats, endpoints, and authentication. GenAI can adapt
test scripts automatically to evolving API specifications and generate diverse test data, maintaining
comprehensive coverage and reducing the need for manual updates.


  Hands-On Objective 2.2.3a (H2): Practice few-shot prompting to create and manage keyword-
  driven test scripts
  This exercise focuses on developing and automating test scripts for a given web application using a GUI
  test automation framework. The exercise is structured into two main sections: test automation and test
  script debugging. The first part of the exercise provides guidance on creating documentation for a
  keyword library, generating initial test scripts, having AI validate these test scripts, and expanding the
  coverage with additional test scripts. The second part places an emphasis on debugging support, using
  system prompts to create an AI assistant that can check and correct test scripts.
  This exercise combines traditional test automation with AI-assisted validation, demonstrating how few-
  shot prompting can be effectively used to create, maintain, and debug keyword-driven test scripts.


  Hands-On Objective 2.2.3b (H2): Practice writing structured prompts for test report analysis in
  the context of regression testing
  This exercise illustrates a methodical approach to analyzing regression test reports, utilizing structured
  prompts. The process begins with an analysis of the provided test results and a comparison with the test
  specification. It then progresses to the clustering of similar defects, the maintenance of a known
  anomalies list, and a cross-checking of findings. Each step is linked to the next one in a single LLM
  conversation.
  The step-by-step approach demonstrates how structured prompts can be used to transform regression
  test results and test logs into actionable insights, thereby supporting effective test report analysis in the
  context of regression testing.



                  2.2.4 Test Monitoring and Test Control with Generative AI
Test monitoring tasks require the retrieval of large quantities of (sometimes unstructured) data, which are
often already available in test management tools that GenAI can help analyze and synthesize.
GenAI facilitates a number of test monitoring and test control tasks, including:
      •      Test monitoring and metrics analysis: GenAI can facilitate the automation of test monitoring,
             as well as the analysis of trends to predict potential risks and alert teams of any deviations from
             the plan. This enables teams to remain informed and take action to maintain quality standards.
      •      Test control: GenAI can assist with test control by providing insights for reprioritizing tests,
             adjusting test schedules, and reallocating resources as needed. This promotes that testing
             remains flexible and focused on high-priority areas.




v1.1                                                    Page 28 of 71
                                                                                                       27/04/2026
© International Software Testing Qualifications Board
```

## Page 29

[View PDF page 29](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=29)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




      •      Test completion insights and continuous learning: GenAI can assist by generating test
             completion reports, highlighting successes and lessons learned. This allows teams to refine test
             strategies and improve future test processes.
      •      Enhanced test metrics visualization and reporting: GenAI can assist in the creation of
             dynamic dashboards and natural language summaries, ensuring that all stakeholders have
             access to the relevant metrics. This assistance provides the information needed to make quick
             decisions and gives a clear view of test progress.


  Hands-On Objective 2.2.4 (H0): Observe Test Monitoring Metrics Prepared by AI from Test Data
  This demonstration illustrates how GenAI can assist test teams by transforming test data into actionable
  test monitoring metrics, thereby facilitating informed decision-making. Starting from test data extracted
  from test tools, an LLM processes it to generate key metrics like test progress, defect trends, or coverage,
  highlighting potential risks. These AI-generated metrics may then be displayed on a dashboard and
  summarized in natural language for easy understanding by all stakeholders.
  This demonstration illustrates how GenAI turns test data into practical insights, helping test teams
  monitor test progress, manage quality, and adapt quickly to changes.



                  2.2.5 Choosing Prompting Techniques for Software Testing
The following table shows the suitability of the three prompting techniques mentioned in section 2.1.2
according to the characteristics of the test task.
  Prompting
                                 Recommended Use Case            Key Features & Applications
  Technique
                                 Complex tasks requiring         Breaks tasks into smaller steps, useful for test
  Prompt chaining                precision with human            analysis, test design and test automation, where each
                                 verification at each step       test step is checked for functional correctness.
                                                                 Provides examples to GenAI for repetitive generation
                                 Repetitive or
  Few-shot                                                       with a specific pattern, for example in Gherkin style
                                 specific/constrained output
  prompting                                                      test case (e.g., scenario-based), keyword-driven
                                 format tasks
                                                                 testing or test reporting with a specific output format.
                                                                 General description of the objective and the task to be
                                 Flexible, dynamic tasks,
                                                                 performed, which guides the LLM in the creation of the
  Meta prompting                 useful for crafting prompts
                                                                 prompt. Useful for all kinds of complex tasks such as
                                 for new tasks
                                                                 test report analysis and anomaly detection.


It is even possible to use multiple techniques for a single use case. For example, meta prompting can be
used to create an initial prompt. This generated prompt may contain examples that must be adapted and
can be enhanced (few-shot prompting). Finally, it can be useful to divide the task into smaller subtasks to
enable validation of the intermediate steps (prompt chaining).



v1.1                                                         Page 29 of 71
                                                                                                              27/04/2026
© International Software Testing Qualifications Board
```

## Page 30

[View PDF page 30](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=30)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  Hands-On Objective 2.2.5 (H1): Selecting Context-Appropriate Prompting Techniques for Given
  Test Tasks
  This exercise focuses on selecting appropriate prompting techniques for different test tasks. Participants
  are given several test tasks with different challenges. For each test task, participants should evaluate the
  nature of the task - whether it requires precision or repetitive structure - and suggest the prompting
  technique(s) that best fits the context and meets the specific needs of the task. The choices are
  discussed in the group.
  This exercise is designed to deepen understanding of how different prompting techniques can be used
  effectively in practical test efforts.




v1.1                                                    Page 30 of 71
                                                                                                   27/04/2026
© International Software Testing Qualifications Board
```

## Page 31

[View PDF page 31](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=31)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




2.3 Evaluate Generative AI Results and Refine Prompts for Software Test
    tasks
Evaluating the performance of GenAI in software testing requires a clear set of metrics to assess the
quality, relevance, and effectiveness of the generated outputs (Li 2024). These metrics, whether general
or task-specific, help optimize LLM prompting.


                  2.3.1 Metrics for Evaluating the Results of Generative AI on Test tasks
Several metrics can be used to evaluate the quality and efficiency of GenAI results on a test task:
  Metric                         Description                              Example
  Accuracy                       Measures the overall correctness of      The degree to which the generated test
                                 the generated output against             cases cover all specified requirements.
                                 expert-written test cases,
                                 requirements, or other standards.
  Precision                      Evaluates the correctness of the         The degree to which the generated test
                                 generated output with respect to a       cases correctly identify anomalies.
                                 specific objective.
  Recall                         Measures the ability of a model to       The degree to which generated test cases
                                 identify all relevant instances within   cover valid and invalid equivalence partition
                                 a dataset.                               of a data class.
  Relevance and                  Determines whether the generated         The degree to which the generated test
  Contextual Fit                 output is applicable and appropriate     cases are consistent with the test basis and
                                 for a given context.                     integrate the domain-specific requirements.
  Diversity                      Enables a wide range of inputs and       The degree to which the generated test
                                 scenarios are covered, avoiding          cases cover various user behaviors and to
                                 repetition.                              which they explore edge cases.
  Execution                      Measures the proportion of               Determining how many of the generated test
  Success Rate                   generated test artefacts that can be     scripts can be executed without syntax errors
                                 executed successfully as is in the       or output format issues in a test environment.
                                 test environment.
  Time Efficiency                Evaluates the time saved compared        Time required by the AI to generate test
                                 to manual test efforts.                  cases versus the time a human would take to
                                                                          manually create equivalent tests.


In addition to these general metrics, task-specific metrics can be tailored to evaluate how well the GenAI
supports specific test activities.
To evaluate these metrics effectively, testers may perform manual reviews or automate them e.g. by
comparing the LLM output against a predefined reference. Given the non-deterministic nature of GenAI,
the metrics must be based on statistically relevant data.


v1.1                                                        Page 31 of 71
                                                                                                              27/04/2026
© International Software Testing Qualifications Board
```

## Page 32

[View PDF page 32](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=32)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  Hands-On Objective 2.3.1 (H0): Observe how metrics can be used for evaluating the result of
  generative AI on a test task
  During a demonstration on a given test task, task-adapted metrics for evaluating GenAI results are
  shown, as well as their concrete application to the results obtained with an LLM on that test task.
  This demonstration illustrates the importance of evaluation metrics in providing confidence in the results
  of generative AI for software testing.



                  2.3.2 Techniques for Evaluating and Iteratively Refining Prompts
Building on the metrics presented above, specific techniques for prompt evaluation and refinement are
used to improve AI results:
      •      Iterative prompt modification: Start with a base prompt and iteratively modify it based on actual
             results, gradually adding more context or adjusting wording (e.g., regarding terminology) to
             improve specificity and relevance.
      •      A/B testing of prompts: Create multiple versions of prompts and evaluate which version
             produces better results based on predefined metrics. This approach helps determine which
             prompt phrasing or prompt structure produces the most accurate and relevant results.
      •      Output analysis: Examine AI-generated output for inaccuracies or inconsistencies, e.g. with
             respect to test basis. Understanding the types of errors and inconsistencies can help refine
             prompts to avoid similar defects in future iterations.
      •      Integrate user feedback: Gather input from testers about the usefulness and clarity of generated
             output, e.g. regarding the level of detail of generated tests. Analyze their insights and use them to
             refine prompts to better meet real-world testing needs.
      •      Adjust prompt length and specificity: Experiment with different prompt lengths and levels of
             detail. Sometimes adding more context can improve the quality of the response. In other cases
             shorter prompts may yield better generalization.
By using these techniques, test teams can organize prompt evaluation and optimization sessions to
ensure continuous improvement of GenAI prompts. Sharing practices across the test team or test
organization not only helps standardize prompt techniques and maintain consistent quality but also
promotes a culture of learning and iterative improvement. This collaborative approach contributes to the
evolution of GenAI test methodologies by enabling test teams to build on collective insights, avoid
repeated errors, and refine their use of GenAI tools more effectively over time, e.g. by sharing prompt
libraries.


  Hands-On Objective 2.3.2 (H1): Evaluate and optimize a prompt for a given test task
  This exercise focuses on applying prompt optimization techniques to a given test task. Participants will
  start with an initial prompt and iteratively refine it to improve the AI-generated results. They will use
  techniques such as A/B testing and human verification to evaluate and improve the quality of the prompts.


v1.1                                                    Page 32 of 71
                                                                                                      27/04/2026
© International Software Testing Qualifications Board
```

## Page 33

[View PDF page 33](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=33)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  The goal is for participants to experience how iterative refinement leads to more effective and
  contextually relevant test case generation.
  By the end of the exercise, participants will have performed several iterations of prompt refinement and
  evaluated each iteration using the metrics discussed to improve AI output quality.




v1.1                                                    Page 33 of 71
                                                                                               27/04/2026
© International Software Testing Qualifications Board
```
