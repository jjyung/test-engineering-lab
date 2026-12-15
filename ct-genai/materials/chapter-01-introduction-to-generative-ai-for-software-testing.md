# 1 Introduction to Generative AI for Software Testing

Source: [ISTQB official download](https://istqb.org/?download_id=6295&sdm_process_download=1) · [Local PDF](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf). Figures and original layout are available in the PDF.

[Back to syllabus contents](ISTQB_CT-GenAI_Syllabus_v1.1.md)

## Page 13

[View PDF page 13](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=13)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  1 Introduction to Generative AI for Software Testing – 100
    minutes
Keywords
None
Generative AI Specific Keywords

AI chatbot, context window, deep learning, embedding, feature, foundation LLM, generative AI,
generative pre-trained transformer, instruction-tuned LLM, large language model, machine learning,
multimodal model, reasoning LLM, symbolic AI, tokenization, transformer

Learning Objectives and Hands-on Objectives for Chapter 1:

1.1 Generative AI Foundations and Key Concepts
 GenAI-1.1.1                (K1)         Recall different types of AI: symbolic AI, classical machine learning, deep
                                         learning, and generative AI
 GenAI-1.1.2                (K2)         Explain the basics of generative AI and large language models
 HO-1.1.2                   (H1)         Practice tokenization and token count evaluation when using an LLM for a
                                         software test task
 GenAI-1.1.3                (K2)         Distinguish between foundation, instruction-tuned and reasoning LLMs
 GenAI-1.1.4                (K2)         Write and execute a given prompt addressing a test task using a multimodal LLM
                                         model
 HO-1.1.4                   (H1)         Write and execute a prompt for a multimodal LLM using both textual and image
                                         inputs for a software test task

1.2 Leveraging Generative AI in Software Testing: Core Principles
 GenAI-1.2.1                (K2)         Give examples of key LLM capabilities for test tasks

 GenAI-1.2.2                (K2)         Compare interaction models when using GenAI for software testing




v1.1                                                          Page 13 of 71
                                                                                                             27/04/2026
© International Software Testing Qualifications Board
```

## Page 14

[View PDF page 14](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=14)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




1.1 Generative AI Foundations and Key Concepts
Generative Artificial Intelligence (GenAI) is a branch of artificial intelligence that uses large, pre-trained
models to generate human-like output, such as text, images, or code. Large language models (LLMs) are
GenAI models that are pre-trained on large textual datasets, enabling them to determine context and
produce relevant responses according to user prompts.
Key concepts include tokenization (i.e. breaking text into units for efficient processing), context windows
(limiting the amount of information considered at once to maintain relevance), and multimodal models
(capable of processing multiple data types such as text, images, and audio for rich interactions).
In software testing, these LLMs can support tasks such as reviewing and improving acceptance criteria,
generating test cases or test scripts, identifying potential defects, analyzing defect patterns, generating
synthetic test data, or supporting documentation generation, across the entire test process.


                  1.1.1 AI Spectrum: Symbolic AI, Classical Machine Learning, Deep Learning,
                        and Generative AI
Artificial Intelligence (AI) is a broad field that encompasses different types of technologies, each with its
own unique way of solving problems, such as symbolic AI, classical machine learning, deep learning, and
GenAI (among other technologies that are outside the scope of this syllabus):
      •      Symbolic AI uses a rule-based system to mimic human decision-making. Essentially, symbolic AI
             represents knowledge using symbols and logical rules.
      •      Classical machine learning is a data-driven approach that requires data preparation, feature
             selection and model training, and can be used for tasks such as defect categorization and
             predicting software problems.
      •      Deep learning uses machine learning structures called neural networks to automatically learn
             features from data. Deep learning models can find patterns in very large and complex datasets,
             such as images, video, audio, or text, without the need for users to manually define features, though
             in practice, it may still require human involvement in tasks such as data annotation, model tuning,
             or result validation.
      •      Generative AI uses deep learning techniques to create new content (text, images, code) by learning
             and mimicking patterns from its training data. Models such as LLMs can generate text, write code,
             and simulate reasoning or problem-solving within the scope of their training.
In summary, the field of AI has evolved in several directions, each with different strengths and limitations.
The key advantage of using GenAI for software testing is that it uses pre-trained models that can be applied
directly to test tasks without the need for an additional training phase, although this does come with some
risks (see Section 3.1).


                  1.1.2 Basics of Generative AI and LLMs
Based on the generative pre-trained transformer deep learning model, LLMs are trained on very large
datasets, including books, articles, and websites. Small language models (SLMs) are compact models with
fewer parameters compared to large language models, designed to provide lightweight and focused GenAI
solutions.


v1.1                                                    Page 14 of 71
                                                                                                      27/04/2026
© International Software Testing Qualifications Board
```

## Page 15

[View PDF page 15](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=15)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)



