# User story and domain model datasets

Curated thesis dataset of 20 user story projects. Nine come from **“Leveraging machines to derive domain models from user stories”** (Bragilovski et al., 2025) and have user stories and gold standard domain models. Eleven were added from other public collections and so far have only user stories.

The main source, Bragilovski et al. (2025):

- **Original dataset repository:** [Zenodo — authors’ research appendix](https://doi.org/10.5281/zenodo.15223349), published 15 April 2025 (`REJ-main.zip`).
- **Paper:** [Requirements Engineering](https://doi.org/10.1007/s00766-025-00442-9).
- **Dataset license:** [CC BY 4.0](LICENSE), as stated in the Zenodo record.

## Projects

The repository contains 20 projects from two origins, in two different states:

| Origin | Projects | User stories | Gold standard domain model |
|---|---:|:---:|:---:|
| [Bragilovski et al. (2025)](https://doi.org/10.5281/zenodo.15223349) | 9 | Yes | Yes |
| Additional projects from three other collections | 11 | Yes | Not yet |

Each project folder has a README with a description, the source links and, where a model exists, its diagram.

### Bragilovski et al. (2025): user stories and gold standard models

The models are Mermaid versions of a revised gold standard; see [Preparation](#preparation).

| Project | Domain | Stories | Domain model |
|---|---|---:|---|
| [Camperplus](projects/camperplus/README.md) | Children's camp management | 55 | [Mermaid](projects/camperplus/camperplus.mmd) · [SVG](projects/camperplus/camperplus.svg) |
| [Fish & Chips](projects/fish_chips/README.md) | Restaurant ordering system | 50 | [Mermaid](projects/fish_chips/fish_chips.mmd) · [SVG](projects/fish_chips/fish_chips.svg) |
| [Grocery](projects/grocery/README.md) | Staff management for a grocery business | 49 | [Mermaid](projects/grocery/grocery.mmd) · [SVG](projects/grocery/grocery.svg) |
| [Planningpoker](projects/planningpoker/README.md) | Collaborative estimation website | 53 | [Mermaid](projects/planningpoker/planningpoker.mmd) · [SVG](projects/planningpoker/planningpoker.svg) |
| [Recycling](projects/recycling/README.md) | Finding recycling facilities | 51 | [Mermaid](projects/recycling/recycling.mmd) · [SVG](projects/recycling/recycling.svg) |
| [School](projects/school/README.md) | Learning management system | 61 | [Mermaid](projects/school/school.mmd) · [SVG](projects/school/school.svg) |
| [Sports](projects/sports/README.md) | Gym membership and lesson booking | 63 | [Mermaid](projects/sports/sports.mmd) · [SVG](projects/sports/sports.svg) |
| [Supermarket](projects/supermarket/README.md) | Supermarket shopping app | 51 | [Mermaid](projects/supermarket/supermarket.mmd) · [SVG](projects/supermarket/supermarket.svg) |
| [Ticket](projects/ticket/README.md) | Event ticket sales and resale | 54 | [Mermaid](projects/ticket/ticket.mmd) · [SVG](projects/ticket/ticket.svg) |

### Additional projects: user stories only

These projects are not part of the dataset by Bragilovski et al. (2025). They come from three other public collections of the same research group (CC BY 4.0): [Dalpiaz (2018)](https://zenodo.org/records/13880060), [Dalpiaz, Sturm, Gieske (2020)](https://doi.org/10.5281/zenodo.4121935), and [Bragilovski, Dalpiaz, Sturm (2022)](https://doi.org/10.5281/zenodo.5905846). [docs/additional-user-stories.md](docs/additional-user-stories.md) gives the original identifier of each project, how the files were prepared, and why these projects were chosen.

| Project | Domain | Stories | Source |
|---|---|---:|---|
| [ArchivesSpace](projects/archivesspace/README.md) | Archives management (ArchivesSpace) | 56 | [Dalpiaz (2018)](https://zenodo.org/records/13880060) |
| [BADCamp](projects/badcamp/README.md) | Website of a Drupal conference with trainings | 69 | [Dalpiaz (2018)](https://zenodo.org/records/13880060) |
| [Data Hub](projects/datahub/README.md) | Platform for publishing and using data packages | 22 | [Bragilovski et al. (2022)](https://doi.org/10.5281/zenodo.5905846) |
| [Football](projects/football/README.md) | International football association portal | 42 | [Dalpiaz et al. (2020)](https://doi.org/10.5281/zenodo.4121935) |
| [Hospital](projects/hospital/README.md) | Hospital management system | 34 | [Dalpiaz et al. (2020)](https://doi.org/10.5281/zenodo.4121935) |
| [Loudoun](projects/loudoun/README.md) | Land management system of Loudoun County, Virginia (LandMARC) | 58 | [Dalpiaz (2018)](https://zenodo.org/records/13880060) |
| [MIS](projects/mis/README.md) | Repository for researchers and archivists | 66 | [Dalpiaz (2018)](https://zenodo.org/records/13880060) |
| [NeuroHub](projects/neurohub/README.md) | Neuroscience data management and collaboration platform | 102 | [Dalpiaz (2018)](https://zenodo.org/records/13880060) |
| [RDA DMP](projects/rdadmp/README.md) | Data management plans (Research Data Alliance) | 83 | [Dalpiaz (2018)](https://zenodo.org/records/13880060) |
| [Scrum Alliance](projects/scrumalliance/README.md) | Website of the Scrum Alliance | 97 | [Dalpiaz (2018)](https://zenodo.org/records/13880060) |
| [University of Bath](projects/unibath/README.md) | Research data repository of the University of Bath | 53 | [Dalpiaz (2018)](https://zenodo.org/records/13880060) |

## Structure

```text
projects/<project>/                # One folder per project (20 projects)
    README.md                      # Description, source links, and diagram
    <project>.txt                  # User stories with IDs (US01, US02, ...), UTF-8
    <project>.mmd                  # Mermaid class diagram, revised gold standard (nine projects)
    <project>.svg                  # Rendered diagram (nine projects)
docs/                              # Model assumptions and sources of the added projects
scripts/render_models.py           # Regenerate or validate the diagrams
scripts/LICENSE                    # MIT license for scripts
CITATION.cff                       # Original paper as the preferred citation
LICENSE                            # CC BY 4.0 legal text
README.md
```

## Preparation

The `original_data/` directory has been removed from this repository. The original appendix files, including the Excel gold-standard workbooks, are available in `REJ-main.zip` from the linked Zenodo repository.

Every user story starts with an added ID (`US01: `, `US02: `, …), numbered per project in file order. The IDs are not part of the original data. In `mis`, US35 and US48 are intentionally unused: these two lines are a heading and the rest of a wrapped story.

Apart from the IDs, the curated story files preserve wording, order, and blank lines. Only encoding and line endings were standardized to UTF-8 without a BOM and LF. Planningpoker was decoded from Windows-1252; the other source files were UTF-8.

The Mermaid files are built from a revised gold standard, `Gold&Silver Standard.xlsx`, which replaces the two original gold-standard workbooks as the source of the models. Its class sheet, association sheet, and non-punish list are combined per project. Class labels and capitalization are preserved exactly. The association sheet stores endpoints as truncated word stems (for example, `('employe', 'schedul')`); each is mapped to the class label it abbreviates, and singular/plural forms are treated as interchangeable. Every association has `%%` comments giving its name in class terms, the workbook wording and cell, any mapping assumptions, and its status. Comments are visible in the Mermaid source, not the rendered SVG. An undirected line represents each association row; no relationship names, multiplicities, inheritance, attributes, or methods are inferred. Classes without associations remain present.

**Required, optional, and removed elements:** the revised workbook marks elements as removed (red), optional (green), or added (blue text). Removed classes and associations are omitted and listed in each model's header comments. Optional classes carry the `<<optional>>` stereotype, and optional associations are drawn as dashed `..` lines; all other elements are required. The non-punish list names subclasses that should not count as false positives in class evaluation. The [assumptions record](docs/model-assumptions.md) lists every interpretive mapping, the workbook irregularities, the changes from the previous models, and the non-punish groups.

Open `.mmd` files in a Mermaid-compatible viewer, or paste their contents into a fenced `mermaid` code block.

## Visual representations

Each project's README shows its diagram; the [project table](#projects) links to all of them. Click a diagram to open its SVG and zoom in. Optional classes are marked `«optional»` and optional associations are drawn as dashed lines. The `%%` comments with the association wording and assumptions are visible only in the Mermaid source.

After changing a Mermaid file, regenerate the SVGs with `python3 scripts/render_models.py` (Python 3, curl, and internet access required). This sends the public dataset diagrams to [Kroki's Mermaid renderer](https://kroki.io/); use `--endpoint URL` for a self-hosted Kroki instance. Renderer updates may change the layout. Run `python3 scripts/render_models.py --check` to check SVG node and association counts (solid and dashed) against the sources without network access.

### Automatic rendering on GitHub

The [Render domain models workflow](.github/workflows/render-models.yml) runs whenever changes to `.mmd` files, the rendering script, or the workflow are pushed to `main`. It regenerates and validates all nine SVGs, then commits changed SVGs back to `main` using GitHub's built-in token. No additional secrets are required. Changes on other branches are rendered after merging into `main`.

You can also start it from **Actions → Render domain models → Run workflow**, selecting `main`. Invalid Mermaid syntax or a rendering/validation error fails the workflow without committing updated SVGs; see the failed run's logs for details. The workflow needs permission to push to `main`; branch protection rules must allow the bot's commits for automatic updates to work.

## License and attribution

The dataset, diagrams, and documentation are licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](LICENSE). Code in `scripts/` is separately licensed under the [MIT License](scripts/LICENSE). The original dataset is by Maxim Bragilovski, Ashley van Can, Arnon Sturm, and Fabiano Dalpiaz and is distributed in their [Zenodo research appendix](https://doi.org/10.5281/zenodo.15223349).

When sharing or adapting this material, credit the original creators, link to the source and [license](https://creativecommons.org/licenses/by/4.0/), and indicate changes. The encoding normalization, Mermaid conversion, and SVG visualizations in this curated repository are described above.

## Citation

If you use this dataset, please cite the original paper:

> Bragilovski, M., van Can, A. T., Dalpiaz, F., & Sturm, A. (2025). Leveraging machines to derive domain models from user stories. *Requirements Engineering, 30*, 241–262. https://doi.org/10.1007/s00766-025-00442-9

[CITATION.cff](CITATION.cff) provides machine-readable metadata with the paper as the preferred citation and the original Zenodo appendix as a source reference. When describing your data preparation, also link to this repository and note the transformations documented above.
