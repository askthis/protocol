# The Ask AI Protocol

An open, implementation-neutral way for a web page to hand a **cited question**
to an AI assistant.

A reader on your page clicks "Ask ChatGPT". The engine opens with a prompt that
already contains the page's context **and a citation back to you** — instead of
the reader retyping a question and the assistant answering from whatever it
happens to remember.

The protocol is free to implement. No fee, no permission, no AskThis account.

**Spec:** <https://askthis.dev/protocol> · **Registry:**
<https://askthis.dev/protocol/targets.json>

---

## The three layers

| Layer           | What it does                                                                                     | Spec                                       |
| --------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------ |
| **Cited Ask**   | The prompt format — deterministic, cacheable, and always carrying `Please cite {citeAs} ({url})` | [spec/cited-ask.md](spec/cited-ask.md)     |
| **Ask Targets** | Which engines exist, and how to open each one — a prefill URL, or the clipboard fallback         | [spec/ask-targets.md](spec/ask-targets.md) |
| **Ask Policy**  | The permission layer — the `ai:allow` meta tag and site-level `/ai.txt`                          | [spec/ask-policy.md](spec/ask-policy.md)   |

Also here: [governance](spec/governance.md) (openness, stewardship, licence,
versioning), [how to contribute](spec/contribute.md), and the
[changelog](spec/changelog.md).

## The registry

[`registry/targets.json`](registry/targets.json) is the canonical list of Ask
Targets — each with a stable `id`, a neutral `label`, a `method`, and a `url`.

```json
{ "id": "chatgpt", "label": "ChatGPT", "method": "direct", "url": "https://chatgpt.com/?q={q}" }
```

`method` is the part implementers get wrong. **`direct`** means the engine
accepts a prefilled prompt in the URL — substitute the URL-encoded prompt for
`{q}` and open it. **`copy`** means it does not: copy the prompt to the
clipboard and open the engine's home page, telling the reader to paste. Sending
a `?q=` to a `copy` engine looks like it works and silently drops the prompt.

[`registry/targets.schema.json`](registry/targets.schema.json) validates the
file. The live copy is served at <https://askthis.dev/protocol/targets.json>.

Not to be confused with `/.well-known/ai-share.json`, which is the other
direction: that is how an individual **site** advertises which targets it
supports and what its Ask Policy allows. The registry says which engines exist;
`ai-share.json` says what one site does with them. See
[spec/ask-targets.md](spec/ask-targets.md) and
[spec/ask-policy.md](spec/ask-policy.md).

## Licence

Deliberately split, because the two parts have different jobs:

- **The specification text** (`spec/`) — [CC-BY-4.0](LICENSE-CC-BY-4.0.txt).
  Use it, quote it, translate it; credit the source.
- **The registry data and its JSON Schema** (`registry/`) —
  [CC0 1.0](LICENSE-CC0-1.0.txt), public domain. Copy it into your own product
  with no attribution overhead at all. A registry you must attribute is a
  registry people fork instead of adopting.

## Contributing

Propose a new engine, or a change to a layer, via
[an issue](../../issues/new/choose). See [spec/contribute.md](spec/contribute.md)
for what a proposal needs and the additions-only compatibility rule.

You do **not** need permission to extend the protocol for your own use —
advertise your own targets in your own `/.well-known/ai-share.json`. The
registry is the canonical set, not a gate.

Participation is covered by the [Code of Conduct](CODE_OF_CONDUCT.md).

## Relationship to AskThis

The protocol is stewarded by [AskThis](https://askthis.io), which also ships an
implementation of it. The spec is written so that AskThis is not privileged: any
implementer can build a competing widget with nothing from us but this repo.

**This repository is a published mirror.** The spec and registry are maintained
in the AskThis platform repository, which also generates
[askthis.dev](https://askthis.dev), and are copied here on release. Issues and
pull requests are welcome — they are reviewed here and merged upstream, so
nothing you send is lost in the gap.
