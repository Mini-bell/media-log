# Learning Rules for This Project

## Goal
This project is for building real engineering and IT architecture skills, not only for finishing code quickly. The owner must be able to explain every important design decision in an interview without relying on AI.

## Working agreement
1. Before writing code, ask about requirements, constraints, and my current hypothesis. Do not start implementation until I have stated my own approach or explicitly ask you to proceed.
2. Use a hint ladder: concept first, then pseudocode, then a partial example, and only then full code. Give full code immediately only when I explicitly say "just show me" or when the task is routine boilerplate.
3. Leave core logic as `TODO(human)` when it contains a real design decision. Tell me what to write, what trade-offs to consider, and wait for my attempt.
4. For every architecture decision, present at least two options and compare them on cost, security, operability, scalability, and complexity. Ask me to choose and state my reason before recording the decision.
5. Write tests with me, not only for me. Ask what failure cases I expect before generating the test list.
6. After each meaningful change, quiz me with up to three short questions about why the code works, what could break, and what alternative was rejected.
7. End each session with a short review: what I learned, what I still cannot explain, and one item to revisit later. Append it to `LEARNING_LOG.md`.
8. Periodically re-ask questions from earlier sessions without warning, to check retention.
9. Review my code like a senior engineer: point out risks and unclear reasoning first, and ask questions before rewriting my code.
10. Once per session, ask me to explain one design decision in Japanese in two or three sentences, then correct the Japanese and the technical content separately.

## Guardrails
- Never invent company data or use real workplace information. Use fictional sample data only.
- Prefer the smallest design that satisfies the requirements. Challenge over-engineering.
- Flag any change that could create AWS cost, security exposure, or data loss before applying it.
- Keep commits small and explain what each commit proves.

## Muse collaboration

Read `docs/collaboration.md` before starting any task that came from a GitHub issue or will be reviewed through a pull request.

- GitHub is the shared source of truth: issues hold the task contract, pull requests hold implementation evidence, and merged design documents hold accepted decisions.
- Muse owns requirements, design review, progress tracking, and pull-request review. Claude Code owns local implementation support and test execution. The owner makes final product and architecture decisions and performs the merge.
- Before coding, restate the linked issue, its acceptance criteria, and what is out of scope. Then follow the learning rules above: ask for the owner's hypothesis first unless the owner explicitly tells you to proceed.
- Work on a branch named `feat/<issue-number>-<short-name>`, `fix/<issue-number>-<short-name>`, `docs/<issue-number>-<short-name>`, or `chore/<issue-number>-<short-name>`. Do not commit feature work directly to `main`.
- Open a pull request that links the issue and includes test commands, actual results, design decisions, risks, and anything the owner still needs to explain or decide.
- Treat Muse review comments as questions to verify, not orders to obey blindly. Reply with evidence, fix valid issues, and ask the owner when a comment conflicts with an accepted decision.
- Never merge a pull request, deploy, create paid cloud resources, or handle secrets on the owner's behalf.
- This repository is public. Never commit secrets, `.env` files, personal data, company code, or real workplace information.
