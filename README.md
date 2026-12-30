# ASTRA-1 / K690-SF-P: Rocket Aerodynamics & Trajectory Study

Preliminary rocket sizing, external CFD checks in **ANSYS Fluent**, and 3D trajectory visualization (interactive 3D plot kept in its original Turkish export).

## Summary
- **Vehicle:** 140 cm length, 10 cm max diameter, 4,152 g loaded mass (2,352 g dry), 1.72 cal stability margin
- **Flight Simulation Baseline:** ~2,037 m apogee, 351 m/s peak velocity (Mach 1.036), 187 m/s² max acceleration
- **CFD Check:** ~107 m/s sub-Mach free-stream reference at 1,500 m ISA (early flight regime; separate from peak Mach)
- **Trajectory Output:** Interactive 3D flight path (`astra1_3d_flight.html` / trajectory screenshot)

## Notes
- Static temperature contours from the initial run showed a 3,490 K outlier scale and are excluded until clamped.
- Tools: SolidWorks, ANSYS Fluent (Student), flight simulation software.
