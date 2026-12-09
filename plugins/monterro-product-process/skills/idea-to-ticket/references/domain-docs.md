# Finding the engineering repo's domain docs

How this plugin finds the engineering repo's glossary and decision records. It follows the layout the `mattpocock-skills` use (checked against v1.3.2), so both sets of skills read the same files in any repo. The same file is bundled with every skill that reads the glossary; keep the copies identical.

## 0. Which glossary applies

Most companies have one engineering repo, and `glossary` in `.claude/monterro.json` points at it. Skip to section 1.

A company with several engineering repos, or one repo with several contexts, also has `glossaries`: a map from product area to the glossary that area's tickets are written in.

```json
"glossary": null,
"glossaries": {
  "payments":   { "repo": "../billing-service" },
  "member-app": { "repo": "../member-app" },
  "access":     { "repo": "../platform", "context": "Access" }
}
```

- **A ticket uses its own area's glossary and no other.** The keys are the `product_area` values from `context_file`; a ticket carries exactly one. `repo` is resolved by sections 1 and 2. `context` names one context in that repo's glossary map and is left out for a single-context repo.
- **An area missing from the map** falls back to `glossary`. If that is `null` too, the docs are unreachable for that area. Say which area has no glossary mapped and that re-running setup is how one is added; the ticket's author cannot fix it in the ticket.
- **The same word may be defined in several of these glossaries.** That is expected: this plugin assumes shared words are duplicated across repos, and there is no shared glossary. The ticket's area decides which definition counts. A different definition elsewhere is not a failure of the ticket.
- **Work with no product area yet** (a signal in triage, a cross-area report, a question) reads every glossary in the map, and `glossary` if set. A term is known if any of them has it; say which. Where two of them define the word differently, say so once, as a note for engineering.
- **A skill that reads code** reads the repo of the ticket's area.

## 1. Find the repo

`glossary`, and each `repo` in `glossaries`, is a path relative to the product repo. It names either the glossary file or the engineering repo's root folder.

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
- Where something the skill proposes contradicts an ADR, say so in as many words ("Contradicts ADR-0007, but ...") and never override it silently. Contexts number their ADRs separately, so in a multi-context repo name the context with the number ("Billing ADR-0001").

## 4. The three states, and what they mean

| State | Vocabulary source | What to do |
|---|---|---|
| **Read** | The glossary or glossaries from section 2 | Use the terms as defined. A word listed under a term's `_Avoid_` line is a synonym the glossary rejects: using it is the same as using a synonym, and the fix is the term it sits under. A term the ticket needs that they lack is a gap. In a multi-context repo, a term that exists only in another context is also a gap, and the note names the context it was found in |
| **No glossary yet** | None | Nothing to match and nothing to contradict. No warning, no note. A vocabulary check passes |
| **Unreachable** | None | Say so once. A vocabulary check is skipped, and in the readiness gate skipped counts as failing |

## 5. What counts as a domain term

A word or phrase in a ticket is a domain term in exactly two cases. Everything else is ordinary language: it is not graded, not listed as a gap and not asked about.

1. **The glossary marks it.** It is an entry, it sits on an entry's `_Avoid_` line, or it appears in bold inside a definition. A word a definition merely uses, without bold, is not marked.
2. **The ticket introduces it.** It names the new thing the Intent adds: what a user can newly do, or a new thing that will exist. Things that exist already and the ticket only mentions (the people, the objects acted on, the setting) are not introduced by it.

What each case means:

| The word is | Result |
|---|---|
| An entry | The ticket must use it with the glossary's meaning |
| On an `_Avoid_` line | A rejected synonym. The fix is the entry it sits under |
| Bold in a definition, with no entry of its own | The glossary's own gap. One line for engineering; never a finding against the ticket |
| Introduced by the ticket, and the glossary already has a word for the idea | A synonym. The fix is the glossary's word |
| Introduced by the ticket, and the glossary has no word for the idea | A new term. It must be defined under Proposed terms |
| Neither marked nor introduced, but it looks like another word for a marked term | Still ordinary language and never a finding. One line for engineering, naming both words, so they can decide whether it belongs on that term's `_Avoid_` line |

When in doubt whether the ticket introduces a word or only mentions it, it only mentions it.

**Check the meaning, not only the word.** Whenever a ticket uses an entry, or a fix swaps a rejected word for one, compare what the ticket says happens with what the definition says. Where the definition contradicts the ticket, the ticket is giving the term a new meaning, which the vocabulary check fails. Where the definition is silent on something the ticket asserts, write one line for engineering saying what the ticket adds; that is never a failure.

**Quoted signal is not graded.** A verbatim quote keeps the customer's words, whatever the glossary says about them.

## 6. Drift between duplicated terms

Only for a skill that says it checks drift. For each domain term the ticket uses, look the word up in every other glossary in `glossaries`. A word matches an entry when it is the term itself or sits on that term's `_Avoid_` line. Where another glossary defines it differently, report one line naming both areas and both meanings. It is a note for engineering, never a finding against the ticket and never a reason to change the ticket's wording.

## 7. This plugin never writes a glossary

Glossary entries are engineering's, written by their `domain-modeling` skill. The product side's contribution is the ticket's Proposed terms section, and an entry converts cleanly when it is written the way upstream's format asks:

- a domain term, never an implementation detail or a general programming concept;
- one or two sentences saying what it is;
- the synonyms it replaces, if any, so engineering can list them as words to avoid;
- where there are several repos or contexts, the product area it is for, so the entry is written in the right glossary. A word two areas both need is proposed in a ticket for each.
