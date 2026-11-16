# AWS Certified Cloud Practitioner (CLF-C02) Study Guide

A practical, AI-assisted study workflow for preparing for the **AWS Certified Cloud Practitioner** exam — written for people starting their AWS certification journey from zero.

> **Important:** Use practice questions to learn the reasoning behind AWS concepts — not to memorize answers. Always follow AWS certification policies and avoid unauthorized or leaked exam content.

---

## 🧭 Who this is for

You are completely new to AWS and want a **foundational**, low-stress path into the AWS Certified Cloud Practitioner (CLF-C02) exam. This guide assumes no prior cloud experience and builds understanding step by step instead of asking you to memorize service lists.

---

## 🎯 Study Strategy — My Resource Stack

| Resource | How I used it |
|---|---|
| [Manara – AWS Cloud Practitioner Learning Path](https://app.manara.tech/learning/6/landing-page?source=card&cardLocation=learning+page+-+browse+section+-+all+learning+paths+tab&location=Card+Click) | Main learning source — structured lessons to build core understanding from scratch |
| [`cloud computing/`](cloud%20computing/) (local, in this repo) | Official AWS exam guide, official AWS slides, Stéphane Maarek slides, and AWS certification-path overviews (Arabic) — used as supporting reading alongside Manara |
| [AWS Community (Arabic) — Telegram](https://web.telegram.org/k/#@AWS_Communiity) | Community discussion, Q&A, and shared mock exams in Arabic — used to clarify confusing topics and collect extra practice material |
| [AWS Question Resources — Google Drive Folder 1](https://drive.google.com/drive/folders/1K52as0zJSn-0KQ6Y5jQh5X10tXMH4Z3Y) | Solved/unsolved question sets across AWS certifications, including Cloud Practitioner |
| [AWS Question Resources — Google Drive Folder 2](https://drive.google.com/drive/folders/1qDZxbYbXruwyWIwD10UFKL1ol8iM1cz2) | Additional mock-exam and practice-question material |
| [FuExHub (futureclouds.github.io)](https://futureclouds.github.io/FuExHub/#Language) | Mock exams from the Arab AWS community, used after finishing a domain to self-test |
| [Fast Review video](https://youtu.be/5SpDmO47G8Q) | Quick video refresher once all domains are covered, right before final practice exams |
| [Tutorials Dojo – AWS Certified Cloud Practitioner Practice Exams](https://portal.tutorialsdojo.com/courses/aws-certified-cloud-practitioner-practice-exams/) | Final-stage, exam-style practice — closest simulation to the real exam format and difficulty |

---

# 📚 How I Studied

## 1. Learn the topic from Manara

Use the **Manara CLF-C02 learning path** as the main study source.

For each lesson:

1. Read the lesson carefully — don't skip the "why," only the "what."
2. Focus on understanding the AWS concept, service, or pricing model — not memorizing definitions.
3. Identify anything that looks similar to another service or feature (e.g., S3 vs. EBS vs. EFS, Support Plans, Reserved vs. Spot vs. On-Demand).
4. Use AI to turn the lesson into short, exam-focused notes.

### My AI summary format

For every important topic, ask AI to explain:

- **What is it?**
- **When should I choose it?**
- **When should I NOT choose it?**
- **What AWS service or option is commonly confused with it?**
- **Why would the other options be wrong?**
- **Give me a real-world example.**
- **Give me a short 🧠 Exam Cheat Sheet.**

This makes the notes far more useful than simply rewriting the course content.

---

## 2. Read the official & supplementary material

Alongside Manara, go through the material already collected in [`cloud computing/`](cloud%20computing/):

- Official AWS exam guide
- Official AWS slides
- Stéphane Maarek's AWS slides
- AWS certification paths & overview documents

These are good for cross-checking definitions and official wording, since CLF-C02 exam questions are sometimes phrased close to AWS's own terminology.

---

## 3. Use AI as a study partner

Use AI to **understand the reasoning**, not just to get the correct answer.

A typical study loop:

```text
Read topic (Manara + official guide)
   ↓
Summarize with AI
   ↓
Compare similar AWS services/features
   ↓
Solve related questions (Drive folders / FuExHub)
   ↓
Review every answer option with AI
   ↓
Write down the justification
   ↓
Repeat weak topics
```

The most useful questions to ask AI:

> Why is this answer correct?

> Why are the other options wrong?

> When would each incorrect option become the correct answer?

> What keywords in the question should make me choose this service?

> Compare option A vs B vs C in a simple table.

> Give me a real-world example.

> Give me a short exam cheat sheet for this concept.

This builds **decision-making skills**, which matter far more than memorizing individual questions.

---

## 4. Solve practice questions independently

After studying a topic, pull unsolved questions from:

- 👉 [Google Drive Folder 1](https://drive.google.com/drive/folders/1K52as0zJSn-0KQ6Y5jQh5X10tXMH4Z3Y)
- 👉 [Google Drive Folder 2](https://drive.google.com/drive/folders/1qDZxbYbXruwyWIwD10UFKL1ol8iM1cz2)
- 👉 [FuExHub mock exams](https://futureclouds.github.io/FuExHub/#Language)

My rule was simple: **answer the question first before asking AI.**

Then use AI to review the question and explain the reasoning.

For every question try to capture:

- My answer
- Correct answer
- Why the correct option is correct
- Why each other option is wrong
- Keywords or clues in the scenario
- AWS service-selection rule
- What concept I need to review

### Example

Instead of remembering:

```text
Answer: B
```

Remember:

```text
Choose B because the scenario requires ______.

A is better when ______.
C is better when ______.
D is incorrect because ______.

Trigger words:
- ______
```

That turns one practice question into a reusable exam rule.

---

## 5. Use the AWS Community (Telegram, Arabic) for discussion and extra mock exams

Join [AWS_Communiity on Telegram](https://web.telegram.org/k/#@AWS_Communiity) to:

- Find additional CLF-C02 mock exams and question sets shared by the Arab AWS community.
- Ask about topics that are still unclear after studying Manara + the official guide.
- See how other learners explain their reasoning — a second explanation of the same concept often clears up confusion faster than re-reading it.

Treat anything shared there the same way as the practice material above: **solve it yourself first, then verify the reasoning**, and never treat community-shared "leaked" real exam questions as legitimate — stick to mock/practice material.

---

## 6. Keep a mistake log

Every wrong (or uncertain) answer should become a study note.

Use the template in:

[`templates/mistakes-log.md`](templates/mistakes-log.md)

The purpose is to find repeated weaknesses such as:

- Confusing similar AWS services (e.g., CloudFront vs. Global Accelerator, Organizations vs. Control Tower)
- Missing important keywords (cost, scalability, managed vs. self-managed, compliance)
- Choosing a technically possible solution instead of the **best AWS answer**
- Forgetting pricing/billing/support-plan details

Before the exam, reviewing your mistakes is often more valuable than rereading everything.

---

## 7. Watch a fast review video

Once every domain has been covered at least once, watch:

👉 [AWS Certified Cloud Practitioner — Fast Review](https://youtu.be/5SpDmO47G8Q)

Use it as a **refresher, not a first exposure** — it moves fast and assumes you already studied the concepts through Manara and the official guide. Pause on anything that feels unfamiliar and send it back through the mistake log / AI review loop before moving on.

---

## 8. Use Tutorials Dojo for final exam-style preparation

After covering the learning material and practicing individual questions, use:

👉 [Tutorials Dojo – AWS Certified Cloud Practitioner Practice Exams](https://portal.tutorialsdojo.com/courses/aws-certified-cloud-practitioner-practice-exams/)

Use it as a **readiness and training tool**, not only as a score.

### Recommended method

1. Take a practice exam under realistic timed conditions.
2. Do not check notes while answering.
3. Review **every question**, including the ones you answered correctly.
4. Read the provided explanations carefully.
5. Add weak concepts to the mistake log.
6. Ask AI to explain any explanation that is still unclear.
7. Return to Manara, the official guide, or FuExHub mock exams for weak areas.
8. Retake only after reviewing the mistakes.

A correct guess is still a weak area. If you cannot explain **why the other options are wrong**, review the topic again.

---

# 🤖 AI-Assisted Study Workflow

AI is most useful for four things:

### 1. Summarization
Convert long lessons into concise exam-focused notes.

### 2. Comparison
Compare services that are easy to confuse, for example:

```text
S3 vs. EBS vs. EFS
On-Demand vs. Reserved vs. Spot vs. Savings Plans
AWS Organizations vs. Control Tower vs. IAM Identity Center
CloudWatch vs. CloudTrail vs. AWS Config
Basic vs. Developer vs. Business vs. Enterprise Support Plans
Shared Responsibility Model: AWS vs. Customer responsibilities
Well-Architected Framework pillars
```

### 3. Question Review
Explain **all options**, not only the correct answer.

### 4. Active Recall
Ask AI to generate a new scenario with the same concept but different wording. This tests whether you actually understand the decision rule, not just the question's wording.

Reusable prompts are available in:

[`prompts/ai-study-prompts.md`](prompts/ai-study-prompts.md)

---

# 🧠 Recommended Study Loop

```text
1. Read one Manara topic (+ official guide section if relevant)
2. Create AI-assisted summary
3. Make comparisons for confusing concepts
4. Solve related practice questions (Drive folders / FuExHub) without help
5. Review every option and justification
6. Update mistake log
7. Ask the Telegram community about anything still unclear
8. Repeat for the next topic
9. Watch the Fast Review video once all domains are covered
10. Complete Tutorials Dojo practice exams
11. Revisit weak areas
12. Final review from mistake log + cheat sheets
```

> **Important:** If you have a weakness in one exam domain (see below), focus on that domain specifically, review it until you understand it, and challenge your understanding with mock exams before moving on.

---

# 🗂️ CLF-C02 Exam Domains (official weighting)

| Domain | Weight |
|---|---|
| 1. Cloud Concepts | 24% |
| 2. Security and Compliance | 30% |
| 3. Cloud Technology and Services | 34% |
| 4. Billing, Pricing, and Support | 12% |

Security and Technology together make up **64%** of the exam — prioritize them accordingly once the Cloud Concepts fundamentals are solid.

---

# ✅ How to Review a Practice Question

For each question, ask yourself:

- What is the actual requirement?
- What keywords matter?
- Is the question about cost, security, scalability, availability, or operational simplicity?
- Which AWS service/concept directly satisfies the requirement?
- Why are the other options less suitable?
- Is there a managed/simpler AWS option that fits better than a self-managed one?

Then ask AI to verify your reasoning.

---

# 💬 Example AI Prompt

```text
I am studying for the AWS Certified Cloud Practitioner (CLF-C02) exam.

Review this question as an exam tutor.

1. Tell me the correct answer.
2. Explain WHY it is correct.
3. Explain every incorrect option.
4. Tell me when each incorrect option WOULD be correct.
5. Identify the important keywords in the question.
6. Give me a real-world AWS example.
7. Finish with a short "🧠 Exam Cheat Sheet".
8. Keep the explanation focused on understanding, not memorization.

Question:
[PASTE QUESTION HERE]

My answer:
[YOUR ANSWER]
```

---

# 📂 Repository Structure

```text
AWS-Certified-Cloud-Practitioner-exam-code-CLF-C02-/
│
├── README.md                     ← this file (study guide & method)
│
├── cloud computing/              ← official AWS guide/slides + overview docs (Arabic)
│
├── prompts/
│   └── ai-study-prompts.md       ← reusable AI prompts for CLF-C02
│
├── templates/
│   └── mistakes-log.md           ← template to log and review wrong answers
│
├── resources/
│   └── mock-exams-and-communities.md  ← links to Telegram, Drive folders, FuExHub, Tutorials Dojo
│
└── repo refrence/                ← archived previous study guide (MLA-C01), kept as the
                                      reference for "the way" this method was first built
```

---

# 📌 Other AWS Certification Resources

The broader multi-certification question collection (Associate, Professional, Specialty) lives in the archived guide:

👉 [`repo refrence/resources/other-courses.md`](repo%20refrence/resources/other-courses.md)

---

# ⚠️ Disclaimer

This is a personal study guide and is **not affiliated with or endorsed by Amazon Web Services, Manara, Tutorials Dojo, FuExHub, or the AWS_Communiity Telegram group**.

AWS, Amazon Web Services, and related marks are trademarks of Amazon.com, Inc. or its affiliates.

Third-party course and practice content belongs to its respective owners. This repository is intended to document a study methodology and organize links to learning resources.

Do not use unauthorized, leaked, or confidential certification exam material. Follow the AWS Certification Program Agreement and exam policies.

---

## ⭐ Final Advice

Do not study only to recognize answers.

Study until you can explain:

**Why this option is correct, why the others are wrong, and when the other options would become correct.**

That is the study method that gave the most value the first time — the same method, now applied from the very beginning: AWS Certified Cloud Practitioner.
