# Dilhedral-Reconstruction-Research-Lab
Geometric reconstruction under symmetry

How many distance measurements are needed to reconstruct a symmetric structure?

The Dihedral Reconstruction Lab is a computational project built to investigate this problem. It focuses on planar structures with dihedral symmetry and examines whether their geometry can be recovered when only some of the distances between their points are known.

The lab uses the dihedral group (D_n), which describes the rotations and reflections of a regular (n)-fold symmetric structure. Different point arrangements and combinations of distance measurements can be tested to see whether they lead to a single reconstruction or allow multiple solutions.

What can be investigated?

Reconstruction: Recovering a geometric configuration from known distances.

Uniqueness: Finding out whether different configurations can satisfy the same measurements.

Rigidity: Testing whether a structure can change shape without altering its measured distances.

Distance constraints: Examining how the number and selection of measurements affect the reconstruction.

How it works

The lab uses analytical distance gradients and numerical optimisation to find configurations that satisfy the selected measurements. Jacobian rank estimation is used to study local rigidity, while multiple starting points help search for alternative solutions. Batch experiments make it possible to compare different combinations of distance constraints, and the results can be exported as CSV files.

Research motivation

Symmetry appears throughout architecture, particularly in façades, column arrangements, domes and monuments. I am interested in whether the mathematical framework used in this project can help explain how such structures are determined by their geometric constraints, rather than simply describing their proportions.

The longer-term goal is to identify general mathematical conditions for reconstructing symmetric structures from incomplete information.

Limitations: The lab is used to test numerical behaviour and develop conjectures. Its results do not, by themselves, prove uniqueness or rigidity; these require mathematical proofs.

Areas of study: Computational Geometry · Group Theory · Geometric Rigidity · Mathematical Modelling
