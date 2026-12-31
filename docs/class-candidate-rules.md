# How class candidates are extracted

This document explains how class candidates are derived from the user stories. A class candidate is a noun or noun phrase that could become a class in the domain model.

Extraction only collects candidates and does not judge them. The list therefore also contains nouns that are unlikely to become classes, such as attributes, technical terms and near-duplicates. Which candidates are kept is decided manually in a later step.

## Example

> US26: As an Archivist, I want to assign a Level of description to a Resource or Resource Component and optionally specify another value if the Level is not in a predefined list.

This story yields eight candidates:

| Candidate class | Why |
|---|---|
| archivist | Noun in the role |
| level | "Level of description" is split at the preposition |
| description | "Level of description" is split at the preposition |
| resource | Noun in the goal |
| resource component | Compound noun, kept together |
| value | Noun; "another" is dropped |
| predefined list | Noun with its adjective |
| list | The same noun without its adjective |

## What counts as a candidate

All parts of a story are considered: the role ("As a ..."), the goal, and the reason ("so that ...").

- **Nouns and noun phrases** are candidates, including technical terms and proper names such as `LDAP`, `CSV` or `Archon`.
- **Verbs** are not candidates, but actions used as nouns are. "During import" (US09) yields `import`, while "I want to import EAD files" (US04) does not.
- **Pronouns and placeholders** such as "I", "them" or "someone else" are left out.
- **Only words from the story** are used. Concepts that are merely implied are not added.

## How phrases are divided

| Case | Treatment | Example |
|---|---|---|
| Compound noun | Kept together | "enum list" → `enum list`, but not `enum` or `list` |
| Possessive | Split | "a User's password" (US02) → `user`, `password` |
| Preposition (of, for, in, from, to, within) | Split | "list of Subjects" (US14) → `list`, `subject` |
| "and", "or", "/" | Split | "collection/Resource" (US01) → `collection`, `resource` |
| Shared modifier or head noun | Split, with the shared word repeated | "Agent and Subject information" (US19) → `agent information`, `subject information` |
| Adjective before a noun | Listed with and without the adjective | "contextual help" → `contextual help`, `help` |

Some details:

- **Proper names** stay whole even if they contain a possessive, such as `Archivists' Toolkit`.
- **Several adjectives** are removed one at a time from the left until only the noun or compound noun is left. "Basic archival description information" yields `basic archival description information`, `archival description information` and `description information`.
- **Participles** such as "predefined" or "authenticated" are treated as adjectives.
- **Words that only point or count**, such as articles, "each", "any" or "other", are dropped. "Other record types" (US23) yields `record type`.

## How candidates are written and merged

- Candidates are written in the **singular** and in **lowercase**, except for proper names and abbreviations: `accession data`, `EAD file`, `help center URL`.
- **Identical candidates** from different stories are merged into one entry that lists all their story IDs.
- **Synonyms and similar terms** stay separate, for example `resource` and `resource record`, or `EAD` and `EAD file`.
- A story is listed for a candidate only if it yields that candidate itself. "Resource Component" in US05 counts for `resource component`, but not for `resource`.
