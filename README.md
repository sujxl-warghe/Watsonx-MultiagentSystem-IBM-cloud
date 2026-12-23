# MDM Study Assistant

A multi-agent RAG system built on **IBM watsonx Orchestrate** that helps students prepare for their MDM subject using their own course material.

## Problem Statement

During our 3rd Semester, many students used ChatGPT to prepare and wrote its answers directly in the exam. The answers did not match our syllabus and had no references from our study material. Teachers did not give marks for them, and some students got a backlog.

## Solution

The student selects a semester and asks a question. A router agent forwards it to that semester's RAG agent, which explains the topic from the uploaded notes and points to the source.

## Agents

| Agent | Role | Knowledge Base |
|---|---|---|
| MDM Router Agent | Forwards questions to the selected semester | None |
| MDM Sem 3 RAG Agent | Retrieves and explains Sem 3 content | Sem 3 notes |
| MDM Sem 4 RAG Agent | Retrieves and explains Sem 4 content | Sem 4 notes |

## Architecture

```
Student → Selects semester → Asks question
                  ↓
            Router Agent
             ↙        ↘
      Sem 3 Agent   Sem 4 Agent
           ↓             ↓
      Sem 3 Notes   Sem 4 Notes
             ↘        ↙
        Answer with source
```

## Technology Used

- IBM watsonx Orchestrate
- IBM Cloud
- GPT-OSS 120B (OpenAI, via Groq)
- Retrieval-Augmented Generation (RAG)

## How to Use

1. Open the MDM Router Agent.
2. Select 3rd Sem or 4th Sem.
3. Ask a question, for example "Define Raspberry Pi".
4. Read the answer and verify it with the linked source.

## Limitations

- Answers may vary with the wording of a question, so verify them.
- Page numbers are not always shown.
- This is a learning tool, not for use during exams.

## Future Scope

- Web and mobile access
- Hindi and Marathi explanations
- Quizzes and important questions
- 2, 5 and 10 mark answer formats
- Teacher review of study material

## Author

**Sujal Warghe**, 3rd Year (Section A)
Instructor: Mr. Mario