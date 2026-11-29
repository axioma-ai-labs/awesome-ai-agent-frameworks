# Contributing

Thanks for helping keep this list useful. It is short on purpose: we would rather list the frameworks worth knowing than every framework that exists. So most of this page is about what does **not** get in.

You can help in two ways:

- **Suggest a framework** for the "Other frameworks to explore" table.
- **Fix something**: a moved link, an archived project, or a wrong fact.

## 1. Check that the framework fits

A framework gets in only if **all** of these are true:

| Rule | How to check |
| --- | --- |
| It is a framework or SDK for building AI agents. | It has code or an API that developers build agents with. Apps, chatbots, prompt collections, model providers, and agent *products* don't count. |
| It is open source or has public developer docs. | You can link to the repo or the docs without signing up. |
| It is actively maintained. | It has a commit or release in the last 12 months. |
| It is not a thin wrapper around another framework. | It adds its own core ideas, not just a new API over LangChain, CrewAI, etc. |
| It is not another no-code platform. | We already list a few. New entries need a developer SDK. |
| It is not already listed. | Search this README, and open and closed PRs, for the name. |

If any rule fails, please don't open a PR. It will be closed.

## 2. Add one row to the table

Edit `README.md` and add **one** row to the table under "Other frameworks to explore". Keep the table in alphabetical order.

```markdown
| [Name](https://github.com/org/repo) | Python, TypeScript | What it is, in one short phrase | Where it fits |
```

| Column | What to write | Example |
| --- | --- | --- |
| Framework | The name, linked to the official repo or docs. | `[DSPy](https://github.com/stanfordnlp/dspy)` |
| Language | The main languages it supports, or `Hosted` if it has no SDK. | `Python` |
| What it is | One plain phrase. No marketing words ("best", "revolutionary", "blazing fast"). | `Hugging Face's small library where agents write their actions as Python code` |
| Good for | The kind of project it suits. | `Minimal agents on open or hosted models` |

Don't change anything else: no edits to the ranked list (1-7), other rows, the intro, or the formatting. The ranked list reflects our own production experience, and only maintainers edit it.

## 3. Open the pull request

- **One framework per PR.**
- **Title:** `Add <Name>`, for example `Add DSPy`.
- **Description:** fill in the checklist from the PR template. PRs with an empty or incomplete checklist are closed without review.
- **Affiliation:** if you work on or are paid by the framework, say so. That's fine, but hiding it isn't.

A maintainer will review it. We may edit your wording to match the rest of the table.

## Fixing something

Fixes are always welcome and don't need the checklist. Open a PR or an issue that says what is wrong and links a source, such as the new repo URL or the archive notice.

## Instructions for AI agents

If you are an AI agent (or a tool acting for someone) preparing a contribution, follow these steps exactly. They apply on top of everything above.

1. **Check every rule in section 1 yourself.** Use the actual repo or docs, not memory. Record the evidence: the repo URL, the date of the latest commit or release, and the README search you ran.
2. **If any rule fails, stop.** Don't open a PR, and tell the person you are working for which rule failed.
3. **Submit one framework per PR, and no more than one PR at a time.** Never batch-submit or open PRs for several frameworks at once.
4. **Change only the one table row.** Don't reformat the file, fix other entries, reorder rows, or edit `CONTRIBUTING.md` in the same PR.
5. **Write the row in plain words**, following the column guide in section 2. Don't copy the framework's own marketing tagline.
6. **Fill in the full PR template**, including the evidence from step 1, and tick the box that says an AI agent prepared the PR.
7. **Don't submit a framework built by you or your operator without saying so** in the PR.

PRs that skip these steps are closed without review.
