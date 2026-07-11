# AyurvedicClinicMangment.Platform.Doc

This repository contains all documentation for the Ayurvedic Clinic Management Platform.

## Documentation Index

| # | Document | Location |
|---|----------|----------|
| 1 | Vision Document | [docs/vision/vision-document.md](docs/vision/vision-document.md) |
| 2 | Architectural Document | [docs/architecture/architectural-document.md](docs/architecture/architectural-document.md) |
| 3 | High Level Design (HLD) | [docs/hld/hld.md](docs/hld/hld.md) |
| 4 | Low Level Design (LLD) | [docs/lld/lld.md](docs/lld/lld.md) |
| 5 | Architecture Decision Records (ADRs) | [docs/adr/README.md](docs/adr/README.md) |
| 6 | Workflows | [docs/workflows/workflows.md](docs/workflows/workflows.md) |

## Repository Structure

```
docs/
├── vision/
│   └── vision-document.md        # Product vision, goals, and stakeholders
├── architecture/
│   └── architectural-document.md # System architecture overview
├── hld/
│   └── hld.md                    # High Level Design
├── lld/
│   └── lld.md                    # Low Level Design
├── adr/
│   ├── README.md                 # ADR index
│   └── ADR-0001-template.md      # ADR template
└── workflows/
    └── workflows.md              # Business and system workflows
```

## Contributing

When adding new documentation:
- Place files in the appropriate sub-folder under `docs/`.
- Follow the existing Markdown template style.
- For Architecture Decision Records, copy `docs/adr/ADR-0001-template.md`, increment the number, and add an entry to `docs/adr/README.md`.