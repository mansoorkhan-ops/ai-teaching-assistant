# AI Teaching Assistant (ElevenLabs voice agent)

A voice + chat agent built with **ElevenLabs Agents** as a teaching assistant for my master's elective *AI-driven Product & Leadership* at Cologne Business School, where I'm a guest lecturer.

![Agent configuration](agent-config.jpg)

## The problem
Most student questions are repetitive: session times, materials, assignment format, deadlines. A few need the lecturer personally: grades, extensions, personal circumstances. I wanted students to get instant answers, and to only be pulled in when human judgement is genuinely needed.

## What it does
- Answers questions on course content, logistics and assignments, in voice or text, in English or German
- Helps students understand concepts, but **won't write graded work** for them
- **Escalates to me** for grades, extensions, personal/health matters, academic integrity, complaints, or anything not in the course materials
- On escalation it collects the student's name, CBS email and a one-line summary, and tells them I'll follow up by email

![Escalation demo](escalation-demo.jpg)
*A student asks for an extension because they were ill: the agent doesn't promise anything, explains the lecturer decides, and collects the details for follow-up.*

## How it's built
| Part | Setup |
|---|---|
| Platform | ElevenLabs Agents (voice + chat) |
| Voice | Eric – smooth, trustworthy |
| LLM | DeepSeek Flash 4.1, temperature 0.2 (consistent, low-variance answers) |
| Prompt | Role, scope, hard rules, escalation policy, tone – see [`system-prompt.md`](system-prompt.md) |
| Knowledge | RAG enabled for course materials (syllabus, schedule, assignment briefs); the prompt forbids inventing dates or rules |
| Data collection | `escalated_to_lecturer`, `escalation_reason`, `student_email`, `question_topic` |
| Evaluation | *Answered from course materials* · *Escalated correctly* (auto-scored after every conversation) |

## Product decisions
- **Human-in-the-loop by design:** the agent's job is to absorb routine questions, not to make decisions that need judgement or empathy.
- **Honesty over helpfulness:** "I don't know, I'll pass it on" beats a confident wrong deadline.
- **Measurable quality:** every conversation is auto-evaluated on two criteria, and escalations are captured as structured data, so I can review where students struggle (`question_topic`) and tune the prompt or materials.
- **Voice-first answers:** 2–4 sentences, then offer more detail.

## Next steps
- Connect escalations to an [n8n workflow](https://github.com/mansoorkhan-ops/meeting-notes-ai-agent) that emails me a daily digest
- Load the full course materials into the knowledge base and a set of regression tests for common questions
