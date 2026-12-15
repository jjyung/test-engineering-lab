# 5 Deploying and Integrating Generative AI in Test Organizations

Source: [ISTQB official download](https://istqb.org/?download_id=6295&sdm_process_download=1) · [Local PDF](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf). Figures and original layout are available in the PDF.

[Back to syllabus contents](ISTQB_CT-GenAI_Syllabus_v1.1.md)

## Page 49

[View PDF page 49](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=49)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  5 Deploying and Integrating Generative AI in Test
    organizations – 80 minutes
Keywords
None
Generative AI Specific Keywords

shadow AI

Learning Objectives and Hands-on Objectives for Chapter 5:

5.1 Roadmap for the Adoption of Generative AI in Software Testing
 GenAI-5.1.1                  (K1)        Recall the risks of shadow AI
 GenAI-5.1.2                  (K2)        Explain the key aspects to consider when defining a Generative AI strategy for
                                          software testing
 GenAI-5.1.3                  (K2)        Summarize key criteria for selecting LLMs/SLMs for software test tasks in a
                                          given context
 HO-5.1.3                     (H1)        Estimate the recurring costs of using Generative AI for a given test task
 GenAI-5.1.4                  (K1)        Recall key phases in the adoption of Generative AI in a test organization


5.2 Manage Change when Adopting Generative AI for Software Testing
 GenAI-5.2.1                  (K2)        Explain the essential skills and knowledge areas required for testers to work
                                          effectively with generative AI in test processes
 GenAI-5.2.2                  (K1)        Recall strategies for cultivating AI skills within test teams to support the
                                          adoption of Generative AI in test activities
 GenAI-5.2.3                  (K1)        Recognize how test processes and responsibilities shift within a test
                                          organization when adopting Generative AI




v1.1                                                          Page 49 of 71
                                                                                                               27/04/2026
© International Software Testing Qualifications Board
```

## Page 50

[View PDF page 50](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=50)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




5.1 Roadmap for the Adoption of Generative AI in Software Testing
A test strategy with GenAI must carefully consider key aspects such as the test objectives to be achieved,
appropriate LLM selection, issues with the input data used for prompting, and compliance with AI
standards and regulations. Based on this strategy, the organization can establish a roadmap and monitor
progress in integrating GenAI into test processes.


                  5.1.1 Risks of Shadow AI
Shadow AI can lead to risks regarding security, compliance, and data privacy:
      •      Information security and data privacy weaknesses: Personal AI tools may lack robust security,
             leading to potential data breaches.
      •      Compliance and regulatory issues: Using unapproved AI tools can lead to non-compliance with
             industry standards and regulations (See Section 3.4.1), potentially resulting in legal
             consequences.
      •      Vague intellectual property: The use of AI tools with unclear licensing agreements can expose
             LLM users to intellectual property disputes, especially if copyrighted data is processed without
             proper authorization.
A strategy and steps for integrating and deploying GenAI can help test organizations avoid the risk of
shadow AI.


                  5.1.2          Key Aspects of a Generative AI Strategy in Software Testing
To successfully implement a GenAI strategy in testing, organizations must carefully consider several key
factors to ensure smooth integration and optimal results. This begins with defining measurable test
objectives for GenAI, such as increasing test productivity, shortening test cycles, and improving test
quality. Selecting the right LLMs is critical (see section 5.1.3) and should be aligned with these test
objectives, while ensuring compatibility with existing test infrastructure and meeting system scalability
requirements.
Data quality plays a critical role, as the effectiveness of LLM-powered testing depends on accurate,
relevant input data, protected by robust security procedures. Maintaining high quality input data is
therefore key to achieving results that can be trusted to be correct.
Comprehensive training programs should be provided to ensure that test teams have the technical and
ethical skills necessary to use GenAI tools effectively. In addition to training, specific metrics should be
collected to measure the effectiveness of GenAI results (See section 2.3.1).
To ensure compliance with regulatory standards and adherence to ethical guidelines, organizations
should establish process guidelines for the use of GenAI, including rules for the use of sensitive data,
transparency obligations (e.g., what was generated using GenAI), and quality gates with review of
generated testware.




v1.1                                                    Page 50 of 71
                                                                                                     27/04/2026
© International Software Testing Qualifications Board
```

## Page 51

[View PDF page 51](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=51)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




                  5.1.3 Selecting LLMs/SLMs for Software Test Tasks
There is a wide range of LLMs/SLMs, each with different functional capabilities (e.g., multimodal input,
reasoning capabilities), technical features (e.g., context window size), and licensing types (e.g.,
commercial vs. open source). While many benchmarks are available to evaluate LLMs/SLMs for tasks
such as natural language processing, code generation, or image analysis, only a few are specifically
focused on software test tasks (Wenhan 2024). Therefore, selecting LLMs/SLMs for test tasks requires
careful consideration of several key criteria:
      •      Model performance: Evaluate the model’s performance for the targeted test tasks against the
             organization's benchmarks using metrics such as those presented in section 2.3.1.
      •      Fine-tuning potential: Evaluate whether it is possible and useful to fine-tune the language model
             (LLM or SLM) with domain-specific data to improve performance for a given use case, increasing
             accuracy and relevance in specialized contexts.
      •      Recurring cost: Consider the recurring costs of using the LLM/SLM, including licensing fees and
             operational expenses, to ensure that it fits within the organization's budget for the targeted test
             tasks.
      •      Community and support: Choose models with active community support and detailed
             documentation to aid in implementation and troubleshooting.
By carefully evaluating these criteria, test organizations can select one or more LLMs/SLMs that meets
their specific needs and organizational constraints.


  Hands-On Objective 5.1.3 (H1): Estimating the recurring costs of using Generative AI for a given
  test task
  This exercise focuses on estimating the recurring costs of using GenAI for a specific test task based on
  various assumptions. These include factors such as the number of tokens in the input and output data,
  the prompts used, and the frequency of the task. Pricing models from several LLM/SLM vendors will be
  explored and compared, including at least one commercial solution and one open source licensed model.
  This exercise provides an opportunity to calculate and experiment with the recurring costs of GenAI using
  practical test conditions, helping to understand the financial implications of different approaches and
  vendors.



                  5.1.4 Phases when Adopting Generative AI in Software Testing
Adopting GenAI within a test organization involves three key phases:
      1. Discovery: The first phase focuses on awareness and capability building. Activities include
         training test teams on GenAI concepts, providing access to LLMs/SLMs, and experimenting with
         initial use cases to familiarize testers with GenAI and build confidence.
      2. Initiation and usage definition: Once the basic understanding is established, the second phase
         focuses on identifying and prioritizing practical use cases for GenAI in software testing. This



v1.1                                                    Page 51 of 71
                                                                                                      27/04/2026
© International Software Testing Qualifications Board
```

## Page 52

[View PDF page 52](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=52)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)



             phase includes evaluating LLM-powered test infrastructure, developing expertise, and ensuring
             alignment with the organization's needs (see [ISTQB_CTFL_SYL] section 6).
      3. Utilization and iteration: At this advanced phase, organizations fully integrate GenAI into their test
         processes. Continuous monitoring of the progress of GenAI for software testing and related tools
         is in place, as well as measurement and management of the transformation to ensure sustainable
         benefits and scalability.
These phases can run in parallel for different use cases. For example, test report analysis may be further
along the roadmap while test automation is in the early phases. It’s also important to recognize and
address early concerns such as fear of job displacement, which can impact adoption and team morale.


5.2 Manage Change when Adopting Generative AI for Software Testing
Successful implementation of GenAI in a test organization requires a structured approach to change
management processes. Key aspects include building essential GenAI skills and evolving traditional
testing roles to embrace AI-enabled test processes. The transformation involves both technical skills and
organizational aspects.


                  5.2.1 Essential Skills and Knowledge for Testing with Generative AI
Successful integration of GenAI into testing requires mastering prompt engineering techniques,
understanding model context windows, and developing test review methods. Testers must combine
domain and test expertise with AI skills to evaluate LLM-driven testing in tasks such as test case
generation, defect report analysis, and test data generation.
Key competencies include assessing LLM capabilities, understanding prompt refinement techniques, and
evaluation of AI-generated testware. Essential knowledge includes understanding the inherent risks of
GenAI, along with awareness of common mitigation strategies. Testers should understand the data
security implications of sharing testware with LLMs, implement proper data sanitization (removing or
masking sensitive, personal, or confidential information), and follow data privacy-preserving prompt
engineering practices. Environmental considerations include optimizing model selection and usage
patterns to reduce computational overhead, selecting right-sized models for test tasks, and balancing the
benefits of GenAI automation with the impact on cost and energy consumption.


                  5.2.2 Building Generative AI Capabilities in Test Teams
A hands-on approach is essential to strategically train test teams in GenAI for testing. This includes
practicing with various LLMs/SLMs, following structured learning paths, and gradually developing know-
how through sharing within the organization. The focus of training is on developing practical skills through
guided exercises, peer learning, and the gradual integration of AI into daily test tasks.
Test team members progress from mastering basic prompt creation to using more focused techniques,
such as test-specific prompts. A prompt pattern is a reusable template for crafting effective prompts to
guide GenAI toward consistent and reliable outputs. Internal communities of practice support ongoing
knowledge sharing, with regular meetings to highlight successful GenAI applications, discuss challenges,
and refine best practices. These communities promote continuous improvement by sharing prompt



v1.1                                                    Page 52 of 71
                                                                                                   27/04/2026
© International Software Testing Qualifications Board
```

## Page 53

[View PDF page 53](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=53)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)



pattern libraries and documenting lessons learned from GenAI for test implementations across projects
and domains.


                  5.2.3 Evolving Test Processes in AI-Enabled Test organizations
The integration of GenAI transforms the traditional test processes of testers and test managers within test
organizations.
Testers evolve from test design and test execution specialists to AI-assisted test specialists, combining
their expertise in test techniques with skills to guide and verify AI-generated testware. Their test tasks
expand to include review of the overall AI-based output, prompt refinement, and maintenance of test-
specific prompt libraries.
The responsibilities of test managers are updated to include the development of an AI-based test
strategy, AI-based risk management, and monitoring and control of AI-based test processes. Test
managers focus on balancing human and AI capabilities, establishing AI governance frameworks for use
cases, and ensuring that their test teams maintain both traditional testing competencies and AI literacy.
Test managers will not only lead human testers but also coordinate with GenAI-powered test agents,
requiring new management skills for overseeing hybrid teams of people and GenAI tools.




v1.1                                                    Page 53 of 71
                                                                                                 27/04/2026
© International Software Testing Qualifications Board
```
