<p align="center">
  <img src="assets/cover.svg" alt="Handoff Support Agent: AI that answers fast, and knows when to ask a person" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20production-2DD4BF?style=flat-square" alt="Status: in production" />
  <img src="https://img.shields.io/badge/type-case%20study-A78BFA?style=flat-square" alt="Type: case study" />
  <img src="https://img.shields.io/badge/stack-Node.js%20%C2%B7%20PostgreSQL%20%C2%B7%20OpenAI%20%C2%B7%20RAG-60A5FA?style=flat-square" alt="Stack" />
</p>

> An AI agent that answers routine customer questions in minutes and passes the sensitive ones to a person. This repository is a write-up: the code, prompts and data belong to the company where it runs.

## At a glance

| | |
| --- | --- |
| **Problem** | Buyers ask technical questions before they buy, and slow answers can cost the sale. |
| **Solution** | An agent that drafts answers from the company's own product information, checks them with rules written in code, and hands off what it can't confirm. |
| **Result** | Customer response time down by **more than 80%**, with the team still in charge of sensitive answers. |
| **My role** | Idea, solution design and integrations, with AI-assisted development. |
| **Stack** | Node.js, Express, PostgreSQL, OpenAI API, retrieval-augmented generation (RAG). |

## How it works

```mermaid
flowchart LR
    Q([Customer question]) --> R[Retrieve context<br/>product documents, listings,<br/>past team corrections]
    R --> D[LLM drafts a reply]
    D --> C{Rule checks<br/>in code}
    C -- passes --> P([Reply published])
    C -- unconfirmed cost,<br/>sensitive pricing --> H[Person reviews]
    H --> P
    H -. correction .-> K[(Team corrections)]
    K -.-> R
```

1. **Retrieve.** For each question, the agent searches product documents, listings and earlier corrections from the team.
2. **Draft.** A language model writes a reply using only that context.
3. **Check.** Before anything goes out, rules written in plain code inspect the draft. They don't depend on the model behaving well.
4. **Publish or hand off.** Routine answers go out. Anything the rules can't confirm goes to a person.
5. **Learn.** When the team corrects an answer, the correction becomes context for future replies.

## Guardrails

The hardest design question was not how to answer, but when to stay quiet.

- **Unconfirmed shipping costs always go to a person.** An early version filled the gap with a plausible cost nobody had confirmed. It sounded right, which is exactly the risk.
- **Selected pricing questions go to a person.** Prices that depend on details the agent can't verify are never quoted automatically.
- **Rules live in code, not in the prompt.** A prompt can be ignored; a check in code can't.
- **People keep the last word.** Corrections from the team flow back into the agent's context, so the same mistake doesn't repeat.

## What I learned

- Most questions are routine. Automating those frees the team for the ones that need judgment.
- An answer that sounds reasonable is not the same as an answer that is confirmed. The rules exist for that gap.
- Measure against the old way of working before anyone depends on the new one.

## About this repository

This is a case study. To protect the company's data, it contains no source code, prompts, customer messages or business figures beyond the result above. I'm happy to walk through the design in a call.

---

**Cristopher Benítez** · [LinkedIn](https://www.linkedin.com/in/cristopher-benitez) · [GitHub](https://github.com/CristopherB14)
