# AI Parking Complaint Assistant

A Make.com workflow that reads a parking complaint, finds an approved answer and saves a reply as a Gmail draft. A person decides what happens next.

**Status: prototype, switched off.** No parking company uses it. It has only been tested with invented complaints and emails I sent to myself.

![The workflow in Make.com after a complete run on 15 December 2026](images/make-workflow.png)

## The problem

I worked as a team leader in parking operations and answered complaints by hand. The same questions came back again and again, but each one still needed the right rule and a reply.

## How it works

```mermaid
flowchart LR
  A[New email in Gmail] --> B[OpenAI picks<br>1 of 9 categories]
  B --> C[(Supabase finds an<br>approved answer)]
  C -->|found| D[OpenAI writes a reply<br>from that answer]
  C -->|not found| X[The workflow stops]
  D --> E[Draft in Gmail]
  E --> F{A person edits,<br>sends or deletes}
```

| Step | What happens |
|---|---|
| 1. Intake | Gmail gives the workflow one unread email |
| 2. Classification | OpenAI returns one of nine fixed categories, and nothing else |
| 3. Lookup | Supabase searches the approved answers for that keyword and returns the first match |
| 4. Reply | OpenAI writes a reply in the customer's language, from the approved answer only |
| 5. Draft | Gmail saves the reply as a draft. The workflow has no step that sends |

The lookup uses keywords, not vector search. With 25 answers and nine categories, a wrong result is easy to trace to one row. I explain the choice in [this article](https://sohail.digiparat.com/en/insights/keyword-or-vector-search/).

## What is in this repository

| File | Content |
|---|---|
| [`workflow/modules.json`](workflow/modules.json) | Settings of the five modules, without connections |
| [`workflow/prompt-1-classify.md`](workflow/prompt-1-classify.md) | The prompt that chooses the category |
| [`workflow/prompt-2-reply.md`](workflow/prompt-2-reply.md) | The prompt that writes the reply |
| [`workflow/approved-answers-table.md`](workflow/approved-answers-table.md) | The columns of the Supabase table |
| [`tests/classification-25-dec-2026.md`](tests/classification-25-dec-2026.md) | Ten test complaints with results |

The workflow itself lives in Make.com, so there is no program to install. To rebuild it, create the five modules in this order, add your own connections and fill the table with your own approved answers.

## Tests

| Test | Result |
|---|---|
| Complete run, 15 December 2026 | All five modules finished, from email to draft |
| Classification with today's model, 25 December 2026 | 10 of 10 invented complaints got the expected category |
| Complete run with today's model | Not done yet |
| Accuracy and time saved | Not measured |

A workflow can also break while nobody touches it. On 15 December 2026 the first run failed because OpenAI had retired the model:

![Make.com error: the model gpt-4-turbo has been deprecated](images/retired-model-error.png)

## Known limits

- Only 4 of the 9 categories have an approved answer: payment, signage, handicap and registration. For the other five the workflow stops without a draft and without a message.
- It does not pass a case on to a person by itself. Someone must look in the inbox.
- There is no error handling. If a service fails, the run stops.
- The whole email text is sent to OpenAI. Real use would need less data in each call and a data processing agreement.

## Next steps

1. Approved answers for the five missing categories
2. A route for complaints without an answer
3. A scored test with 30 complaints
4. A complete run with today's model

## Who did what

**Babar Sohail:** the idea, the workflow and its rules, the prompts, the setup in Make.com, the approved answers and test runs. AI assistants helped while I built it.
**Claude (AI):** repaired the workflow in December 2026 with my approval. It changed the AI model, rebuilt the table of answers and ran the tests of 25 December.

**Technologies:** Make.com, OpenAI API, Supabase, Gmail

[Full case study](https://sohail.digiparat.com/en/ai-parking-complaint-assistant/) | [Portfolio](https://sohail.digiparat.com/en/)
