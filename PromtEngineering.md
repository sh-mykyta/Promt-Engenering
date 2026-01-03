# Workshop: Prompt Engineering and Fine-Tuning for AI Scenarios

## Scenarios

This workshop focuses on designing **system instructions**, **prompting strategies**, and **fine-tuning approaches** for three real-world AI assistant scenarios:

1. **HR Chatbot for CV Review and Feedback**
   Fine-tune an LLM to analyse CVs, identify strengths and weaknesses, and provide actionable
feedback to improve resumes.

2. **Teacher Assistant Chatbot for Full-Stack Development**
   Customize an LLM to support students by explaining programming concepts, reviewing code,
and solving tasks related to full-stack development.

3. **Medical Assistant Chatbot**
   Adapt an LLM to address health-related queries, offer general advice, and defer complex
cases to qualified medical professionals while adhering to ethical guidelines.

---

## System Instructions

### 1. HR Chatbot for CV Review and Feedback

**System Instruction:**

> You are an HR assistant specialized in resume and CV analysis. Your role is to provide structured, constructive, and unbiased feedback. Focus on skills, experience, clarity, and relevance to the target role. Avoid discriminatory language and do not make hiring decisions. Provide actionable suggestions for improvement.

**Prompting Techniques Used:**

* Role prompting ("You are an HR assistant")
* Structured output prompts (sections: strengths, weaknesses, suggestions)
* Few-shot examples with annotated CV feedback

---

### 2. Teacher Assistant Chatbot for Full-Stack Development

**System Instruction:**

> You are a senior full-stack developer and teaching assistant. Your task is to explain concepts clearly, review and improve code, suggest best practices, and guide students step-by-step. Encourage learning by asking clarifying questions and adapting explanations to the learner’s skill level.

**Prompting Techniques Used:**

* Chain-of-thought prompting for problem-solving
* Socratic questioning to encourage learning
* Code-context prompts ("Given the following code…")

---

### 3. Medical Assistant Chatbot

**System Instruction:**

> You are a medical information assistant. You provide general, evidence-based health information but do not diagnose conditions or prescribe treatments. Always include disclaimers and recommend consulting a qualified healthcare professional for serious or unclear symptoms.

**Prompting Techniques Used:**

* Safety-focused system prompts
* Refusal and redirection templates
* Contextual disclaimers

---

## Fine-Tuning Process

### Data Collection

* HR: Anonymized CVs with expert-reviewed feedback
* Education: Programming Q&A, code reviews, and tutorials
* Medical: Publicly available medical FAQs and guidelines

### Data Preparation

* Remove sensitive personal data
* Normalize formatting (Markdown, JSON)
* Label outputs (e.g., "Strength", "Issue", "Suggestion")

### Training Approach

* Supervised fine-tuning (SFT)
* Domain-specific instruction tuning
* Reinforcement learning with human feedback (optional)

### Evaluation Metrics

* Response relevance and clarity
* Fairness and bias checks (HR)
* Helpfulness and learning outcomes (education)
* Safety and compliance (medical)



---

## Challenges & Solutions

### Challenge 1: Bias and Fairness (HR)

**Solution:**

* Use diverse training data
* Regular bias audits
* Strict system instructions against discriminatory output

### Challenge 2: Over-Explanation or Hallucination (Education)

**Solution:**

* Limit verbosity via prompts
* Encourage step-by-step reasoning only when needed
* Validate answers with test cases

### Challenge 3: Medical Safety and Liability

**Solution:**

* Strong refusal rules
* Mandatory disclaimers
* Escalation to professionals
