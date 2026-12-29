# Case study critic

A Claude skill that reads your portfolio case study the way a busy hiring manager would, then tells you what to fix first and who to ask for real feedback.

It's for design students and early-career designers. You know your project too well to see what a first-time reader misses, and "tell a clearer story" doesn't say which sentence to change. Every fix here quotes your page, explains what the reader loses, and names a specific change.

## What you get

1. What a reader would remember after 90 seconds
2. Up to three fixes, most important first
3. What works and should stay
4. Questions only you can answer
5. Up to three people to ask for real feedback, with a question for each and a message to send

See it on two real case studies: [Slack](examples/slack.md) and [Nest](examples/nest.md).

## Install

For Claude Code:

```
git clone https://github.com/BraydenWis05/case-study-crit.git ~/.claude/skills/case-study-critic
```

Then share a link, PDF, screenshots or text:

> Critique my case study for a product design role: https://…

Finding named people needs web search. Without it, you get the kind of person to look for and the search to run.

## What it won't do

- Give a score or predict whether you'll be hired
- Invent metrics, quotes, outcomes or people
- Contact anyone for you
- Review visual style, whole portfolios or résumés, or write a case study from scratch

## How it decides

Seven [criteria](references/criteria.md), each tied to a design principle. The [research notes](references/research.md) list the sources, their limits, and which rules are judgment calls.

## Status

This is a first draft. It hasn't yet been compared with critiques from experienced designers. It's ready when it finds at least two of the top three problems those designers name on each page.
