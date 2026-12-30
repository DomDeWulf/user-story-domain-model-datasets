# Additional user stories (addition, not part of Bragilovski et al. 2025)

Eleven further projects extend the nine original ones to 20. They come with **only their user stories**
(`projects/<project>/<project>.txt`). There are no gold domain models for them in this repository yet.

The project names have no group or backlog numbers. The table gives the original identifier of each project.

| Project | Stories | Original identifier | Source | Domain |
|---|---|---|---|---|
| `football` | 42 | `g05-us` (IFA) | Dalpiaz, Sturm, Gieske (2020) | International football association portal |
| `hospital` | 34 | `g06-us` (HOS) | Dalpiaz, Sturm, Gieske (2020) | Hospital management system |
| `datahub` | 22 | Data Hub (DH) | Bragilovski, Dalpiaz, Sturm (2022) | Platform for publishing and using data packages |
| `loudoun` | 58 | `g03-loudoun` | Dalpiaz (2018) | Land management system of Loudoun County, Virginia (LandMARC) |
| `badcamp` | 69 | `g21-badcamp` | Dalpiaz (2018) | Website of a Drupal conference with trainings |
| `archivesspace` | 57 | `g23-archivesspace` | Dalpiaz (2018) | Archives management (ArchivesSpace) |
| `unibath` | 53 | `g24-unibath` | Dalpiaz (2018) | Research data repository of the University of Bath |
| `rdadmp` | 83 | `g22-rdadmp` | Dalpiaz (2018) | Data management plans (Research Data Alliance) |
| `mis` | 68 | `g16-mis` | Dalpiaz (2018) | Repository for researchers and archivists |
| `scrumalliance` | 97 | `g10-scrumalliance` | Dalpiaz (2018) | Website of the Scrum Alliance |
| `neurohub` | 102 | `g18-neurohub` | Dalpiaz (2018) | Neuroscience data management and collaboration platform |

## Sources
All three sources are licensed CC BY 4.0.

- **Dalpiaz, Sturm, Gieske (2020)**, *Extraction of Conceptual Models: User Stories vs. Use Cases*, research appendix,
  [doi:10.5281/zenodo.4121935](https://doi.org/10.5281/zenodo.4121935). Students wrote requirements specifications for three
  fictitious systems; `football` and `hospital` are the user-story specifications of groups 05 (football portal) and 06 (hospital).
- **Bragilovski, Dalpiaz, Sturm (2022)**, *Guided Derivation of Conceptual Models from User Stories*, research appendix,
  [doi:10.5281/zenodo.5905846](https://doi.org/10.5281/zenodo.5905846). `datahub` contains the 22 stories of the experiment form
  `Form-DH-Plain.docx`. They are a rewritten selection of the Data Hub backlog, not the 67 stories of `g14-datahub` below.
- **Dalpiaz (2018)**, *Requirements data sets (user stories)*, [Zenodo 13880060](https://zenodo.org/records/13880060), first
  published on [Mendeley Data](https://doi.org/10.17632/7zbk8zsd8y.1). A collection of 22 backlogs gathered from public web
  sources; the Zenodo record describes each one and links to its origin. The original projects `recycling`, `camperplus` and
  `planningpoker` also come from this collection (`g04`, `g12`, `g13`).

## Preparation
- **Story IDs:** every story starts with an added ID (`US01: `, `US02: `, …). The statements below describe the text without these IDs.
- **Backlogs from Dalpiaz (2018):** copied verbatim from the Zenodo files, after checking them against the published SHA-256
  hashes. Only the encoding and line endings were standardized to UTF-8 without a BOM and LF (`unibath` was decoded from
  Windows-1252; the others were UTF-8). Wording, order and spelling are unchanged, including a "ﬀ" ligature in `scrumalliance`
  and trailing spaces on a few lines.
- **`football` and `hospital`:** the stories are in the students' reports (PDF, partly as tables). The plain-text version of
  [PyUNML-DataSet](https://github.com/matovaro/PyUNML-DataSet) (`Original datasets/Dalpiaz2020/Text files`) served as a starting
  point. Every line was compared with the report and corrected to its wording, for example merged words such as "thatI" and
  "gameevents". Footnote markers were removed. Spelling and grammar errors of the students are kept.
- **`datahub`:** the 22 stories of `Form-DH-Plain.docx`, verbatim (including "so that that").
- One story per line. Non-functional stories are kept, as in the original nine projects.

## Selection
The eleven were chosen as one project per system, so that the projects are independent:

- **Football and hospital:** one specification each. The other student groups specified the same systems with
  overlapping concepts. Group 05 and group 06 have the clearest expert models in the appendix.
- **Data Hub:** the only project of the 2022 appendix, with a gold model reconciled by two authors.
- **Eight of the 22 backlogs:** the business domains with many entities and few technical stories. Not taken:
  - already used: `g04-recycling`, `g12-camperplus`, `g13-planningpoker`;
  - same system as `datahub`: `g14-datahub`;
  - mostly technical (developer or API stories, data formats): `g02-federalspending`, `g05-openspending`, `g08-frictionless`,
    `g17-cask`;
  - about a website redesign process rather than a system: `g11-nsf`;
  - very large and vague: `g19-alfred` (138 stories);
  - reserves: `g25-duraspace`, `g26-racdam`, `g27-culrepo`, `g28-zooniverse`.

## Limits
- No gold domain models yet. The 2020 and 2022 appendices contain expert models for `football`, `hospital` and `datahub`
  (UMLet files); they are not included here.
- Several of the eight backlogs come from related domains: research data and digital repositories (`unibath`, `rdadmp`, `mis`,
  `archivesspace`, `neurohub`).
- `scrumalliance` (97) and `neurohub` (102) are about twice the size of the original projects.
- All sources have been public since 2018–2022, so the stories may be in the training data of current LLMs.
