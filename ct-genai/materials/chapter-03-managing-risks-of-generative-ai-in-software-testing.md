# 3 Managing Risks of Generative AI in Software Testing

Source: [ISTQB official download](https://istqb.org/?download_id=6295&sdm_process_download=1) · [Local PDF](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf). Figures and original layout are available in the PDF.

[Back to syllabus contents](ISTQB_CT-GenAI_Syllabus_v1.1.md)

## Page 34

[View PDF page 34](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=34)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  3 Managing Risks of Generative AI in Software Testing –
    160 minutes
Keywords
security, vulnerability, data privacy
Generative AI Specific Keywords

hallucination, temperature, reasoning error, bias, context manipulation



Learning Objectives and Hands-on Objectives for Chapter 3:

3.1 Hallucinations, Reasoning Errors and Biases
 GenAI-3.1.1     (K1) Recall the definitions of hallucinations, reasoning errors and biases in
                        Generative AI systems
 GenAI-3.1.2     (K3) Identify hallucinations, reasoning errors and biases in LLM output
 HO-3.1.2a       (H1) Experiment with hallucinations in testing with GenAI
 HO-3.1.2b       (H1) Experiment with reasoning errors in testing with GenAI
 GenAI-3.1.3     (K2) Summarize mitigation techniques for GenAI hallucinations, reasoning errors
                        and biases in software test tasks
 GenAI-3.1.4     (K1) Recall mitigation techniques for non-deterministic behavior of LLMs


3.2 Data Privacy and Security Risks of Generative AI in Software Testing
 GenAI-3.2.1     (K2) Explain key data privacy and security risks associated with using generative
                       AI in software testing
 GenAI-3.2.2     (K2) Give examples of data privacy and vulnerabilities in using Generative AI in
                       software testing
 GenAI-3.2.3     (K2) Summarize mitigation strategies to protect data privacy and enhance security
                       in Generative AI for software testing
 HO-3.2.3        (H0) Recognize data privacy and security risks in a given Generative AI for testing
                       case study

3.3 Energy Consumption and Environmental Impact of Generative AI for Software Testing
 GenAI-3.3.1   (K2) Explain the impact of task characteristics and model usage on the energy
                     consumption of Generative AI in software testing
 HO-3.3.1      (H1) Use a simulator to calculate the energy and CO₂ emissions for given test tasks
                     with Generative AI

3.4 AI Regulations, Standards and Best Practice Frameworks
 GenAI-3.4.1      (K1)   Recall examples of AI regulations, standards and best practice frameworks
                         relevant to Generative AI in software testing


v1.1                                                    Page 34 of 71
                                                                                           27/04/2026
© International Software Testing Qualifications Board
```

## Page 35

[View PDF page 35](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=35)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




3.1 Hallucinations, Reasoning Errors and Biases
GenAI systems, especially LLMs, are prone to certain defects, including hallucinations, reasoning errors,
and biases. These defects reduce the quality of GenAI output on test tasks, resulting in generated
testware that fails to meet testers' expectations. These hallucinations, reasoning errors, and biases need
to be identified by testers in the LLM output, and measures should be taken to mitigate these risks.
The non-deterministic behavior of LLMs (see section 1.1.2) makes it difficult to fix these types of defects;
they may appear to be fixed for one LLM output but reappear in another conversation with the same LLM.


                  3.1.1 Hallucinations, Reasoning Errors and Biases in Generative AI
Hallucinations occur when an LLM generates output that appears factually incorrect or irrelevant to a
given task. In software testing, hallucinations can manifest as LLMs creating fictitious or irrelevant test
cases, generating incorrect or non-functioning test scripts, or suggesting test cases that verify non-
existent acceptance criteria. This can mislead testers and compromise the validity of test outputs.
Reasoning errors occur when LLMs misinterpret logical structures, such as cause-and-effect
relationships, conditional logic, or step-by-step problem-solving processes, leading to incorrect
conclusions. Unlike humans, LLMs lack true logical reasoning and rely on pattern matching, which can
lead to faulty logic when performing tasks such as mathematical reasoning (Mirzadeh 2024). Test
planning and test case prioritization are examples of test tasks that require logical reasoning and where
LLMs can make reasoning errors.
LLM biases (Gallegos 2024) originates from the data on which the model was trained. These biases can
lead to outputs that favor certain types of information, approaches, or assumptions. For example, LLMs
trained primarily on English-language data may underrepresent non-English perspectives. In software
testing, biases can influence LLM responses when, for instance, generating test data or refining
acceptance criteria for test cases.
The hallucinations, reasoning errors and biases in GenAI output result from the nature of their training
data and the inherent limitations of the transformer model (see Chapter 1). Recognizing and addressing
these challenges increases the quality of generative AI results in test processes.


                  3.1.2 Identify Hallucinations, Reasoning Errors and Biases in LLM Output
Effective integration of GenAI systems into software testing requires the ability to detect hallucinations,
reasoning errors and biases in LLM output. Depending on the type of problem, different approaches to
detection can be applied. The following are common approaches that are applied through review or a
combination of review and automated verification:
Hallucination detection:
      •      Cross-verification: Compare AI-generated output with existing documentation, requirements, and
             known system behavior. Automated tools can help cross-reference the output with established
             data sources to flag discrepancies.
      •      Domain expertise consultation: Engage subject matter experts to validate the accuracy of
             generated content. Their expertise is essential for capturing nuanced insights that automated
             systems might overlook.


v1.1                                                    Page 35 of 71
                                                                                                   27/04/2026
© International Software Testing Qualifications Board
```

## Page 36

[View PDF page 36](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=36)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




      •      Consistency checks: Verify that generated outputs are consistent with each other and with known
             information. Automated systems can help identify patterns and flag inconsistencies.
Reasoning error detection:
      •      Logical validation: Evaluate the logical flow (e.g., the consistency, coherence, and structured
             reasoning within the generated text) of AI-generated content for coherence and correctness
             through review cycles. Automated tools can help, but complex cases may require human
             judgment.
      •      Output testing: For example, running the generated test cases or test scripts against the test
             objects to verify the test results. This can be partially or fully automated, depending on the type of
             testware being generated.
Bias detection:
      •      Reviewing whether generated testware (e.g., test code or synthetic test data) fairly and accurately
             represent the defined test strategy and coverage requirements.
      •      Assessing biases related to test types, such as underrepresented non-functional tests in the
             generated output of the LLM.
The actual implementation of these detection methods will depend on the estimated risk level of
hallucinations, reasoning errors or biases in the test task being performed with GenAI.


  Hands-On Objective 3.1.2a (H1): Experiment with Generative AI hallucinations related to a
  software test task
  This exercise focuses on experimenting with examples of GenAI hallucinations in relation to the software
  testing body of knowledge. Participants will attempt to confront at least two LLMs with a situation in which
  the LLMs invent irrelevant elements, e.g., add unrelated criteria that do not exist in the given contextual
  data. Variations in prompting are tested to examine the influence of prompting on hallucinations.
  This exercise increases understanding of identifying GenAI hallucinations in software testing.


  Hands-On Objective 3.1.2b (H1): Experiment with Generative AI reasoning errors in a test
  planning task
  This exercise focuses on presenting an example of a GenAI reasoning error. An example of a problem
  to be solved in the area of test planning, such as estimation of test effort and prioritization of test cases
  (see [ISTQB_CTFL] - Chapter 5). The exercise is designed with a certain complexity of input data, which
  requires problem-solving skills and highlights the limitations of LLMs for this purpose. The result of the
  LLM will be compared with the exact result that should be achieved. Three different LLM types will be
  tried (LLM, SLM, and reasoning model), and variations of the prompt will be used to try to improve the
  results.
  This exercise increases understanding of how to identify GenAI reasoning errors in software test tasks
  that require logical problem-solving skills.




v1.1                                                    Page 36 of 71
                                                                                                       27/04/2026
© International Software Testing Qualifications Board
```

## Page 37

[View PDF page 37](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=37)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




                  3.1.3 Mitigation techniques of GenAI hallucinations, reasoning errors and
                        biases in software test tasks
To minimize undesirable outcomes of GenAI in software testing, several strategies can be employed to
reduce hallucinations, reasoning errors and biases. These problems are more likely to occur when
prompts are not properly designed (see Chapter 2) or when relevant contextual input data is lacking for a
given test task. Key techniques for mitigating risks associated with AI hallucinations, reasoning errors and
biases include:
      •      Provide complete context: Ensure that the prompt contains all relevant information (see section
             2.1.1), offering a comprehensive context to guide the AI in producing accurate results.
      •      Divide prompts into manageable segments: Split complex prompts into smaller steps by using
             prompt chaining techniques (see section 2.1.2), systematically verifying each output before
             moving to the next. This step-by-step approach can help detect reasoning errors early in the
             generation process.
      •      Use clear, interpretable data formats: Avoid formats that may be ambiguous or challenging for the
             GenAI to interpret. Structured, straightforward formats help the model focus on the essential
             aspects of the task.
      •      Select the appropriate GenAI model for the task: Use an LLM specifically trained for the task at
             hand (see section 5.1.3).
      •      Compare results across models: When appropriate, evaluating the prompt with several LLMs and
             comparing outputs helps detect output errors and select the most reliable results.
Chapter 4 introduces two complementary techniques for improving LLM results: Retrieval-Augmented
Generation and Fine-Tuning.


                  3.1.4 Mitigation of Non-Deterministic Behavior of LLMs
The inherent non-deterministic behavior of LLMs (Shuyin 2023) can lead to variations in output, even
when the same input is provided. This arises from the probabilistic sampling processes used during
inference. Consequently, achieving consistent and reproducible results when using LLMs can be
challenging, particularly for long outputs, which increases the risk of variability.
While complete reproducibility cannot be guaranteed, certain strategies can help reduce variability:
      •      Adjusting LLM’s temperature parameter settings: Lowering the temperature during response
             generation (inference) narrows the probability distribution, reducing randomness and resulting in
             more consistent outputs. However, this will also limit creativity and diversity in responses, making
             outputs more repetitive or overly deterministic.
      •      Setting random seeds: Some LLM implementations allow setting a seed value for the random
             number generator, ensuring the same pseudo-random (i.e., deterministic random values)
             sequence is used, which improves reproducibility.
Reducing the risk of hallucinations and reasoning errors in LLM output involves addressing this non-
deterministic behavior, e.g., by automating some aspects of output verification to ensure a structured and
consistent evaluation process.



v1.1                                                    Page 37 of 71
                                                                                                      27/04/2026
© International Software Testing Qualifications Board
```

## Page 38

[View PDF page 38](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=38)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




3.2 Data Privacy and Security Risks of Generative AI in Software Testing
GenAI in testing introduces risks related to data privacy and security due to the handling of sensitive
information and potential vulnerabilities in LLM-powered test infrastructure. Robust data protection is
essential to prevent breaches, unauthorized access, and exposure of confidential data.


                  3.2.1 Data Privacy and Security Risks Associated with Using Generative AI
GenAI can process large amounts of data that may contain sensitive or personally identifiable
information. This raises the following data privacy concerns:
      •      Unintentional data exposure: GenAI models may generate outputs that accidentally reveal
             sensitive information.
      •      Lack of control over data usage: GenAI tools may store and process sensitive data without
             explicit user consent or control. This can lead to potential misuse or unauthorized access.
      •      Compliance risks: Using GenAI tools without complying with data protection regulations, such as
             the General Data Protection Regulation (GDPR, Regulation (EU) 2016/679), could lead to legal
             disputes.
Additionally, specific security risks arise when testing with GenAI, such as:
      •      LLM-powered test infrastructure can be vulnerable to security attacks, such as data breaches or
             unauthorized access.
      •      Malicious actors can exploit vulnerabilities in LLMs, like manipulative attacks (see section 3.2.2),
             to alter their behavior or extract sensitive information.
      •      Attackers can intentionally introduce malicious input data to mislead LLMs and compromise their
             accuracy or security.


                  3.2.2 Data Privacy and Vulnerabilities in Generative AI for Test processes
                        and Tools
The following table gives some examples of attack vectors in GenAI test processes and tools.
  Attack vector                                Description                           Example
  Context Manipulation                         Sending requests designed to          Exceeding the LLM contextual window
                                               extract confidential training data.   with long prompts to overload the AI’s
                                                                                     memory could lead it to reveal random
                                                                                     snippets of its training data and
                                                                                     potentially expose sensitive
                                                                                     information.
  Request manipulation                         Introducing data that disrupts the    Images that lure the AI into a different
                                               AI's output.                          context, thus provoking hallucinations
                                                                                     on e.g., acceptance criteria.




v1.1                                                             Page 38 of 71
                                                                                                                    27/04/2026
© International Software Testing Qualifications Board
```

## Page 39

[View PDF page 39](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=39)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  Data poisoning                               Manipulating training data.       Providing fake evaluations when rating
                                                                                 the results of an AI-generated test
                                                                                 report.

  Malicious code                               Manipulating an LLM to generate   Generation of code to open a
  generation                                   backdoors (e.g., external         communication channel with a specific,
                                               command calls) during use.        malicious IP.




                  3.2.3 Mitigation Strategies to Protect Data Privacy and Enhance Security in
                        Testing with Generative AI
As GenAI becomes mainstream, and with the inherent risks involved, regulations and standards emerge
to mitigate them (see section 3.4.1).
Data protection regulations like GDPR do not restrict the applications of GenAI explicitly but do provide
safeguards that may limit what can be done, particularly regarding lawfulness and limitations on purposes
of collection, processing, and storage of data.
To mitigate these risks, organizations should implement robust data privacy measures, including:
      •      Data minimization: Avoiding the processing of sensitive data unless legally permitted and using
             only the necessary amount of non-sensitive data in testing with GenAI to reduce data privacy
             risks.
      •      Data anonymization and pseudonymization: Masking or replacing sensitive information with non-
             identifiable data.
      •      Secure data storage and transmission: Implementing strong encryption and access controls.
      •      Resources training: Organizations should establish clear training programs and policies to ensure
             the responsible use of GenAI tools, promote ethical practices, and mitigate potential risks.
Additional mitigation strategies can be considered when implementing GenAI for testing:
      •      Systematic review of the generated output: Human evaluation is essential for ensuring quality and
             accuracy of GenAI-powered test tasks.
      •      Evaluation by comparison with another LLM: This involves using several LLMs on a given task to
             evaluate outputs by comparing their responses.
      •      Choice of a secure, operational environment: Depending on the level of confidentiality required,
             organizations can opt for different secure solutions: Using a commercial, secure offering from an
             LLM provider, operating the LLM in a secure cloud or installing the LLM in the organization's
             infrastructure.
      •      Regular security audits and vulnerability assessments: Identifying and addressing weaknesses in
             GenAI systems.




v1.1                                                            Page 39 of 71
                                                                                                             27/04/2026
© International Software Testing Qualifications Board
```

## Page 40

[View PDF page 40](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=40)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




      •      Staying updated with security best practices: Keeping up to date with the latest security
             guidelines and technologies.
The strategies are often complementary to each other and a combination of these is required to ensure
data security while using GenAI. It is highly recommended to involve senior Security Engineers, Legal
counsel, the Chief Technology Officer (CTO), or the Chief Information Security Officer (CISO), if present
in the organization.

    Hands-On Objective 3.2.3 (H0): Recognize data privacy and security risks in a given
    Generative AI for testing case study
    This demonstration illustrates how data privacy and security risks can arise when using GenAI in
    software testing. Participants will explore case studies to identify potential threats, such as model
    vulnerabilities, unauthorized data access, or malicious use of generated outputs. They will explore
    mitigation strategies, including secure data handling, robust access controls, and AI monitoring
    practices, while reflecting on the ethical and practical implications.
    By the end, participants will understand data privacy principles and learn to recognize and address
    security risks in GenAI test conditions.


3.3 Energy Consumption and Environmental Impact of Generative AI in
    Software Testing
Studies such as (Luccioni 2024a) show that training and processing LLMs require intensive use of a large
number of specialized computing resources. LLMs are made available as web-based services, and their
use increases the load on devices, networks, and data centers, leading to higher energy consumption.


                  3.3.1 The Impact of Using GenAI on Energy Consumption and CO₂
                        Emissions
The environmental impact of GenAI should not be underestimated, as energy consumption rises sharply
as usage increases. The complexity of the task and the computational resources required influence
energy consumption. For example, generating a single image using a powerful AI model can consume as
much energy as fully charging a smartphone, while generating text consumes only a small percentage of
a smartphone's charge (Heikkilä 2023).
Even if it is hard to get accurate data on the environmental impact of GenAI (Luccioni 2024b), it is clear
that these energy-intensive operations collectively contribute to significant CO₂ emissions (Berthelot
2024). While a single search or text generation task may seem negligible, their cumulative effect across
millions of users worldwide results in substantial environmental strain.
Adopting best practices, such as limiting unnecessary model interactions, is critical to mitigating the
environmental risks posed by GenAI.


  Hands-On Objective 3.3.1 (H1): Use a simulator to calculate the energy and CO₂ emissions for
  given test tasks with Generative AI


v1.1                                                    Page 40 of 71
                                                                                                     27/04/2026
© International Software Testing Qualifications Board
```

## Page 41

[View PDF page 41](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=41)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  This exercise focuses on evaluating the energy consumption and associated CO₂ emissions of various
  generative AI tasks within software testing. Participants will use simulations to calculate these metrics
  and examine how different task characteristics and model usage affect the environmental impact.
  By observing how different factors affect energy consumption and emissions, participants understand
  the drivers of energy consumption with LLMs.




3.4 AI Regulations, Standards, and Best Practice Frameworks
GenAI is transforming software testing by assisting testers in a variety of test tasks (see Chapter 2).
However, these opportunities also bring significant risks, such as reasoning errors, data privacy,
vulnerabilities, and environmental impacts (see sections 3.1, 3.2, and 3.3). Addressing these risks should
consider general regulations, standards, and best practice frameworks for AI.


                  3.4.1 AI Regulations, Standards and Frameworks Relevant to GenAI in
                        Software Testing
Below is an overview of key guidelines relevant to the use of GenAI in software testing:
  Name / Type                                    Description                        Application in software testing
  ISO/IEC 42001:2023                             Specifies requirements for         Promotes that GenAI in testing adheres
  Information technology                         managing AI systems within an      to recommended practices, promoting
  – Artificial intelligence-                     organization.                      consistency and reliability.
  Management system
  Type: Standard
  ISO/IEC 23053:2022                             Provides a framework for AI        Provides a framework for data quality,
  Framework for Artificial                       lifecycle processes,               transparency, and safety when using
  Intelligence (AI)                              emphasizing safety and             GenAI for testing.
  Systems Using Machine                          transparency.
  Learning
  Type: Standard
  EU AI Act                                      Establishes a legal framework      Mandates compliance in transparency,
                                                 addressing AI risks, classifying   accountability, and bias mitigation for
  Type: Regulation
                                                 applications by risk level.        GenAI used in testing.
                                                 Source: (AI Act 2024)
  NIST AI Risk                                   Offers guidelines for managing     Supports fairness and mitigates risks in
  Management                                     AI risks, focusing on fairness,    GenAI, preventing biased test results.
  Framework (US)                                 transparency, and security.
  Type: Framework                                Source: (NIST AI RMF 1.0)




v1.1                                                             Page 41 of 71
                                                                                                                  27/04/2026
© International Software Testing Qualifications Board
```

## Page 42

[View PDF page 42](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=42)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)



As AI technologies and their regulatory landscapes continue to evolve, it is imperative for test
organizations to stay updated on the development of regulations, standards, national laws, and best
practice frameworks, such as those in this table.




v1.1                                                    Page 42 of 71
                                                                                             27/04/2026
© International Software Testing Qualifications Board
```
