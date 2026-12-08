# Finding the engineering repo's domain docs

How this plugin finds the engineering repo's glossary and decision records. It follows the layout the `mattpocock-skills` use (checked against v1.3.2), so both sets of skills read the same files in any repo. The same file is bundled with every skill that reads the glossary; keep the copies identical.

## 1. Find the repo

`glossary` in `.claude/monterro.json` is a path relative to the product repo. It names either the glossary file or the engineering repo's root folder.

- It names a folder: that is the engineering repo.
- It names a file: the engineering repo is the nearest folder above it that holds `.git`, `CLAUDE.md`, `AGENTS.md` or `docs/agents/`.
- It is `null`, or the folder cannot be read (the repo is not in the session, the path is wrong): the docs are **unreachable**. Stop here. Section 4 says what each skill does.

## 2. Find the glossary, in this order

Stop at the first that matches.

1. **The repo's own pointer.** `docs/agents/domain.md` exists: read it and use the paths it names. It wins over everything below, and over a file path in the config that disagrees with it. If they disagree, say so in one line and suggest re-running setup. The repo's `CLAUDE.md`, or `AGENTS.md` where there is no `CLAUDE.md`, may carry an `## Agent skills` block pointing at this file.
2. **The configured file.** `glossary` names a file and it exists: that file is the glossary.
3. **Multi-context.** `GLOSSARY-MAP.md` at the repo root. It lists the contexts, each with a link to its own `GLOSSARY.md` (typically `src/<context>/GLOSSARY.md`), and how they relate. Read the map, then only the context glossaries the ticket or question touches. If it is unclear which context applies, ask the person; a skill that never asks reads every context the map lists and names the ones it read.
4. **Single-context.** `GLOSSARY.md` at the repo root.
5. **Legacy names.** `CONTEXT-MAP.md` or `CONTEXT.md` at the repo root, from before upstream renamed them. Read them exactly as `GLOSSARY-MAP.md` and `GLOSSARY.md`. Never rename them. This plugin only reads the engineering repo; renaming is offered by engineering's own setup.
6. **No glossary yet.** The repo is readable and none of the above exists. This is a normal state: glossaries are created lazily, when engineering resolves the first term. Proceed silently. Do not flag it, do not suggest creating one, and do not treat it as unreachable.

The legacy name is looked for at the root of the engineering repo only. The product repo's `context_file` is often also called `CONTEXT.md`; it is the product reference and never a glossary.

## 3. Find the decision records (ADRs)

Only for a skill that reads them.

- Wherever `docs/agents/domain.md` says, otherwise `docs/adr/` at the repo root for system-wide decisions.
- In a multi-context repo, also `src/<context>/docs/adr/` for each context being touched. Read both.
- None is a normal state. Proceed silently.
- Where something the skill proposes contradicts an ADR, say so in as many words ("Contradicts ADR-0007, but ...") and never override it silently.

## 4. The three states, and what they mean

| State | Vocabulary source | What to do |
|---|---|---|
| **Read** | The glossary or glossaries from section 2 | Use the terms as defined. A term the ticket needs that they lack is a gap. In a multi-context repo, a term that exists only in another context is also a gap, and the note names the context it was found in |
| **No glossary yet** | None | Nothing to match and nothing to contradict. No warning, no note. A vocabulary check passes |
| **Unreachable** | None | Say so once. A vocabulary check is skipped, and in the readiness gate skipped counts as failing |

## 5. This plugin never writes a glossary

Glossary entries are engineering's, written by their `domain-modeling` skill. The product side's contribution is the ticket's Proposed terms section, and an entry converts cleanly when it is written the way upstream's format asks:

- a domain term, never an implementation detail or a general programming concept;
- one or two sentences saying what it is;
- the synonyms it replaces, if any, so engineering can list them as words to avoid;
- in a multi-context repo, which context it belongs to.