LLMs can handle language nuances as well as generate coherent content. Two key concepts that help
LLMs process and generate content are tokenization and embeddings. Tokenization and embeddings
convert language into a numerical form that the model can process effectively.
      •       Tokenization in language models is the process of breaking down text into smaller units called
              tokens. Tokens can be as small as a character or as large as a sub-word or word. When an LLM
              processes a sentence, it first tokenizes the input so that each token can be understood
              individually, while maintaining the overall context.
      •       Embeddings are numerical representations of tokens that encode their semantic, syntactic, and
              contextual relationships in a format suitable for processing by generative AI models. Each token
              is transformed into a vector in a high-dimensional space, capturing nuanced information about its
              meaning and usage. Tokens with similar meanings or contextual roles have embeddings that are
              positioned closely together in this space. This proximity enables LLMs to understand word
              relationships, retain context, and generate coherent and contextually appropriate responses.
LLMs utilize a neural network architecture known as the transformer model. Transformer models excel in
language tasks by processing the context of extensive text sequences and learning how tokens relate to
each other. During inference, LLMs predict the next token in a sequence, leveraging these learned
relationships to generate coherent and contextually appropriate text. The transformer model can be used
to generate new text that is statistically plausible, based on training data and the prompt. But plausible is
not necessarily correct.
LLMs exhibit non-deterministic behavior primarily due to the probabilistic nature of their inference
mechanisms and hyperparameter settings. This inherent randomness can lead to variations in outputs even
when the same input is provided multiple times.
In the realm of LLMs, the context window refers to the amount of preceding text, measured in tokens, that
the model can consider when generating responses. A larger context window allows the model to maintain
coherence over longer passages, for example when analyzing large test logs. However, increasing the
number of tokens in the context window also increases the computational complexity and processing time
required for the model to perform effectively.



  Hands-On Objective HO-1.1.2 (H1): Practice tokenization and token count evaluation when using
  an LLM for a software test task


  This hands-on activity is designed to help trainees develop a practical understanding of tokenization and
  its implications when working with LLMs. The exercise is divided into two key parts:

          •    Tokenization: Use a tokenizer to break down a sample text into individual tokens. Examine the
               output to see how words, punctuation, and phrases are represented, and identify patterns or
               nuances in tokenization.
          •    Token Count Evaluation: Measure the number of tokens generated from various input texts.
               Analyze how token count influences model performance, particularly in relation to the model's
               context window limits and efficiency considerations.



v1.1                                                    Page 15 of 71
                                                                                                    27/04/2026
© International Software Testing Qualifications Board
```

## Page 16

[View PDF page 16](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=16)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




  By the end of this exercise, trainees will be able to better anticipate how different text structures and
  input lengths can affect interactions with LLMs.



                  1.1.3 Foundation, Instruction-Tuned and Reasoning LLMs
Large Language Models are developed through progressively specialized training stages to enhance their
effectiveness across a wide range of tasks. These stages give rise to three main categories: foundation
LLMs, instruction-tuned LLMs, and reasoning LLMs.
      •      Foundation LLMs: These are general-purpose models trained on vast and diverse datasets
             comprising text, code, images, and other modalities. Their extensive pretraining enables them to
             support various tasks across domains such as natural language processing, computer vision, and
             speech recognition. While powerful and flexible, foundation models typically require further
             adaptation to meet specific task requirements.
      •      Instruction-tuned LLMs: Derived from foundation models, instruction-tuned LLMs are fine-tuned
             using datasets that pair prompts with expected responses. This stage enhances their alignment
             with human instructions, improving usability in real-world applications. The tuning process
             involves optimizing for task adherence, instruction following, and response coherence, thereby
             improving the model's ability to interpret and act on user intent effectively.
      •      Reasoning LLMs: Reasoning models extend instruction-tuned models by emphasizing structured
             cognitive abilities such as logical inference, multi-step problem-solving, and chain-of-thought
             reasoning. These models are further trained or fine-tuned on carefully selected tasks that demand
             contextual understanding, intermediate reasoning steps, and synthesis of complex information.
             As a result, they are better suited for high-cognitive-load tasks, including those in technical
             domains.

In the context of GenAI applications for software testing, both instruction-tuned (sometimes referred to as
non-reasoning) and reasoning LLMs are utilized. The selection depends on the complexity and reasoning
demands of the specific testing task at hand.


                  1.1.4 Multimodal LLMs and Vision-Language Models
Multimodal LLMs extend the traditional transformer model to process multiple data modalities, including
text, images, sound, and video. These models are trained on large and diverse datasets that enable them
to learn relationships between different types of data. To handle various modalities, tokenization is adapted
for each data type — for example, images are converted into embeddings using vision-language models
before being processed in the transformer model.
Vision-language models, a subset of multimodal LLMs, specifically integrate visual and textual information
to perform tasks such as image captioning, visual question answering, and analyzing the consistency
between textual and visual input.
In software testing, multimodal LLMs, especially LLMs augmented with vision-language models offer
significant opportunities. They can analyze visual elements of applications, such as screenshots and GUI


v1.1                                                    Page 16 of 71
                                                                                                  27/04/2026
© International Software Testing Qualifications Board
```

