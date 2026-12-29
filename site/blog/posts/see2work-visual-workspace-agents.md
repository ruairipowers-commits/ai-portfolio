---
date: 2026-12-29
slug: see2work-visual-workspace-agents
short: "Agents on visual work: See2Work"
categories: [Evaluation, Agents, Human in the loop]
tags: [benchmarks, visual agents, multimodal, rubric grading, llm judges, AutoPublished]
audience: [CTOs and heads of technology, Heads of data, Operations leads, "Risk, compliance and legal", AI and ML engineers]
section: AI insight
---

# See2Work: The Best AI Agents Pass Most Checks on Visual Work but Finish Few Tasks

See2Work is a new benchmark that asks AI agents to look at images and video and turn them into finished professional work. The best of nine agent setups passed 68.9% of the individual checks but met every requirement on only 11.7% of tasks. If you are weighing agents for work that starts from something seen, the second number is the one to plan around.

<!-- more -->

## What it is

[See2Work](https://huggingface.co/papers/2612.39200) (arXiv 2612.39200, 23 December 2026) is a new evaluation suite that asks an AI agent to look at images or video, make professional judgments, and produce a finished work product. I couldn't open the paper itself for this post, so the figures below come from the [OpenTrain AI listing](https://www.opentrain.ai/papers/see2work-benchmarking-working-agents-in-realistic-visual-workspaces--arxiv-2612.39200/) and reports by [AI Weekly](https://aiweekly.co/alerts/see2work-benchmark-top-agent-claude-opus-55-completes-just-117-of-120-visual) and [remio](https://www.remio.ai/articles/see2work-benchmark-tests-ai-work-deliverables), which agree with each other.

The part I care about is the scoring, because it reports two numbers for each agent: the share of rubric checks passed and the share of tasks where every check passed. Across nine model-and-harness setups the first ranged from 46.3% to 68.9% and the second from 2.5% to 11.7%. The best setup, built on Claude Opus 5.5, fully completed 14 of the 120 tasks; the runner-up, built on GPT-6-Astra, passed 66.7% of checks and completed 10.0% of tasks.

The 120 tasks cover nine occupations and 24 scenarios, with human reviewers checking the evidence and rubric behind each one. Grading combines validity checks and a content assessment with two agents testing whether the output works, and a stronger model settles disagreements between judges.

The authors conclude that there is “a substantial gap between partial fulfillment and complete delivery of professional work.” AI Weekly reports the authors are affiliated with USTC and ByteDance. Two things the sources I read don't give: the list of nine occupations and the names of the other seven setups. And as of late December 2026 the OpenTrain listing reports no maintained code yet and found no verified repos or datasets, rating the paper “context only.” Cost and time per task aren't reported in what I read either.

## Why it matters beyond AI labs

My view is that the gap matters most wherever work starts from something seen and ends in something someone signs. A few places I'd expect it to bite (my examples, not the benchmark's):

- **Financial services:** reading chart images and scanned documents into a summary or a checklist.
- **Industrials and logistics:** turning site photos or video into an inspection note, where one missed defect makes the note wrong however good the rest is.
- **Professional services:** building a deliverable from screenshots, slides and scans that a person would otherwise read by hand.

In each, one wrong number or missed item usually means the whole deliverable goes back.

### Worked example: investment operations (hypothetical)

Imagine an investment operations team that receives a batch of chart screenshots and a scanned term sheet. The team wants an AI agent to read the charts, extract key metrics, cross-check them against the term sheet, and produce a one-page summary ready for sign-off.

A 69% rubric pass rate might sound encouraging, but if any single number is wrong the entire page fails quality control. On See2Work, even the best setup delivered a complete task only 11.7% of the time, and the weakest 2.5%. Most outputs would still need a person to find the missing or incorrect element. So the cost question is review time, not generation time: if checking a nearly-right page takes as long as writing it, the agent saved nothing. I don't know that ratio for any real task, and the benchmark doesn't report it.

So I'd use agents here as first drafters with a named person signing off, and I'd budget the reviewer's time, not the agent's, as the cost of the process.

## What I'd watch out for

1. **Partial output that looks finished** – A model may pass all rubric checks except one critical requirement. Human reviewers might overlook this, especially under tight deadlines.
2. **Model-based grading blind spots** – The benchmark uses LLM judges and a stronger adjudicator; these models can share the same limitations as the agents they evaluate.
3. **Benchmark drift and errors** – Epoch AI notes that about 10% of OSWorld tasks had serious errors, which is not unusual for AI benchmarks. If See2Work contains similar issues, reported pass rates could be misleading.
4. **Which number a vendor quotes** – For the two best setups, the rubric pass rate is six to seven times the complete-task rate (68.9% against 11.7%, and 66.7% against 10.0%). When someone cites a score, ask which one it is.
5. **Governance gaps** – Before a visual-derived deliverable is used operationally, there should be human sign-off, an evaluation of the agent on your own tasks, and logging of what the agent saw. These map to [the governance standard](../../blog/posts/governance.md).

remio makes the same point from the buyer's side: ask how much verification remains after the agent finishes, and read any benchmark score alongside the review effort it implies. It also notes the results come from single runs and nine domains, so they are not a universal failure rate.

## What I'd try next

If I were testing visual agents on my own examples, I would:

1. **Run multiple trials per task** – The See2Work evaluation used single runs for each model-task pair. I'd repeat each task a few times to see how much the result moves.
2. **Write ten tasks of my own** – Build a small set from public or synthetic material (chart images, a mock term sheet), each with a rubric where one wrong number fails the task, and measure complete-task rate rather than checks passed.
3. **Time the review** – For each output, time how long it takes me to find and fix what's wrong, against how long the same page takes to write from scratch. That ratio decides whether the agent is worth using.
4. **Keep OSWorld as context, not a comparison** – [Epoch AI's analysis of OSWorld](https://epoch.ai/publications/what-does-osworld-tell-us-about-ais-ability-to-use-computers) shows its tasks are mostly short (most need fewer than ten steps) and graded on the final machine state, and top models went from under 10% to almost 70% on it. remio says the two evaluations are not directly comparable, so I wouldn't read one score against the other.
5. **Wait for the code and data** – Once the code and data are released I'd rerun a handful of its tasks myself before quoting its numbers further.

My own rough line, a guess rather than anything from the benchmark: if complete-task rates on my tasks got above about 30% and checking took well under half the writing time, I'd let an agent take a larger share of the drafting. Below that, it stays a first-draft tool with a person deciding.

What would change my mind: the code and data released, repeat runs showing the same gap, and a complete-task rate that holds up on tasks I wrote myself.

*Drafted with AI agents: a local model on my own server wrote the first draft from a topic my scout found, Claude reviewed and edited it, it passed every automated check, and I approved it for publishing.*
