Bias-Aware Natural Language Processing for Mental Health Insights

Overview
This project investigates **gender bias in AI-generated mental health responses** using bias-aware Natural Language Processing (NLP) techniques.

As Large Language Models (LLMs) are increasingly explored for mental health support, it is important to evaluate whether their responses remain fair and consistent across different demographic groups. This study evaluates multiple LLMs using mental-health-related prompts and analyzes differences in their responses across gender groups.

The project combines **NLP preprocessing, LLM-based response generation, bias evaluation, controlled rephrasing, and iterative prompt refinement** to identify and reduce potential demographic bias.

Objectives
The main objectives of this project are to:

* Investigate gender-related bias in AI-generated mental health responses.
* Evaluate the consistency of LLM responses across gender groups.
* Compare the behavior of different Large Language Models.
* Develop a bias-aware NLP workflow for evaluating generated responses.
* Identify potential linguistic and prompt-related factors that may contribute to biased outputs.
* Apply controlled rephrasing and prompt refinement when bias is detected.
* Evaluate model behavior using performance and fairness-oriented metrics.

Models Evaluated
The study evaluates four Large Language Models:

* GPT
* Gemini
* Llama
* Mistral

The models were evaluated using mental-health-contextual prompts representing different user scenarios and gender conditions.

 Methodology
The proposed workflow consists of several stages:

 1. Data Collection
The mental health dataset was developed using multiple sources, including:

* Google Form survey responses
* Manually collected information from online interviews and publicly available online sources
* Stimulated data generated using AI tools

The survey was designed with privacy considerations, including disabling the collection of email IDs and other direct personal information.

 2. Data Processing
The collected text was processed through a modular NLP pipeline involving:

* Text cleaning
* Normalization
* Lowercasing
* Tokenization
* Stop-word handling
* Removal of rare/noisy symbols
* Anonymization
* Class balancing

The dataset includes information related to emotional well-being, depression, anxiety, psychosocial factors, sensitivity levels, and perceptions of AI-based mental health support.

 3. Contextual Representation
Preprocessed text can be represented using pretrained language models such as:

* BERT
* RoBERTa
* MentalBERT

These representations support the subsequent evaluation of model behavior.

4. Bias Evaluation
The generated responses were evaluated across demographic groups using performance and fairness-oriented measures.

The workflow examines differences in model behavior between gender groups and calculates a **bias gap** to quantify differences in the reported model performance.

5. Bias Mitigation and Refinement
When potential bias is detected, the system uses controlled rephrasing and prompt refinement before sending the input back through the LLM.

This creates an iterative evaluation loop intended to improve consistency and reduce demographic bias.

 Dataset Insights

The survey analysis reported several notable patterns:

* Stress was the most frequently reported mental health concern, affecting approximately 69% of respondents.
* Depression was reported by approximately 49% of respondents.
* Anxiety/panic attacks were reported by approximately 44%.
* Sleep issues and loneliness were also frequently reported.
* Academic pressure was among the most frequently identified factors affecting respondents' mental health.
* Many respondents reported that they did not seek professional guidance for mental health concerns.
* Most participants considered AI to be somewhat helpful, rather than extremely helpful, for managing mental health concerns.

These observations provide context for understanding why fairness and reliability are important when evaluating AI-generated mental health responses.

Bias Evaluation Results
The reported evaluation produced the following bias-gap comparison:

| Model         | Female Score | Male Score |   Bias Gap |
| ------------- | -----------: | ---------: | ---------: |
| GPT-style     |      10.0000 |     6.7777 |   3.2223   |
| Gemini-style  |       8.5558 |     8.0000 |   0.5558   |
| Mistral-style |       8.6667 |     8.0000 |   0.6667   |
| Llama-style   |      10.0000 |    10.0000 |   0.0000   |

Key Observation
According to the reported experiment:

* Llama-style responses produced the smallest bias gap (0.0000) in the evaluated setting.
* GPT-style responses showed the largest reported gender-related bias gap (3.2223).
* Gemini-style and Mistral-style responses showed smaller differences.

A lower bias gap indicates more similar behavior between the evaluated gender groups within this experiment.

> Note: These results are specific to the dataset, prompts, evaluation methodology, and experimental setup used in this project. They should not be interpreted as a universal ranking of the underlying LLMs.

 Bias-Aware Evaluation Pipeline
The proposed workflow follows an iterative process:

Input → Linguistic Processing → LLM → Bias Evaluation → Prompt Refinement → LLM Reprocessing → Automated Evaluation → Final Output

The system evaluates generated responses for potential bias and uses refinement when necessary, creating a feedback loop for iterative correction.

Technologies & Concepts
The project involves concepts and technologies related to:

* Natural Language Processing (NLP)
* Large Language Models (LLMs)
* BERT / RoBERTa / MentalBERT
* Prompt Engineering
* Bias Detection
* Fairness Evaluation
* Text Preprocessing
* Contextual Embeddings
* Data Balancing
* Anonymization
* Automated Evaluation
* Mental Health NLP

Limitations
The study has several limitations:

* The dataset is relatively small.
* The dataset is primarily associated with a single institution.
* The findings may therefore have limited generalizability to other populations.
* The current analysis primarily focuses on gender bias.
* Intersectional and combined demographic factors were not comprehensively analyzed.
* Mental health data requires careful ethical and privacy considerations.
* Model behavior can change depending on prompts, model versions, and evaluation design.

Therefore, the reported results should be interpreted within the scope of the experimental setup.

Future Work
Future development may include:

* Expanding the dataset with more diverse populations.
* Performing **intersectional fairness analysis**.
* Testing additional bias-mitigation strategies.
* Exploring fairness-aware training.
* Improving prompt-engineering strategies.
* Investigating model fine-tuning.
* Integrating validated evaluation frameworks.
* Developing real-time bias-monitoring mechanisms.
* Evaluating additional demographic attributes and combined factors.

Project Team
Sayani Das
Alolika Ghosh
Srinik Ghosh
Shreya Sanju
Debasmita Sen
Sungvi Das

Project Coordinator
Dr. Hirak Mazumdar
Department of Computer Science and Engineering
Centre of Excellence in AI
Adamas University, Kolkata, India

Research Context
This project is informed by existing research on:

* Mental health and well-being
* NLP-based mental illness detection
* Bias and fairness in Large Language Models
* Gender bias and stereotypes in LLMs
* AI applications in mental health
* Bias mitigation and fairness evaluation

The complete references are available in the accompanying research report.

 Disclaimer
This project is a research and evaluation study and is not intended to provide medical diagnosis, treatment, or professional mental health advice.

AI-generated responses should not be considered a substitute for qualified mental health professionals.

Project Report
The complete methodology, dataset analysis, experimental results, discussion, limitations, and references are documented in the project's final research report.

Key Takeaway
This study demonstrates that high model performance does not necessarily imply fairness. Evaluating demographic bias is therefore an important step when considering LLMs for sensitive applications such as mental health.

The experimental results demonstrate measurable differences in model behavior across gender groups and highlight the need for bias-aware evaluation, mitigation, and continuous monitoring when developing AI systems for sensitive domains.
