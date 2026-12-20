# Contributing and Maintaining This Portfolio

This repository is maintained as a factual professional portfolio. Contributions and portfolio updates must preserve accuracy, confidentiality, and clear attribution.

## Adding a project

1. Choose a category under `01_Civil_Engineering_Projects/` or a numbered folder under `04_Major_Projects/`.
2. Add a project `README.md` based on [`project-template/README.md`](project-template/README.md); use the [AutoCAD](project-template/AutoCAD-README.md) or [3ds Max](project-template/3ds-Max-README.md) template when appropriate.
3. Add source files in the matching discipline folder and use descriptive filenames with explicit revisions.
4. Add optimized PDF/JPG/PNG previews. Link them with relative Markdown paths and verify each link.
5. Record software versions, units, status, scope, and your own contribution. Leave unknown details as placeholders until verified.
6. Confirm you have permission to publish all drawings, project information, and third-party assets. Remove confidential information and licensed installers.

## Large files

GitHub rejects regular Git files larger than 100 MiB. For supported large deliverables, install Git LFS, then track the necessary types (the repository's [`.gitattributes`](.gitattributes) lists common CAD formats):

```bash
git lfs install
git lfs track "*.dwg"
git lfs track "*.max"
git add .gitattributes
```

LFS storage and bandwidth are quota-limited by the account plan. Keep web-friendly previews in ordinary Git where practical. Do not commit cache, autosave, backup, or lock files.

## Quality checklist

- Project description and personal contribution are accurate.
- Revision, status, units, and software details are clear.
- Internal links resolve and previews match the described deliverables.
- No confidential data, unauthorized assets, or unnecessary generated files are included.