## Page 17

[View PDF page 17](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=17)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)



wireframes, along with associated textual descriptions, such as defect reports or user stories. This capability
allows testers to identify discrepancies between expected results and actual visual elements on a
screenshot. In addition, LLMs augmented with vision-language models can generate rich, realistic test
cases that incorporate both textual data and visual cues, thereby increasing overall coverage.


  Hands-On Objective HO-1.1.4 (H1): Write and execute a given prompt addressing a test task using
  a multimodal LLM model
  This exercise involves writing and executing a given prompt for a multimodal LLM using both text and
  image input to solve a test task in two steps:
          •    Review the inputs: Review the prompt and the input data (text and image).
          •    Execute the prompt and verify the actual result: Use a multimodal LLM to input both image and
               text and check the LLM's response.
  This exercise demonstrates how to use multimodal LLMs for a task involving both text and image input
  in software testing use cases, including recognizing the benefits and potential challenges involved.




1.2 Leveraging Generative AI in Software Testing: Core Principles
GenAI provides transformative capabilities in various test activities. LLMs excel at processing natural
language and code, generating coherent text and code, answering questions, summarizing information,
translating languages, and analyzing images in a multimodal context.
Test professionals in all roles can leverage GenAI in two complementary ways: through GenAI chatbots
that provide instant responses to queries, and through LLM-powered applications integrated into test tools.


                  1.2.1 Key LLM Capabilities for Test Tasks
LLMs can interpret requirements, specifications, screenshots, code, test cases, and defect reports,
making them tools for understanding and clarifying the information needed throughout the test process
and generating elements of the testware. Below are some of the key LLM capabilities relevant to software
testing:
      •       Requirements analysis and improvement: LLMs can help analyze requirements, and other
              elements of the test basis, by identifying ambiguities, inconsistencies, or missing information.
              They can generate meaningful questions to help clarify requirements during discussions with
              stakeholders.
      •       Test case creation support: LLMs can help generate test cases and suggest test objectives based
              on system requirements, user stories or any other elements of the test basis.
      •       Test oracle generation: LLMs can help generate expected results.
      •       Test data generation: LLMs can generate datasets, set boundary values, and create different
              combinations of test data.



v1.1                                                    Page 17 of 71
                                                                                                       27/04/2026
© International Software Testing Qualifications Board
```

## Page 18

[View PDF page 18](../ISTQB_CT-GenAI_Syllabus_v1.1.pdf#page=18)

```text
  Certified Tester Specialist Level Syllabus –
  Testing with Generative AI (CT-GenAI)




      •      Test automation support: LLMs can help generate test scripts from test case description and
             improve existing test scripts by suggesting changes and identifying appropriate test techniques.
      •      Test result analysis: LLMs can help analyze test results by creating summaries and classifying
             anomalies based on severity and priority.
      •      Testware creation: LLMs can help create various documents, including test plans, test reports
             and defect reports, and keep them updated as the project evolves.
These capabilities demonstrate how LLMs can impact various aspects of software testing through the
whole test process.


                  1.2.2 AI Chatbots and LLM-Powered Testing Applications for Software
                        Testing
AI chatbots and LLM-powered testing applications can both assist testers, though they differ in functionality,
flexibility, and integration approaches.
AI Chatbots provide a user-friendly, conversational interface that enables testers to communicate directly
with LLMs. This natural language interaction allows testers to input questions, commands, or prompts and
receive immediate, contextually aware responses. Through techniques such as prompt chaining, testers
can iteratively refine outputs, making chatbots particularly effective for routine tasks, exploratory testing,
and even onboarding new testers by providing quick access to testing knowledge and practices.
These AI chatbots are especially beneficial in scenarios requiring fast feedback, clarification of test
concepts, or dynamic exploration of requirements and potential test cases. Their intuitive interface makes
them accessible even to non-technical stakeholders, broadening the potential user base and encouraging
wider adoption.
LLM-Powered Testing Applications, in contrast, involve the integration of LLM capabilities via APIs to
perform well-defined and often automated testing tasks. These applications offer greater customization and
scalability, allowing organizations and tool vendors to embed generative AI into existing test frameworks.
This enables the automation of repetitive or complex tasks, such as test case generation, defect analysis,
or test data synthesis. In more advanced implementations, organizations can create AI agents specifically
designed to perform certain testing roles (see Chapter 4).
Regardless of how the tester interacts with LLMs — whether through chatbots or integrated LLM-powered
applications—successful implementation of generative AI in testing requires strong prompt engineering
(see Chapter 2). Carefully designed prompts and clear, specific instructions are essential to improve the
likelihood that LLM-generated outputs are accurate, relevant, and aligned with testing objectives. This
practice helps maximize the value derived from generative AI and enables more consistent, reliable support
for a wide range of testing activities.




v1.1                                                    Page 18 of 71
                                                                                                    27/04/2026
© International Software Testing Qualifications Board
```
