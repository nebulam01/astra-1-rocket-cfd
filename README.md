
# ASTRA-1 Rocket CFD & Trajectory 🚀

Sizing a rocket, poking airflow with **ANSYS Fluent**, and plotting the flight path in 3D—because "it looks stable on paper" is famous last words. (Interactive 3D plot kept in its original Turkish export.)

## Flight Snapshot
- **Airframe:** 140 cm long, 10 cm wide, 4,152 g loaded (2,352 g dry), 1.72 cal stability margin—behaving itself so far
- **Sim Baseline:** ~2,037 m apogee, 351 m/s peak speed (Mach 1.036), 187 m/s² max kick
- **CFD Reality Check:** ~107 m/s sub-Mach free-stream at 1,500 m ISA (early flight vibes, not peak Mach)
- **3D Path:** Interactive flight track (`astra1_3d_flight.html` / screenshot) ready to spin around

## Repo Files & Stack
- **CAD:** SolidWorks assemblies/parts
- **CFD:** ANSYS Fluent setup & case/data files
- **Flight Sim:** OpenRocket project & trajectory export (`astra1_sim.csv`)
- **Lab Note:** Static temperature contours hit a 3,490 K outlier scale on the first pass—benched until clamped so the rocket doesn't cosplay as a plasma torch.
