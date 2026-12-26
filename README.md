# Advanced ChatGPT and Codex

A 12-week practicum for experienced ASP.NET developers. Your final task is to decide whether a two-replica claims service can ship, demonstrate the evidence to engineers and explain the business tradeoff to a release manager.

## Start here

1. Read the [fictional case](CASE.md). Keep the answer key closed until week 4. Skim the [capstone](CAPSTONE.md) so you know what evidence to retain.
2. Set aside about five hours per week. Spend 60 minutes on selected reading and OpenAI training, 30 on a prediction and plan, 150 on the lab and 60 on review. Reserve eight hours for week 12.
3. Use ChatGPT, Codex, Git, PowerShell and a supported .NET SDK with ASP.NET Core. No paid API calls are required. Use pasted text or manual source checks if a tool is unavailable. Record substitutions.
4. Save sanitized work in portfolio/NN/ using the [scorecard](ASSESSMENT.md). Keep code in lab/. Start each experiment from a recorded revision. Never include client data, credentials or real deployment targets.

## Weekly checklist

- [ ] [01 · Establish a baseline](weeks/01.md)
- [ ] [02 · Design reusable prompts](weeks/02.md)
- [ ] [03 · Research and defend an architecture decision](weeks/03.md)
- [ ] [04 · Analyze operational evidence](weeks/04.md)
- [ ] [05 · Give Codex a navigable ASP.NET project](weeks/05.md)
- [ ] [06 · Implement a vertical slice with tests](weeks/06.md)
- [ ] [07 · Diagnose a concurrency defect](weeks/07.md)
- [ ] [08 · Review a legacy migration](weeks/08.md)
- [ ] [09 · Coordinate a multi-service release](weeks/09.md)
- [ ] [10 · Build a reusable review workflow](weeks/10.md)
- [ ] [11 · Evaluate and teach the workflow](weeks/11.md)
- [ ] [12 · Defend a release decision](weeks/12.md)

## How to use the books

Within each week's reading hour, spend about 25 minutes on Manning, 20 on the selected O'Reilly sections and 15 on OpenAI training. Use the weekly reading question to guide your skim.

- **Weeks 1-4 and 11.** Richard Davies and Rafael Fischer, [Prompt Engineering in Practice](https://livebook.manning.com/book/prompt-engineering-in-practice). Test how prompt design affects factual accuracy, repeatability and handling of untrusted text.
- **Weeks 5-10 and 12.** Hari Krishnan, [Spec-Driven Development](https://livebook.manning.com/book/spec-driven-development). Apply chapters 1-6 to Northwind. Keep one evolving portfolio/spec.md with rule IDs, sources, approval status and evidence links. If the MEAP numbering changes, follow the weekly topic.
- **Throughout.** Chip Huyen, [AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/). Use the selected sections to design independent checks and interpret results.

For the capstone, keep the original Week 1 prompt unchanged for comparison. Use your revised prompts and specification separately to explain what improved.

## Review milestones

After week 4, defend one numerical and one architectural claim without AI assistance. After week 8, have a fresh session reproduce the tests from your guide. After week 11, freeze the evaluation set. If a checkpoint fails, repair the evidence before relying on it in the final decision.
