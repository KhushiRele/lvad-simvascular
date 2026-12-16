# Reading List

Status key: `to read` / `reading` / `done` (with a link to the note in `notes/`).

Order matters: Tier 1 needs no software, so it is the best place to start. Citation details were compiled from memory of the literature and a few web checks, so **confirm each one in Zotero (via DOI or publisher page) before relying on it**. Entries marked (checked) were confirmed against the publisher or an open archive.

## Tier 1: SimVascular and the modelling pipeline

| # | Paper | Why it matters | Status |
|---|---|---|---|
| 1 | Updegrove A, Wilson NM, Merkow J, Lan H, Marsden AL, Shadden SC. *SimVascular: An open source pipeline for cardiovascular simulation.* Ann Biomed Eng 45(3):525-541, 2017. doi:10.1007/s10439-016-1762-8 (checked) | The paper SimVascular asks users to cite; overview of the whole pipeline | to read |
| 2 | Lan H, Updegrove A, Wilson NM, Maher GD, Shadden SC, Marsden AL. *A re-engineered software interface and workflow for the open-source SimVascular cardiovascular modeling package.* J Biomech Eng 140(2):024501, 2018 (checked) | The current GUI and workflow, which is what I will actually use | to read |
| 3 | Marsden AL, Esmaily-Moghadam M. *Multiscale modeling of cardiovascular flows for clinical decision support.* Appl Mech Rev 67(3):030804, 2015 (checked) | Why and how 3D models are coupled to lumped boundary conditions | to read |
| 4 | Wilson NM, Ortiz AK, Johnson AB. *The Vascular Model Repository: a public resource of medical imaging data and blood flow simulation results.* J Med Devices 7(4), 2013 (checked, PMC4023857) | Public models I can use for practice without patient data | to read |

## Tier 2: Boundary conditions and multiscale modelling

| # | Paper | Why it matters | Status |
|---|---|---|---|
| 5 | Vignon-Clementel IE, Figueroa CA, Jansen KE, Taylor CA. *Outflow boundary conditions for three-dimensional finite element modeling of blood flow and pressure in arteries.* Comput Methods Appl Mech Eng 195:3776-3796, 2006 | Foundation for resistance/RCR outlet conditions in SimVascular | to read |
| 6 | Esmaily-Moghadam M, Bazilevs Y, Marsden AL. *A modular numerical method for implicit 0D/3D coupling in cardiovascular finite element simulations.* J Comput Phys 244:63-79, 2013 | How lumped models are coupled to the 3D solver | to read |
| 7 | Shi Y, Lawford P, Hose R. *Review of zero-D and 1-D models of blood flow in the cardiovascular system.* Biomed Eng Online 10:33, 2011 | Accessible review of reduced-order models | to read |
| 8 | Taylor CA, Figueroa CA. *Patient-specific modeling of cardiovascular mechanics.* Annu Rev Biomed Eng 11:109-134, 2009 | Context for patient-specific modelling | to read |

## Tier 3: CFD of blood pumps and LVADs

| # | Paper | Why it matters | Status |
|---|---|---|---|
| 9 | Fraser KH, Taskin ME, Griffith BP, Wu ZJ. *The use of computational fluid dynamics in the development of ventricular assist devices.* Med Eng Phys 33(3):263-280, 2011 | Core review of CFD for VADs | to read |
| 10 | Fraser KH, Zhang T, Taskin ME, Griffith BP, Wu ZJ. *A quantitative comparison of mechanical blood damage parameters in rotary ventricular assist devices: shear stress, exposure time and hemolysis index.* J Biomech Eng 134(8):081002, 2012 | Links shear stress and exposure time to hemolysis, which is what my impeller work evaluates | to read |
| 11 | Taskin ME, Fraser KH, Zhang T, et al. *Evaluation of Eulerian and Lagrangian models for hemolysis estimation.* ASAIO J 58(4):363-372, 2012 | Compares hemolysis modelling approaches | to read |
| 12 | Giersiepen M, Wurzinger LJ, Opitz R, Reul H. *Estimation of shear stress-related blood damage in heart valve prostheses.* Int J Artif Organs 13(5):300-306, 1990 | Origin of the power-law hemolysis model used widely in CFD | to read |
| 13 | Thamsen B, Blumel B, Schaller J, et al. *Numerical analysis of blood damage potential of the HeartMate II and HeartWare HVAD rotary blood pumps.* Artif Organs 39(8):651-659, 2015 | Worked comparison of two clinical pumps | to read |
| 14 | Moazami N, Dembitsky WP, Adamson R, et al. *Axial and centrifugal continuous-flow rotary pumps: a translation from pump mechanics to clinical practice.* J Heart Lung Transplant 32(1):1-11, 2013 | Connects design choices to clinical outcomes | to read |

## Tier 4: Clinical context (pediatric and magnetically levitated pumps)

| # | Paper | Why it matters | Status |
|---|---|---|---|
| 15 | Fraser CD Jr, Jaquiss RDB, Rosenthal DN, et al. *Prospective trial of a pediatric ventricular assist device.* N Engl J Med 367:532-541, 2012 | Pivotal pediatric VAD trial (Berlin Heart EXCOR) | to read |
| 16 | Mehra MR, Naka Y, Uriel N, et al. *A fully magnetically levitated circulatory pump for advanced heart failure.* N Engl J Med 376:440-450, 2017 | Clinical evidence for magnetically levitated pumps (MOMENTUM 3) | to read |
| 17 | Bluestein D. *Utilizing computational fluid dynamics in cardiovascular engineering and medicine: what you need to know. Its translation to the clinic/bedside.* Artif Organs 41(2):117-121, 2017 | Perspective on CFD translation | to read |

## To add

- Papers from Prof. Shinshi's group on magnetically levitated pumps (from my Tokyo project)
- Prof. Chatterjee's group papers on pump CFD (from my B.Tech project)
- Pediatric-specific VAD design papers (search PubMed: "pediatric ventricular assist device computational fluid dynamics")
- Any paper that uses SimVascular together with a device or LVAD model (search: "SimVascular ventricular assist device")
