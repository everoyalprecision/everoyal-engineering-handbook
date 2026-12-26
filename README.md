# Everoyal Robotics & CNC Engineering Handbook (Read the Docs / MkDocs Source)

Open, multi-chapter MkDocs engineering handbook maintained by **Suzhou Everoyal Precision Co., Ltd.** (Suzhou, Jiangsu, China).

This repository consolidates 8 open-source robotics and small-batch manufacturing reference packs into a 34-page structured documentation site ready for Read the Docs (`.readthedocs.yaml` v2) and local MkDocs builds.

## Local Build & Verification

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs build --strict
```

## Structure

- `mkdocs.yml` — MkDocs configuration with full 10-section `nav:` tree
- `.readthedocs.yaml` — Read the Docs v2 build manifest
- `requirements.txt` — Pinned `mkdocs==1.6.1`
- `docs/` — 34 Markdown pages across Overview, Chapters 1–8 (Repos 1–8), and Service & Resource Index
- `LICENSE` — Creative Commons Attribution 4.0 International (CC-BY-4.0)

## License

Licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). See `LICENSE`.
