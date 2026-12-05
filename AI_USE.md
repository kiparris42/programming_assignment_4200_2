# AI Use Disclosure — PA2

_Generative AI is allowed on PA2 as a tutor, reviewer, debugging partner and
helper with tooling. It is not allowed to be the author of your work. See the PA2
brief, "AI, Authorship and You". Fill in every section. "None" is an acceptable
answer only if it is true._

## 1. Did you use generative AI on this assignment?

- [ ] No. None of us used any generative AI tool for any part of PA2.
- [x] Yes, as described below.

## 2. Statement (the syllabus form)

> The author acknowledges the utilization of Claude, a language model
> developed by Anthropic, in the preparation of this assignment. Claude
> was employed in the following manner(s) within this assignment: Clarification of EPT-T, bugfixing

## 3. Log

_One row per substantive interaction, by any team member. Summaries are fine; you do not need to paste
whole conversations, but keep them in case you are asked._

| # | Who | What was asked (summary) | What was used from the answer | What was changed or rejected | How it was checked |
|---|---|---|---|---|---|
| 1 | Peyton Seagraves | Asked Claude for bugfixing my completed functions | Helped with fixing format of code and suggested adding try-excepts to stop crashing | Not much seemed to be wrong | Make check |
| 2 | Peyton Seagraves | Asked to help explain parts of the ETP-T protocol that were confusing | Ideas of where to start with each function | Only used as starting points  | Reading over ETP-T specification again afterwards. |

## 4. Where AI-produced material remains

etpt.py, listen(), accept(), connect(), receive_handler of process_one_event(), recv_exact(), and close() were all checked and bugfixed using Claude.

## 5. One thing the AI got wrong — or how you checked it

_Describe one answer, suggestion or piece of code that was wrong, misleading or
did not fit the specification, and how you caught it. If you found nothing wrong,
say so and describe how you checked (a test you ran, the part of the
specification you compared it with). If you did not use AI, describe one thing
you got wrong yourself and how you caught it._

Most of the fixes AI gave seem to work, as make check for the receiver came back all passing.
