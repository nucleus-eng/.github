# Nucleus

Nucleus is an open-source distribution of wetware, software, and documentation to enable collaborative engineering of synthetic cells. It is stewarded by [b.next](https://bnext.bio).

Researchers contribute validated work as **DevNotes**. DevNotes become the protocols, modules, and cell designs in the documentation. The software here designs and analyzes synthetic cell experiments, and the DNA collection holds the physical parts.

**Start here:** [Documentation](https://docs.nucleus.engineering) · [How to contribute](https://docs.nucleus.engineering/start/contribute) · [DevNotes](https://devnotes.nucleus.engineering) · [License](https://docs.nucleus.engineering/about/license) · [nucleus.engineering](https://nucleus.engineering)

## Repositories

A repository is listed if it is public and has had a push in the last 90 days. The list is maintained by hand; last reviewed 2026-12-19.

### The distribution

| Repository | What it is |
|---|---|
| [nucleus-docs](https://github.com/nucleus-eng/nucleus-docs) | The documentation site, [docs.nucleus.engineering](https://docs.nucleus.engineering): protocols, modules, processes, and implementations |
| [nucleus-cdk](https://github.com/nucleus-eng/nucleus-cdk) | The Cell Development Kit: Python functions for designing and analyzing synthetic cell experiments. Install with `pip install nucleus-cdk` |
| [DNA](https://github.com/nucleus-eng/DNA) | The DNA sequence collection, in GenBank format. Companion to the docs |

### Writing a DevNote

| Repository | What it is |
|---|---|
| [devnote-template](https://github.com/nucleus-eng/devnote-template) | The DevNote template files, and the source of the sequence-map and plate-map plugins used across the DevNote repositories |
| [nucleus-workbench](https://github.com/nucleus-eng/nucleus-workbench) | Nucleus Bench, in early development: an app to design, write, and analyze an experiment and push the record to GitHub |

### Publishing DevNotes

These repositories hold and show finished DevNotes. Contributors rarely work in them directly.

| Repository | What it is |
|---|---|
| [nucleus-devnote-archive-1](https://github.com/nucleus-eng/nucleus-devnote-archive-1) | Archive of published DevNotes |
| [devnotes-landing](https://github.com/nucleus-eng/devnotes-landing) | The landing site for DevNotes, [devnotes.nucleus.engineering](https://devnotes.nucleus.engineering) |

### Working with AI agents

| Repository | What it is |
|---|---|
| [nucleus-skills](https://github.com/nucleus-eng/nucleus-skills) | Agent skills for DevNote authoring, docs maintenance, and migrations. Currently packaged as a Claude plugin marketplace that other repositories subscribe to rather than copy |

## How they fit together

```mermaid
flowchart LR
  subgraph write[Writing a DevNote]
    T[devnote-template]
    W[nucleus-workbench]
  end
  subgraph publish[Publishing]
    A[nucleus-devnote-archive-1]
    L[devnotes-landing]
  end
  subgraph dist[Distribution]
    D[nucleus-docs]
    C[nucleus-cdk]
    G[DNA]
  end
  T -->|template files and plugins| A
  W -->|uses| C
  W -.->|record, bundled into a DevNote later| A
  L -->|links to| A
  A -.->|open-licensed content| D
  A -->|cites sequences| G
  D -->|cites sequences| G
  S[nucleus-skills] -.->|supports work in| D
  S -.->|checks constructs in| G
```

Solid arrows are direct dependencies or links. Dashed arrows are conditional or supporting: only DevNotes that are open-licensed feed the docs, and the skills are tooling used alongside the other repositories.

## Contributing

Start with the [contribute page](https://docs.nucleus.engineering/start/contribute). Some repositories also carry a `CONTRIBUTING.md` for people or an `AGENTS.md` for AI coding agents. Not all do yet. Where one is missing, use the repository's README and open an issue.

## Licensing

Nucleus content is licensed by type, and the licenses apply across Nucleus repositories even where a repository has no `LICENSE` file. The [license page](https://docs.nucleus.engineering/about/license) is the source of truth.
