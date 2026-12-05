# AI Use Disclosure — PA2

_Generative AI is allowed on PA2 as a tutor, reviewer, debugging partner and
helper with tooling. It is not allowed to be the author of your work. See the PA2
brief, "AI, Authorship and You". Fill in every section. "None" is an acceptable
answer only if it is true._

## 1. Did you use generative AI on this assignment?

- [ ] No. None of us used any generative AI tool for any part of PA2.
- [x] Yes, as described below.

## 2. Statement (the syllabus form)

> The authors acknowledge the utilization of Claude, a language model developed by Anthropic, and ChatGPT, a language model developed by OpenAI, in the preparation of this assignment.
>
> Claude was employed for clarification of the ETP-T protocol and debugging assistance.
>
> ChatGPT was employed for tutoring on networking concepts, recalling Python syntax, and troubleshooting in accordance with the assignment's AI usage guidelines.

## 3. Log

| # | Who | What was asked (summary) | What was used from the answer | What was changed or rejected | How it was checked |
|---|---|---|---|---|---|
| 1 | Peyton Seagraves | Asked Claude for clarification of ETP-T concepts and debugging assistance | Explanations and suggestions for improving completed functions | Reviewed suggestions and made necessary adjustments | ETP-T specification and `make check` |
| 2 | Peyton Seagraves | Asked Claude for help understanding implementation requirements | General guidance and starting points | Applied guidance as appropriate | Specification review and testing |
| 3 | Repository owner (kiparris42) | Used ChatGPT for tutoring on networking concepts, implementation planning, and recalling Python syntax | Conceptual explanations, Python syntax reminders, and debugging guidance | Independently implemented and tested functionality | Local tests, specification review, and `make check` |
| 4 | Repository owner (kiparris42) | Asked ChatGPT to troubleshoot measurement and packet-capture commands | Corrected commands and troubleshooting steps | Changed commands when initial attempts failed| Completed 72 measurement runs and verified packet capture |

## 4. Where AI-produced material remains

etpt.py, listen(), accept(), connect(), receive_handler of process_one_event(), recv_exact(), and close() were all checked and bugfixed using Claude.

ChatGPT-assisted Markdown tables contributed to evidence/ANALYSIS.md.

## 5. One thing the AI got wrong — or how you checked it

_Describe one answer, suggestion or piece of code that was wrong, misleading or
did not fit the specification, and how you caught it. If you found nothing wrong,
say so and describe how you checked (a test you ran, the part of the
specification you compared it with). If you did not use AI, describe one thing
you got wrong yourself and how you caught it._

Most of the fixes AI gave seem to work, as make check for the receiver came back all passing.

ChatGPT initially suggested capturing packets directly to evidence/pa2-capture.pcap using sudo tshark, but the command failed with a permission error. We corrected this by capturing to /tmp/pa2-capture.pcap, moving it into the evidence directory, and fixing its ownership.

We verified the resulting capture file existed and confirmed that the 16 KiB transfer succeeded by comparing the original and received files with cmp. We also ran the official self-check, which passed all execution tests.