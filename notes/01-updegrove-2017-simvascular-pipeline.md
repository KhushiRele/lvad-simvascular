# SimVascular: an open-source pipeline for cardiovascular simulation

**Citation:** Updegrove A, Wilson NM, Merkow J, Lan H, Marsden AL, Shadden SC. SimVascular: An open source pipeline for cardiovascular simulation. Ann Biomed Eng, 45(3):525-541, 2017. DOI: 10.1007/s10439-016-1762-8
**Read on:** 2026-12-17
**Reading list entry:** #1

## Question
How can image-based, patient-specific blood flow simulation be offered as one complete, fully open-source pipeline? Earlier SimVascular versions relied on licensed components, which hindered new users and code maintenance. The paper describes the 2013 revitalization project that replaced them.

## Method
- Software and architecture paper. The code is built around a `cvRepositoryData` class hierarchy (data objects, solid models, mesh objects), hosted on GitHub with CMake builds and Travis CI.
- Pipeline: Paths (centerlines) -> Segmentation -> Model -> Meshing -> Simulation (svPre, svSolver, svPost). Segmentation is either lofted 2D (level set, threshold, manual or analytic contours along each path) or direct 3D (seeded level set: Laplacian fast edge grower or geodesic smoothing). Solid modelling kernels: PolyData, OpenCASCADE (open) and Parasolid, Discrete (optional, licensed). Meshing kernels: TetGen-based (open) and MeshSim (licensed), with boundary-layer, radius-based, spherical-refinement and Hessian-based adaptive meshing.
- Solver (evolved from PHASTA): incompressible Navier-Stokes, stabilized FEM (SUPG/PSPG) on linear P1-P1 tetrahedra, generalized-alpha time stepping, backflow stabilization at Neumann boundaries, a new linear solver with preconditioners for large outlet resistances, MPI parallel.
- Boundary conditions: Dirichlet or Neumann at inlets and outlets. Inlet waveform fit with a truncated Fourier series, mapped as plug, parabolic or Womersley profile, or from PCMRI velocities. Outlets: impedance, Windkessel-type (resistance, RC, RCR) and lumped parameter networks (e.g. coronary), coupled implicitly, open-loop or closed-loop. Walls are rigid (no-slip) or FSI via the coupled momentum method (linear elastic, variable modulus and thickness).
- Three case studies from the Vascular Model Repository: pulmonary arteries, aorta to femoral arteries, and aorta plus coronary artery bypass graft (CABG).

## Key results
- Validation (cited from earlier work, not new here): in vitro thoracic aorta, mean flow difference about 13% and mean pressure difference about 1.8%. In vivo aortic coarctation, fluctuating kinetic energy within about 10% of 4D flow MRI.
- Pulmonary case: 67-year-old woman, 100 arteries, resistance outlets. Aorto-femoral case: 21-year-old woman, three-element Windkessel outlets, cardiac output 4.6 L/min, matched 80/120 mmHg targets. CABG case: closed-loop LPN with FSI, 4% of cardiac output to the coronaries.
- The vascularmodel.com repository holds models and results from over 100 studies (Fig. 11), usable for practice without patient data.
- SimVascular output has been used for Lagrangian coherent structures, residence time, turbulent kinetic energy, particle tracking and thrombosis surface transport. A simulation-derived design, the Fontan Y-graft, has reached a clinical pilot study.

## Limitations
- Overview paper: accuracy is summarized from earlier studies, and no new validation is run.
- Walls are rigid or linear elastic, and the flow model is the standard incompressible Newtonian Navier-Stokes. No turbulence or non-Newtonian treatment is discussed.
- Segmentation can still need manual work. ML segmentation, optimization, UQ and parameter estimation are "under development", so this is a 2016 snapshot. A new Qt/Python GUI is also described as in progress.
- Some optional components (Parasolid, MeshSim) stay licensed.
- The paper calls the 13% flow difference "within the 10% PCMRI accuracy", which does not follow directly. I would check the original in vitro study (their Ref. 27) before quoting the number.

## Relevance to my work
This is the overview of the workflow I will follow in January (path, segmentation, model, mesh, simulation), and it shows which components are open source, so I know which kernels I will actually use. For my pediatric LVAD CFD, SimVascular could supply the patient-specific vessel geometry and physiologic outlet conditions (Windkessel or closed-loop LPN) around a pump region, where my ANSYS CFX/Fluent work uses simplified boundaries. This link is my own inference. The paper does not discuss VADs.

## Open questions
- Can the solver represent a rotating impeller (moving or sliding mesh)? The paper describes none, so the pump may need separate modelling.
- How would an LVAD cannula or outflow graft be added to a patient model (import an STL or CAD geometry into PolyData)?
- Which parts of this 2016 description changed with the later GUI (see #2, Lan et al. 2018)?
- How well do the validation errors carry over to pediatric geometries and flow ranges?
