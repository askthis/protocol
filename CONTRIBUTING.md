# Contributing

Two kinds of proposal, one rule.

**The rule: additions only.** Within a major version, nothing that already works
may stop working. A new engine, a new optional `ai:*` type, a new optional field
— all fine. Changing the meaning of an existing field is not; that needs a new
major version and a migration note.

## Proposing an engine (an Ask Target)

Open an issue with the **Engine Proposal** template. It needs:

- **A stable `id`** — short, lowercase, and never changing afterwards. Consumers
  store it.
- **A neutral, factual `label`** — the engine's own display name, with no
  marketing claim attached. "Perplexity", not "Perplexity — the answer engine".
- **The `method`, and evidence for it.** Either a prefill URL with `{q}` where
  the prompt goes, **or** confirmation that it needs the `copy` fallback.

**Please actually test the prefill.** Several engines accept a `?q=` parameter,
open normally, and silently ignore it — the tab opens, the box is empty, and it
looks like the implementer's bug. That is exactly why `gemini`, `copilot` and
`deepseek` are `copy` in the registry. Paste the URL into a fresh browser
profile and confirm the question is really in the input before proposing
`direct`.

## Proposing a spec change

Say which layer it affects (Cited Ask, Ask Targets, or Ask Policy), why it is
needed, and how existing implementations stay unaffected. A change that cannot
answer the third point is a major-version proposal — still welcome, but it will
be held for one.

## What gets rejected

- **Ranking, scoring or endorsement in the registry.** It records what exists
  and how to open it. It does not say which engine is better — that is the
  neutral-values rule, and it is what makes the registry safe for competitors to
  adopt.
- **An `id` that encodes a version or a company reorg** (`chatgpt-4`,
  `bing-copilot`). Ids outlive both.
- **Anything that requires an AskThis account to implement.**

## How this repository works

It is a **published mirror**. The spec and registry are maintained in the
AskThis platform repository, which also generates
[askthis.dev](https://askthis.dev), and copied here on release. So:

- **Issues and pull requests are read and reviewed here**, then merged upstream
  and mirrored back. Nothing sent here is lost.
- **A merged PR will not show as merged on your branch** — the change lands
  upstream and returns in the next sync. You will be credited in the changelog.

If that ever becomes the wrong trade-off, the fix is to make this repository the
source of truth and generate the site from it.

## Not sure it's a proposal?

Open an issue anyway, or email
[hello@askthis.io](mailto:hello@askthis.io). A question that turns out to be a
spec ambiguity is worth more than a well-formed proposal.
