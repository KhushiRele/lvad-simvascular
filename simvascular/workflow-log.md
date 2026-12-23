# SimVascular Workflow Log

A dated log of what I have actually done. Entries are added only after the step is complete.

## Pipeline I am learning

Image data -> Paths -> 2D segmentations -> Solid model -> Finite element mesh -> Simulation setup (boundary conditions) -> Run -> Post-processing

## Log

| Date | Step | Outcome / notes |
|---|---|---|
| 24th Nov 2026 | Installed SimVascular | Installed on local machine |
| 24th Nov 2026 | Watched the first official tutorial video | Overview of the GUI and project structure |
| 23rd Dec 2026 | Opened my first Tutorial Project in SV | Could load image data well |

## Planned (not yet done)

Goal: get access to the tutorial files (see below), then work through the official material in order, writing up each step here with screenshots.

- [x] Download the Demo Project and open it as an SV project
- [ ] Create a project, load image data, and create vessel paths
- [ ] Create segmentations and a solid model
- [ ] Generate a finite element mesh
- [ ] Set boundary conditions and run a CFD simulation
- [ ] Post-process results in ParaView (velocity, pressure, wall shear stress)
- [ ] Repeat on one model from the Vascular Model Repository
- [ ] Write a short summary: what this pipeline can and cannot represent for LVAD flows

## Resources

- SimVascular documentation and tutorials: https://simvascular.github.io
- Demo project and clinical case files: https://simtk.org/projects/sv_tests
- Vascular Model Repository (public models): https://vascularmodel.com
