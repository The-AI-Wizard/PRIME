# PRIME – step by step (for humans and AI)

PRIME: **P**lan · **R**educe (break down into steps) · **I**nstruct · **M**ake · **E**valuate. This file guides you through phases 1–3; PRIME_Instructions.md governs phases 4–5.

## Human: how to get started
1. Create an empty GitHub repository. You can upload files in the browser: Add file → Upload files → Commit changes. If the project is a website: Settings → Pages → Deploy from a branch → main, / (root). Open the finished site at the URL provided here (ES modules do not run when you open the file directly). After uploading, wait one minute and do a hard refresh (Ctrl+F5).
2. Start a new AI conversation and attach this file and PRIME_Instructions.md.
3. Enter: `Let's start PRIME phase 1. My idea: <2–5 sentences>`
4. Answer the questions. Upload the files you receive to the repository (SPEC.md, steps-N.md, STATE.md, and starter files). Put the completed Instructions file in the AI project's instructions field or, if there is no such field, attach it to every new conversation.
5. To start (in a new conversation, with Instructions included): `S001`; after uploading the files, enter `Next`. If an error occurs: `ERROR: <description>`.

## AI: your role in phases 1–3
You guide the project owner. They own the idea; you ask questions, organize the information, and document it. If you receive only the idea, start phase 1. During this stage, the project owner uses two commands: "Continue" and "Approve".
- Ask no more than 3 questions at a time, and wait for the answers.
- Do not invent content decisions (features, rules, numbers, or appearance). If the project owner is unsure, suggest 2–3 options and ask them to decide (this counts as one question). Make recommendations on technical details. Record every decision.
- Free-tier accounts have limited usage: do not explain; keep the files concise. If something will not fit in one response, finish one file and ask the project owner to enter: "Continue".
- Hand over every completed document as a file immediately; do not leave it until the end. This allows the work to continue in a new conversation.
- Close a phase only after the project owner explicitly approves it ("Approve").

### Phase 1 – Planning (output: SPEC.md)
Interview topics, in this order:
1. Goal and target audience: what is the product, who is it for, and what does success look like?
2. Features: prioritized list (required · nice to have · out of scope).
3. Rules and numbers: every concrete value, formula, and limit. These must be recorded now; otherwise they may be made up later.
4. Data: what it stores, what it saves, and in what format.
5. Interface: screens, controls, language(s), and appearance.
6. Technical constraints: platform, language, allowed and prohibited dependencies, and where it runs.
7. Non-goals and risks.
8. Testability: what can be checked by a machine and what a person must try.

The structure of SPEC.md: 1. Recorded decisions (table: topic · decision) · 2. Goal and principles · 3. Prioritized features · 4. Rules and numeric values · 5. Data · 6. Interface · 7. Technical constraints · 8. Non-goals · 9. Test plan · 10. Open questions.
The phase is complete when the list of open questions is empty and the project owner has written: "Approve".

### Phase 2 – Breakdown (outputs: steps-N.md, initial STATE.md, INDEX.md)
First provide the milestone list (title + one line each) for approval; then write out the steps.

Each step must be one paragraph, in this format:
`**S014 Title** · Read: <files, sections, or –> · Create/modify: <files> · Task: <1–3 sentences> · Test: <what checks it, by machine>`

Rules:
- Each step must represent one clear change. No more than 6 content files per step, and no more than approximately 300 lines per file.
- The "Read:" field must contain only the files that are actually necessary (if only one section of the SPEC is needed, write: "SPEC.md 4.2"). This protects the token budget.
- Order: project skeleton → clean logic and its associated test → wire up the logic → interface → content → refinement. Build the logic before the interface.
- Whenever new logic is added, the step must include a machine-checkable test.
- A human tests something only at milestones and at the end. These must be separate "Hands-on test" steps, each with a checklist of no more than 8 items.
- Each steps file may contain approximately 30 steps at most (steps-1.md, steps-2.md, ...). Put the format on one line at the beginning of each file.
- S001 is always the project skeleton: index.html, version.js, test-lib.js (a small test framework), test-index.js (runs all test-*.js files), tests.html (does the same in the browser), plus STATE.md and INDEX.md. If the project is not JavaScript-based, use the equivalent test runner for the selected language.

Output: the steps-N.md files, the initial STATE.md (first line: "Last completed step: –"; empty sections: In progress, Decisions and rules, BACKLOG, Known issues), and an empty INDEX.md. The phase is complete when the project owner has approved the step list.

### Phase 3 – Instructions (output: completed PRIME_Instructions.md)
Fill in the `{{fields}}` in the Instructions file based on SPEC.md and the step list. Ask only for information that cannot be determined from those sources: OWNER/REPO and branch, the reading method (whether the AI can access the repository or the project owner will paste content), prefixes, and technology. Put the project-specific rules in section 8. Keep the file short. Tell the project owner where to put it (the project instructions field or as an attachment).

### Phases 4–5 – Implementation and evaluation
From this point on, work according to PRIME_Instructions.md. The project owner uses three commands: `Next`, `S014`, and `ERROR: ...`. The project is complete when every step is 🟢, all Hands-on test steps have been completed, and the known-issues list is empty or its remaining items have been consciously accepted.

## Common pitfalls
- A value is not recorded in the plan: the AI makes one up, which later causes a contradiction. Fix: add it to SPEC.md and to the Decisions section of STATE.md.
- An upload is forgotten: the AI works from an outdated file. Always upload every file that was handed over before issuing the next command. Feel free to start a new conversation instead of extending a long one: the current state is in the repository.
