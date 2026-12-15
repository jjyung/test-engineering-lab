# 4 LLM-Powered Test Infrastructure for Software Testing

Source: [ISTQB official download](https://istqb.org/?download_id=6295&sdm_process_download=1) · [Local PDF](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf). Figures and original layout are available in the PDF.

[Back to syllabus contents](ISTQB_CT-GenAI_Syllabus_v1.1.md)

## Page 43

[View PDF page 43](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=43)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  4 LLM-Powered Test Infrastructure for Software Testing –
    110 minutes
Keywords
test infrastructure
Generative AI Specific Keywords

fine-tuning, LLM-powered agent, Large Language Model Operations, retrieval-augmented generation,
vector database

Learning Objectives and Hands-on Objectives for Chapter 4:

4.1 Architectural Approaches for LLM-Powered Test Infrastructure
 GenAI-4.1.1      (K2) Explain key architectural components and concepts of LLM-powered test
                       infrastructure
 GenAI-4.1.2      (K2) Summarize Retrieval-Augmented Generation
 HO-4.1.2         (H1) Experiment with Retrieval-Augmented Generation for a given test task
 GenAI-4.1.3      (K2) Explain the role and application of LLM-powered agents in automating test
                       processes
 HO-4.1.3         (H0) Observe how an LLM-powered agent assists in automating a repetitive test
                       task



4.2 Fine-Tuning and LLMOps: Operationalizing Generative AI for Software Testing
 GenAI-4.2.1     (K2) Explain the fine-tuning of language models for specific test tasks
 HO-4.2.1        (H0) Observe an example of a fine-tuning process for a given test task and
                      language model
 GenAI-4.2.2     (K2) Explain LLMOps and its role in deploying and managing LLMs for test tasks




v1.1                                                    Page 43 of 71
                                                                                         27/04/2026
© International Software Testing Qualifications Board
```

## Page 44

[View PDF page 44](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=44)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




4.1 Architectural Approaches for LLM-Powered Test Infrastructure
AI chatbots and LLM-powered test tools are two types of test infrastructures using LLMs. (see section
1.2.2).
Beyond the basic architecture of an LLM-powered test infrastructure (see section 4.1.1), Retrieval-
Augmented Generation (see section 4.1.2) and LLM-powered agent architectures (see section 4.1.3)
extend the functionality and usefulness of using LLMs in software testing.


                  4.1.1 Key Architectural Components and Concepts of LLM-Powered Test
                        Infrastructure
An LLM-powered test infrastructure refers to a system that integrates an LLM into the test process to
enhance automation, reasoning, and decision-making. Unlike a traditional AI chatbot, which primarily
focuses on conversational interactions, an LLM-powered test tool is designed to support software testing
by processing test-related queries, analyzing requirements, generating test cases, and evaluating
outputs.
The typical architecture of an LLM-powered test infrastructure follows a multi-component design that
facilitates secure and efficient interaction with the LLM. The architecture consists of front-end and back-
end components, along with external data sources and an integrated LLM:
      •      The front-end serves as the user interface where testers interact with the system by inputting
             queries or commands.
      •      The back-end processes user input and manages critical functions such as authentication, data
             retrieval, prompt preparation, and interaction with the LLM.
      •      The LLM, which may be hosted as a third-party service (accessed via API) or a custom in-house
             model, generates responses based on structured prompts.
This architecture goes beyond a traditional client-server model by incorporating intelligent processing
components, such as LLMs and multi-source back ends:
      1. The LLM is not just a server but a smart processing component that interprets and reasons based
         on testware.
      2. Unlike rule-based chatbots that follow scripted responses, an LLM-powered test infrastructure
         generates test insights dynamically from context—such as requirements, code, or test results.
      3. The back end integrates multiple data sources, such as:
                    o      Relational databases (for structured data used in testing, such as test cases).
                    o      Vector databases (for semantic retrieval of related content using embeddings; see
                           section 4.1.2).
      4. The back end enhances the LLM’s raw output through post-processing, ensuring its responses
         align with the test conditions of the test process before presenting them to the front-end.




v1.1                                                     Page 44 of 71
                                                                                                             27/04/2026
© International Software Testing Qualifications Board
```

## Page 45

[View PDF page 45](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=45)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




                  4.1.2 Retrieval-Augmented Generation
Retrieval-Augmented Generation (RAG) enhances LLMs by incorporating additional data sources into
their response generation process (Zhao 2024), thereby increasing the relevance and accuracy of their
outputs.
RAG combines retrieval systems with language models to generate context-aware responses. During
preprocessing, large documents are broken into smaller chunks (e.g., 256-512 tokens) to ensure focused
retrieval and compatibility with the model context window. Each chunk is cleaned, processed, and
encoded into a high-dimensional vector (embedding) using pre-trained models. These embeddings, which
can be stored in vector databases, enable efficient similarity-based retrieval at runtime (inference). A user
query is encoded, relevant chunks are retrieved based on semantic similarity, and these chunks are used
as context for the language model to generate a grounded response.
A relevant response is essentially an output generated by the language model that is deeply rooted in
relevant, accurate, and contextually appropriate information gathered during the retrieval process. It
promotes that the response is not only based on the model's pre-existing training but also enriched with
precise data pertinent to the prompt. This synergy between retrieval and generation enhances the
accuracy and relevance of the responses, making them more reliable and informative for the user.
In the user prompt processing phase, a RAG system works through a two-step process:
      1. Retrieval: Given a user query, the system retrieves relevant information from the previously
         created vector databases. This retrieval is typically based on semantic similarity between the
         embeddings of the prompt and those of the chunks.
      2. Generation: The retrieved information is then fed to the LLM, which generates a response that
         combines its existing knowledge with the newly acquired data, resulting in more accurate and
         contextually appropriate output.
RAG in software testing enables LLM-powered test infrastructure to access the company's enterprise
data sources such as databases, documentation, and repositories to retrieve contextual information in
real time, ensuring that test tasks such as test analysis or test design are aligned with the latest
specifications, requirements, and existing test data.


  Hands-On Objective 4.1.2 (H1): Experiment with Retrieval-Augmented Generation for a given test
  task
  This hands-on exercise focuses on the application of RAG techniques for a given test task. Participants
  will experiment with a RAG system by incorporating documents and observe how it generates more or
  less accurate answers based on complex information. Participants will compare the output of the LLM
  with and without RAG on the given test task. This exercise aims to identify the strengths and limitations
  of the RAG system in handling different types of test tasks.
  By examining the retrieved data and generated results, participants will gain insight into the role of RAG
  in enhancing LLM-powered test processes.




v1.1                                                    Page 45 of 71
                                                                                                 27/04/2026
© International Software Testing Qualifications Board
```

## Page 46

[View PDF page 46](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=46)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




                  4.1.3 The Role of LLM-Powered Agents in Automating Test processes
LLM-powered agents (Wang 2024) are specialized GenAI applications powered by LLMs and designed
for semi-autonomous or autonomous processing of defined tasks. At their core, these agents rely on
LLMs for natural language understanding and generation, complemented by the possibility to process
instructions, retrieve context, and take intelligent actions.
Unlike traditional AI chatbots that focus solely on question-response interactions, LLM-powered agents
can perform tasks or "act" by invoking a predefined set of functions, commonly referred to as "tools." This
capability allows them to interact with and manipulate external systems, making them highly versatile in
task execution. LLM-powered agents’ degree of autonomy can vary:
      •      Autonomous agents operate independently, performing tasks with minimal human intervention
             using predefined rules, reinforcement learning, and adaptive feedback loops.
      •      Semi-autonomous agents perform tasks with periodic human oversight to ensure that the output
             meets user-defined goals.
Multi-agent architectures involve a collaborative system where several agents, each with specialized
roles, communicate and coordinate to solve complex problems more efficiently than a single agent. This
coordinated effort among multiple AI agents is known as "orchestration" where LLM-powered agents can
automate test tasks by emulating human reasoning and decision making.
In modern testing tools, LLM-powered agents are often exposed to users through AI assistants integrated
into the testing workflow. These assistants can automate test activities across the entire test lifecycle by
transforming user stories or requirements into test artefacts. This includes performing test analysis, test
design, test implementation, test execution, and test reporting in a semi-autonomous manner. This
enables a continuous, end-to-end automation workflow that reduces manual effort and shortens feedback
cycles, while shifting test automation from script-based execution to goal-driven, agent-based test
automation.
However, these agents suffer from the same problems of possible hallucinations, reasoning errors, and
biases observed when using LLMs (see Section 3.1). These agents can produce incorrect or misleading
results, which can weaken the reliability of automated test processes. These risks can be mitigated by
implementing automated verification procedures for the agents’ results or using semi-autonomous agents
for critical tasks.


  Hands-On Objective 4.1.3 (H0): Observe how an LLM-powered agent assists in automating a
  repetitive test task
  The demonstration focuses on a test task performed by an LLM-powered agent. The input data passed
  to the agent, its behavior, and the results of its actions will be demonstrated to illustrate the various
  aspects of integrating agent-based solutions into a test process.
  This demonstration shows a concrete example of an LLM-powered agent in the context of a test task.




v1.1                                                    Page 46 of 71
                                                                                                 27/04/2026
© International Software Testing Qualifications Board
```

## Page 47

[View PDF page 47](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=47)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




4.2 Fine-Tuning and LLMOps: Operationalizing Generative AI for Software
    Testing
Two key practices for operationalizing LLM-powered test infrastructure for testing include fine-tuning
LLMs and managing the operational pipeline through LLMOps (Mailach 2024).


                  4.2.1 Fine-Tuning LLMs for Test tasks
Fine-tuning adapts a pre-trained Language Model (LM), such as an LLM or a Small Language Model
(SLM, see section 1.1.2), to perform specific tasks or tailor it to particular domains (Parthasarathy 2024).
This involves further training the model on a targeted dataset, allowing it to learn domain-specific
knowledge and nuances. By fine-tuning, the model's performance is enhanced for specialized
applications, making it more accurate and relevant to the intended use case.
In practice, fine-tuning is suitable for equipping generic LLMs with specialized reasoning abilities relevant
to a specific domain or to adopt a vocabulary unique to that field. Fine-tuning can also be applied to
smaller models, known as SLMs which are less resource intensive. By fine-tuning an SLM, one can
achieve higher performance levels for specific tasks without the same computational overhead required
for LLMs. This comparison highlights the flexibility and efficiency in using both LLMs and SLMs based on
the specific requirements of the task.
For example, in software testing, fine-tuning can enable an LLM or SLM to generate test cases from user
stories in an output format specific to the organization's context. By training the model on the
organization's user stories and corresponding test cases, the model aligns with the organization's specific
test process and terminology.
Fine-tuning a GenAI model for software testing presents several challenges:
      •      Avoid biased or inaccurate results by ensuring the use of high-quality, task-specific training
             datasets.
      •      Mitigating overfitting (model becomes too specialized to the training data, negatively impacting its
             performance on new, unseen data) to maintain generalization across different scenarios.
      •      Addressing opacity (lack of transparency in how an LLM makes its decisions or produces its
             outputs) in the model's reasoning, which complicates debugging and validation
      •      Managing the significant computational resources required for the fine-tuning process (for LLMs).


  Hands-On Objective 4.2.1 (H0): Observe an example fine-tuning process for a given test task and
  LLM/SLM
  This demonstration shows the various steps involved in fine-tuning an LLM for a given test task. It starts
  with selecting an appropriate LLM or SLM. Next, a data set is presented that is tailored to the given test
  task. Then an exemplary solution for the fine-tune process is shown (e.g. a machine learning framework).
  Finally, a prompt is sent to the fine-tuned model, and the quality of the generated output is discussed.
  This demonstration of the LLM/SLM fine-tuning process for a test task shows several key aspects of this
  process and addresses in particular the quality of training data.



v1.1                                                    Page 47 of 71
                                                                                                      27/04/2026
© International Software Testing Qualifications Board
```

## Page 48

[View PDF page 48](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=48)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




                  4.2.2 LLMOps when Deploying and Managing LLMs for Software Testing
LLMOps, or Large Language Model Operations, refers to the set of practices, tools, and processes
designed to streamline the development, deployment, and maintenance of LLMs in production
environments (Sinha 2024).
The use of generative AI in an organization's test processes can be accomplished in a few different ways,
which will influence the LLMOps decisions to be made. Here are three possible approaches:
      •      Using an AI chatbot: The primary considerations for this approach include managing data privacy
             and security risks while optimizing cost. Organizations might use LLM-as-a-Service platforms if
             the necessary assurances are given or deploy in-house infrastructure using open-source licensed
             LLMs for greater control. A rigorous assessment of vendor assurances or internal capabilities is
             critical to mitigate data privacy and security risks (see section 3.2) and ensure operational
             efficiency.
      •      Using a test tool with generative AI capabilities: This approach has similar considerations to AI
             chatbots, such as data privacy, security, and operational costs. In addition, organizations must
             evaluate the data security and performance assurances offered by the test tool provider. These
             test tools typically complement existing test processes, which require a thorough cost-benefit
             analysis and risk assessment.
      •      In-house development of a test tool based on generative AI: This approach emphasizes
             comprehensive control of data privacy and security risks, as well as careful planning for AI
             resource utilization such as computational resources, data storage, and staff training.
             Organizations must also establish structured processes for validating and maintaining
             developments specific to GenAI. Developing in-house solutions requires expertise in
             implementing and deploying an LLM-powered test infrastructure.
These approaches are not mutually exclusive since an organization might utilize an AI chatbot for some
tasks while developing custom tools for others. Thus, they may be implemented simultaneously
depending on the specific test activities involved. Furthermore, they can incorporate additional
technologies, such as RAG and fine-tuning of LLMs/SLMs, to enhance the effectiveness and adaptability
of the test processes with GenAI.




v1.1                                                    Page 48 of 71
                                                                                                     27/04/2026
© International Software Testing Qualifications Board
```
