# Literature Review: LVADs and Computational Modelling in SimVascular

A self-initiated, ongoing review by **Khushi Rele** (B.Tech Mechanical Engineering, IIT Madras).

## Why this repository exists

My B.Tech project and my research at the Institute of Science Tokyo used CFD (ANSYS CFX/Fluent) to study pediatric centrifugal and magnetically levitated ventricular assist devices (VADs). I am now building a systematic foundation in two areas:

1. **LVAD design and hemodynamics**: how pump geometry, shear stress and exposure time relate to hemolysis and thrombosis.
2. **Image-based cardiovascular modelling**: learning the open-source [SimVascular](https://simvascular.github.io) pipeline (image, path, segmentation, solid model, mesh, simulation) to complement my device-level CFD with patient-specific vascular modelling.

This repo is my public record of that work: what I read, what I took from it, and what I have run.

## Contents

| Folder / file | What it holds |
|---|---|
| [`reading-list.md`](reading-list.md) | Prioritised reading list with a status for each paper |
| [`notes/`](notes) | One short note per paper I have read (use `TEMPLATE.md`) |
| [`simvascular/workflow-log.md`](simvascular/workflow-log.md) | Dated log of tutorials followed and simulations run |
| [`references/references.bib`](references/references.bib) | BibTeX export of the reading list |

## Roadmap (Dec 2026 - Sept 2027)

This is my working plan. It will change as I learn, and the commit history and workflow log show what was actually done.

| Period | Goal | Output in this repo |
| --- | --- | --- |
| Dec 2026 | Read the two foundation papers (Marsden; Updegrove) and write notes. Set up the reading list. | `notes/`, `reading-list.md` |
| Jan 2027 | Obtain the tutorial project files and complete the SimVascular beginner tutorials (image to path to segmentation to model to mesh). | `simvascular/workflow-log.md` |
| Feb - Mar 2027 | Run a first complete simulation (idealised vessel, then an image-based case from public data). Record mesh and boundary-condition choices. | Log entries and results summary |
| Apr - Jun 2027 | Read LVAD design and hemolysis literature (shear stress, exposure time, pediatric devices). Relate it to my B.Tech blood-pump CFD results. | Notes and a synthesis summary |
| Jul - Sept 2027 | Write a short review document connecting device-level CFD with vessel-level modelling and identifying open questions for pediatric VADs. | `summary/` write-up |

**Principles:** notes are in my own words; statuses in `reading-list.md` are updated honestly; commits are dated as they happen.


## Current status (updated Dec 2026)

- Reading: in progress, notes added as each paper is finished.
- SimVascular: installed; introductory tutorial video watched. Hands-on tutorials and simulations are planned once I have access to the tutorial project files (January 2027).

I update the status column in the reading list and the workflow log as work is completed, so the commit history shows the real timeline.

## Notes on use

- Notes are my own summaries and are not a substitute for the original papers.
- No copyrighted PDFs are stored here; every entry links to the publisher or DOI.
- This is an independent learning project and is not affiliated with the SimVascular project or any publisher.

## Contact

me22b145@alumni.iitm.ac.in
