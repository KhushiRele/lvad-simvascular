# Multiscale modeling of cardiovascular flows for clinical decision support

**Citation:** Marsden AL, Esmaily-Moghadam M. Multiscale modeling of cardiovascular flows for clinical decision support. Appl Mech Rev, 67(3):030804, 2015. DOI: 10.1115/1.4029909
**Read on:** 2026-12-17
**Reading list entry:** #3

## Question
Clinically useful simulations need local 3D hemodynamics and the global circulatory response, so the 3D Navier-Stokes solver must be coupled to reduced-order models. That coupling raises problems of numerical stability and cost. The review covers methods that address these problems and shows where they have supported clinical decisions.

## Method
- Review paper focused on finite element simulations. It sets out the 3D incompressible Navier-Stokes model (Newtonian blood, large vessels), then the boundary conditions: prescribed inlet flow or pressure, and outlets from zero-traction, resistance or impedance, or 0D lumped parameter networks (LPNs), in open-loop or closed-loop form.
- Coupling: monolithic (analytic 0D solution, suits simple RCR models) versus partitioned (separate 0D ODE solver, e.g. Runge-Kutta, which allows arbitrary circuits). It describes an implicit partitioned scheme that adds the 0D model's response to the 3D tangent matrix, using a finite-difference approximation of the pressure-flow resistance matrix, with Newton-Raphson iterations.
- Three algorithmic fixes: (1) backflow stabilization, adding an outward traction proportional to the inward normal velocity at Neumann faces; (2) implicit coupling, to allow larger time steps; (3) a preconditioner for the ill-conditioned linear system, exploiting the dominant outlet-resistance contribution to the tangent matrix.
- Clinical examples: pediatric single-ventricle surgery (Fontan, Glenn vs Hemi-Fontan), coronary simulation (CABG, Kawasaki disease, FFR), and optimization/UQ (stochastic collocation).

## Key results
- Zero-pressure or zero-traction outlets give unrealistic pressure. Resistance of the downstream vessels governs both pressure levels and flow split, so a 3D model without it neglects key physics.
- Fig. 6 (idealized cylinder, resistance outlet, Re about 500): the explicit scheme is stable only below a 0.02 ms time step. The implicit scheme converges up to 5 ms, and adding the preconditioner stabilizes it up to 50 ms. That is more than three orders of magnitude lower cost than the explicit scheme.
- The backflow method changes the flow only where u·n < 0 and adds essentially no cost. The Lagrange constraint alternative can cost up to 50% more and needs parameter tuning.
- Fontan example (Kung et al.): the Glenn operation had about 50% of the Hemi-Fontan power loss, but flows, pressures and oxygen delivery barely differed. Closed-loop models let the local finding be judged against global physiology.
- Closed-loop coronary models (Sankaran et al.) reproduced the diastolic coronary flow peak and post-operative perfusion changes.

## Limitations
- The authors state that validation against in vivo data is "sorely lacking" in the literature, and that UQ and large clinical trials are still needed.
- Scope is finite element, 0D LPN coupling. Coupling to 1D models is called a straightforward extension but "remains to be demonstrated".
- FSI cost stays high because of worse ill-conditioning than the rigid case. Biology (growth and remodeling, autoregulation, thrombus formation) and more advanced wall material models are not yet included.
- Blood is treated as Newtonian. Non-Newtonian effects are left to other references.
- The stability and cost study is on one idealized cylinder case rather than patient anatomies.

## Relevance to my work
This explains why SimVascular's outlet boundary conditions and closed-loop LPNs matter, which I will need to set up in the tutorials (Windkessel/RCR outlets, coupling, and backflow stabilization at outlets). For pediatric LVAD work, a closed-loop LPN lets the heart-circulation response adjust to a geometric change instead of fixing the flows, which is the same logic the paper uses for virtual surgery in pediatric cardiology. Reference [16] (Long et al., FSI of pulsatile VADs) is a pointer to device-level work. The review itself does not model LVADs, so any pump application is my own inference.

## Open questions
- Could an LVAD be represented as a 0D element (pressure-flow characteristic or a source term) inside a closed-loop LPN, with a separate 3D CFD for the pump?
- Which LPN parameters would need pediatric values, and where do they come from?
- How well does the preconditioner hold up with the very high flows and pressure rises of a pump outlet?
- Did the later work on 1D coupling and UQ follow up on the limitations noted here?
