# User story and domain model datasets

Curated thesis dataset of 20 user story projects:

- **Nine projects with gold standard domain models** from [Bragilovski et al. (2025)](https://doi.org/10.1007/s00766-025-00442-9), based on the authors' [Zenodo appendix](https://doi.org/10.5281/zenodo.15223349).
- **Eleven projects with user stories only**, added from three other public collections.

## Projects

Each project folder has a README with a description, the source links and, where a model exists, its diagram.

### With gold standard domain model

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

### User stories only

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

## Files

```text
projects/<project>/
    README.md        # Description, source links, and diagram
    <project>.txt    # User stories with IDs (US01, US02, ...)
    <project>.mmd    # Domain model as Mermaid class diagram (nine projects)
    <project>.svg    # Rendered diagram (nine projects)
    <project>.xlsx   # Annotation workbook (so far only archivesspace)
docs/                # How the domain models are annotated
scripts/             # Script to render and check the diagrams
```

- [Annotation process](docs/annotation-process.md): how three experts derive classes, associations and attributes and agree on them
- [Class candidate rules](docs/class-candidate-rules.md): how class candidates are extracted from the user stories

## Changes to the original data

- **User stories:** story IDs were added, and encoding and line endings were standardized to UTF-8 and LF. Each story is on one line: two wrapped stories (`archivesspace` US07, `mis` US46) were joined, and a stray section heading was removed from `mis`. The wording of the stories is unchanged.
- **Domain models:** the Mermaid models follow a revised gold standard, not the original workbooks. Removed elements are omitted, optional classes are marked `«optional»`, and optional associations are dashed. Associations have no names, directions or multiplicities. Comments in the `.mmd` files give the original wording of each association and document the mapping assumptions.

The original files are available in `REJ-main.zip` in the [Zenodo appendix](https://doi.org/10.5281/zenodo.15223349).

## Updating the diagrams

When changed `.mmd` files are pushed to `main`, a [GitHub workflow](.github/workflows/render-models.yml) renders the SVGs again and commits them. To do this locally (requires Python 3 and curl):

```sh
python3 scripts/render_models.py           # Render all SVGs, sends the models to kroki.io
python3 scripts/render_models.py --check   # Check the SVGs against the models, works offline
```

## License and citation

The dataset, diagrams and documentation are licensed under [CC BY 4.0](LICENSE), the code in `scripts/` under the [MIT License](scripts/LICENSE). When sharing or adapting the material, credit the original creators, link to the source and license, and indicate changes.

If you use this dataset, please cite the original paper (metadata in [CITATION.cff](CITATION.cff)) and link to this repository. For the added projects, also cite their source.

> Bragilovski, M., van Can, A. T., Dalpiaz, F., & Sturm, A. (2025). Leveraging machines to derive domain models from user stories. *Requirements Engineering, 30*, 241–262. https://doi.org/10.1007/s00766-025-00442-9
