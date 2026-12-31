# Rules for extracting class candidates

These rules tell an LLM how to list class candidates from a set of user stories. They were derived from the manually checked candidate list of `archivesspace` (56 stories), which also supplies the examples.

**Scope:** this step only collects candidates. Do not judge them. Nouns that will later be rejected (attributes, technical terms, duplicates) must still be listed. People decide keep or reject afterwards.

## Input and output

**Input:** user stories, each with an ID.

**Output:** a table with one row per candidate and no other text.

| Column | Content |
|---|---|
| Candidate class | The normalized noun or noun phrase |
| Stories | IDs of all stories that yield this candidate, comma-separated, in story order |

Sort rows by the first story that yields the candidate, then alphabetically within that story. Use the story IDs exactly as given in the input.

## What to extract

1. **Every noun and noun phrase.** Read the whole story: the role ("As a ..."), the goal, and the reason ("so that ...", "to support ...").
   - US09 "an error occurred during import" → `archivist`, `error`, `import`
2. **No verbs.** List an action only if the story uses it as a noun.
   - US09 "during import" → `import`; US04 "I want to import EAD files" → no `import`
3. **No pronouns or placeholders.** Skip "I", "them", "someone else".
4. **Nothing that is not in the text.** Do not add concepts from domain knowledge.
5. **Include technical terms and proper names**, such as formats, systems and protocols.
   - `LDAP`, `CSV`, `Archon`, `database`

## Where to split and where to keep together

6. **Keep compound nouns together.** Do not list their parts separately.
   - `enum list`, not also `enum` and `list`; `resource component`, not also `resource` and `component`
7. **Split possessives.**
   - US02 "a User's password" → `user`, `password`
   - Exception: proper names stay whole, such as `Archivists' Toolkit`
8. **Split phrases joined by a preposition** (of, for, in, from, to, within).
   - US14 "list of Subjects" → `list`, `subject`
   - US26 "Level of description" → `level`, `description`
   - US13 "links to contextual help" → `link`, `contextual help`
9. **Split "and", "or", "and/or" and "/".** If the parts share a modifier or a head noun, repeat it for each part.
   - US01 "collection/Resource" → `collection`, `resource`
   - US14 "read and edit views" → `read view`, `edit view`
   - US19 "Agent and Subject information" → `agent information`, `subject information`
   - US30 "resource and accession and digital object records" → `resource record`, `accession record`, `digital object record`

## Adjectives

10. **List the full phrase and the phrase without its leading adjective.** Remove one adjective at a time, from the left, and list each result. Participles ("predefined", "authenticated") count as adjectives.
    - "contextual help" → `contextual help`, `help`
    - "basic archival description information" → `basic archival description information`, `archival description information`, `description information`
11. **Stop when only a compound noun is left.** Rule 6 then applies.
    - "new User account" → `new user account`, `user account`, but not `account`
12. **Drop words that only point or count:** articles, "each", "any", "other", "another", "particular", "someone's".
    - US23 "other record types" → `record type`

## Normalizing and merging

13. **Use the singular.** "Accessions data" → `accession data`; "systems administrator" → `system administrator`
14. **Use lowercase**, except for proper names and abbreviations: `EAD file`, `help center URL`, `Archon`
15. **Merge identical candidates** after normalizing, and collect all their story IDs in one row.
16. **Do not merge synonyms or abbreviations.** Similar candidates stay in separate rows.
    - `resource` and `resource record`; `EAD` and `EAD file`
17. **List a story only if it yields the candidate under these rules.** Finding the word inside a longer compound is not enough.
    - US05 "Resource Component" yields `resource component`, so US05 is not listed under `resource`

## Worked example

> US26: As an Archivist, I want to assign a Level of description to a Resource or Resource Component and optionally specify another value if the Level is not in a predefined list.

| Candidate class | Stories |
|---|---|
| archivist | US26 |
| description | US26 |
| level | US26 |
| list | US26 |
| predefined list | US26 |
| resource | US26 |
| resource component | US26 |
| value | US26 |

## Final check

- Every story ID appears in at least one row.
- No candidate appears twice.
- Every candidate can be traced to words in each story listed for it.
- No candidate was left out because it seemed irrelevant, technical or redundant.
