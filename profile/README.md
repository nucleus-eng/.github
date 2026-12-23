# Nucleus

Nucleus is an open-source platform of wetware, software, and documentation to enable collaborative engineering of synthetic cells. It is stewarded by [b.next](https://bnext.bio).

Researchers contribute validated work as **DevNotes**. DevNotes become the protocols, modules, and cell designs in the documentation. The software here designs and analyzes synthetic cell experiments, and the DNA collection holds the physical parts.

**Start here:** [Documentation](https://docs.nucleus.engineering) · [How to contribute](https://docs.nucleus.engineering/start/contribute) · [DevNotes](https://devnotes.nucleus.engineering) · [License](https://docs.nucleus.engineering/about/license) · [nucleus.engineering](https://nucleus.engineering)

## The distribution

| Repository | What it is |
|---|---|
| [nucleus-docs](https://github.com/nucleus-eng/nucleus-docs) | The documentation site, [docs.nucleus.engineering](https://docs.nucleus.engineering): protocols, modules, processes, and implementations |
| [nucleus-cdk](https://github.com/nucleus-eng/nucleus-cdk) | The Cell Development Kit: Python functions for designing and analyzing synthetic cell experiments. Install with `pip install nucleus-cdk` |
| [DNA](https://github.com/nucleus-eng/DNA) | The DNA sequence collection, in GenBank format. Companion to the docs |

## Writing a DevNote

| Repository | What it is |
|---|---|
| [devnote-template](https://github.com/nucleus-eng/devnote-template) | The DevNote template files, and the source of the sequence-map and plate-map plugins used across the DevNote repositories |
| [devnote-typst-template](https://github.com/nucleus-eng/devnote-typst-template) | The Typst template that sets a DevNote as a PDF |
| [nucleus-workbench](https://github.com/nucleus-eng/nucleus-workbench) | Nucleus Bench, in early development: an app to design, write, and analyze an experiment and push the record to GitHub |

## Sharing DevNotes

These repositories hold and show finished DevNotes.

| Repository | What it is |
|---|---|
| [nucleus-devnote-archive-1](https://github.com/nucleus-eng/nucleus-devnote-archive-1) | Archive of shared DevNotes |
| [devnotes-landing](https://github.com/nucleus-eng/devnotes-landing) | The landing site for DevNotes, [devnotes.nucleus.engineering](https://devnotes.nucleus.engineering) |

## Working with AI agents

| Repository | What it is |
|---|---|
| [nucleus-skills](https://github.com/nucleus-eng/nucleus-skills) | Agent skills for DevNote authoring, docs maintenance, and migrations. Currently packaged as a Claude plugin marketplace that other repositories subscribe to rather than copy |

## How they fit together

```mermaid
flowchart TB
  subgraph write[Writing a DevNote]
    T[devnote-template]
    P[devnote-typst-template]
    W[nucleus-workbench]
  end
  subgraph share[Sharing]
    L[devnotes-landing]
    A[nucleus-devnote-archive-1]
  end
  subgraph dist[Distribution]
    D[nucleus-docs]
    C[nucleus-cdk]
    G[DNA]
  end
  T -->|template, plugins| A
  P -->|PDF| A
  W -.->|record| A
  W -->|uses| C
  L -->|links to| A
  A -.->|CERN-OHL-P content| D
  A -->|cites| G
  D -->|cites| G
```

Solid arrows are direct dependencies or links. Dashed arrows are conditional: only DevNote content that is released under CERN-OHL-P-2.0, which covers patents, feeds the docs. The rest stays in the archive under its own license, such as CC-BY-4.0. A workbench record reaches the archive once it is bundled into a DevNote.

## Contributing

Start with the [contribute page](https://docs.nucleus.engineering/start/contribute). Some repositories also carry a `CONTRIBUTING.md` for people or an `AGENTS.md` for AI coding agents. Not all do yet. Where one is missing, use the repository's README and open an issue.

## Licensing

Nucleus content is licensed by type, and the licenses apply across Nucleus repositories even where a repository has no `LICENSE` file. The [license page](https://docs.nucleus.engineering/about/license) is the source of truth.

<sub>Last reviewed 2026-12-22</sub>
