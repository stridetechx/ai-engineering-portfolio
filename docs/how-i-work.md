# How I work

## With clients
1. **Understand the business before the tech.** I start from their documents and their day: spreadsheets, workflow docs, WhatsApp groups. Then I write down what's manual, what's slow and what goes wrong.
2. **Scope and cost in writing.** A scope doc and a cost doc, split into phases with a demo at the end of each. I estimate in development days.
3. **Model the data from their language.** If their process has 23 stages, the system has 23 stages.
4. **Put AI only where judgment is needed.** Rules for what's deterministic, a model for what's editorial or fuzzy (picking clips, reading documents, drafting messages), and a human approval step before anything leaves the building.
5. **Hand over something they can run:** hosted policy pages, review accounts, docs, and a reusable spec for the next similar client.

## With coding agents
I use Claude Code every day as my main development environment.
- **Agent writes, I review.** I own the architecture, the data model and every migration; the agent does the typing, the boilerplate and the first draft of tests.
- **Context on purpose.** Each project keeps decisions, gotchas and conventions written down so the agent doesn't re-ask or regress.
- **Build my own tools when off-the-shelf ones fall short.** See the [creative-suite MCP server](../case-studies/03-creative-suite-mcp-server.md).
- **Verify, don't trust.** Run it, read the logs, check the database. "The agent said it's done" doesn't count as done.

## AI system design checklist
- [ ] What decision does the model make, and why can't a rule make it?
- [ ] Output is schema-validated (Pydantic / Zod), not parsed out of free text
- [ ] Deterministic fallback when the model is down or out of budget
- [ ] Human approval before external side effects (posting, emailing, paying)
- [ ] Access control applied *before* data reaches the model
- [ ] Every external call logged, with its response
- [ ] Cost per run known
