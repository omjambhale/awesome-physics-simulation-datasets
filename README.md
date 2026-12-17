# Awesome Physics Simulation Datasets [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Numerical simulations from engineering physics, covering fluids, heat transfer, structures, manufacturing, electromagnetics, acoustics and plasma, released as open data for training and testing machine learning models.

Physics has no Common Crawl. Open simulation data exists, but it is scattered across GitHub, Hugging Face, Zenodo and lab websites. This list collects the datasets worth using, and states each one's method, size, creator and licence.

Licences decide what you can build. CC BY, CC BY-SA, ODC-By, ODbL, MIT and Apache 2.0 allow commercial use with attribution, and share-alike licences add conditions. CC0 places the data in the public domain. Licences marked NC are for non-commercial use only. Where a source states no licence, the entry says so.

## Contents

- [Multi-Physics Collections](#multi-physics-collections)
- [External Aerodynamics](#external-aerodynamics)
- [Fluids and Turbulence](#fluids-and-turbulence)
- [Heat Transfer](#heat-transfer)
- [Multiphase Flows](#multiphase-flows)
- [Solid and Structural Mechanics](#solid-and-structural-mechanics)
- [Manufacturing Processes](#manufacturing-processes)
- [Electromagnetics](#electromagnetics)
- [Acoustics](#acoustics)
- [Plasma](#plasma)

## Multi-Physics Collections

- [EngiBench](https://github.com/IDEALLab/EngiBench) - Engineering design problems, each with a simulator and a dataset of optimised designs: topology optimisation of beams, heat conduction and thermoelastic parts with finite elements, airfoils with ADflow RANS, photonic devices, multi-material layouts with OpenFOAM and power electronics with NgSpice: 10 problems, from the IDEAL Lab at ETH Zurich and the University of Maryland. Licence: varies by dataset.
- [PDEBench](https://github.com/pdebench/PDEBench) - Simulations of standard equations such as advection, Burgers, diffusion-reaction, Darcy flow, shallow water and compressible Navier-Stokes, stored as HDF5 on the DaRUS repository, from NEC Labs Europe and the University of Stuttgart. Licence: CC BY 4.0.
- [PDEgym](https://huggingface.co/collections/camlab-ethz/pdegym-665472c2b1181f7d10b40651) - Mostly 2D incompressible Navier-Stokes (AZEBAN spectral) and compressible Euler (ALSVINN finite volume) simulations, plus wave, Allen-Cahn, Poisson and Helmholtz data, released with the Poseidon model: 20 datasets of 1,260 to 40,000 trajectories each, from CAMLab at ETH Zurich. Licence: CC BY-NC 4.0.
- [PLAID Datasets](https://plaid-lib.github.io/datasets) - Mesh-based simulations of structural mechanics and aerodynamics in one shared format, with fixed train and test splits; the six original datasets are from Safran. Licence: varies by dataset; the six original datasets use CC BY-SA 4.0 and the AirfRANS variants use ODbL.
- [RealPDEBench](https://huggingface.co/datasets/AI4Science-WestlakeU/RealPDEBench) - Real measurements (PIV, OH* chemiluminescence) paired with matched CFD and LES simulations of cylinder wakes, fluid-structure interaction, foils and combustion: 736 trajectories, about 783 GB, from Westlake University and partners. Licence: CC BY-NC 4.0.
- [The Well](https://github.com/PolymathicAI/the_well) - Simulations in fluid dynamics, biology, acoustics and astrophysics, with a PyTorch loader: 16 datasets, about 15 TB, from Polymathic AI. Licence: CC BY 4.0, per its paper.

## External Aerodynamics

- [Aeroelastic Wings](https://huggingface.co/datasets/ETHZ-EDAC/aeroelastic-wings) - Low-fidelity static aeroelastic wing designs from vortex-lattice aerodynamics coupled with bending and torsion, as a table of scalar outputs: 531,464 designs, 4.65 GB, from the ETH Zurich Engineering Design and Computing Laboratory. Licence: MIT.
- [AeroZoo](https://huggingface.co/datasets/nvidia/AeroZoo) - Time-averaged URANS with transition SST in OpenFOAM, around 7 geometry families in 8 enclosure types: 3,816 samples, 1.48 TB, from NVIDIA. Licence: CC BY 4.0.
- [AhmedML](https://huggingface.co/datasets/neashton/ahmedml) - Scale-resolving CFD of the Ahmed body, a simplified car shape: 500 variants, about 3 TB, from Amazon Web Services. Licence: CC BY-SA 4.0.
- [AirfRANS](https://github.com/Extrality/AirfRANS) - RANS simulations of 2D airfoils run with OpenFOAM and validated against NASA experiments: 1,000 airfoils, from Extrality and Sorbonne Université. Licence: ODbL 1.0.
- [DrivAerML](https://huggingface.co/datasets/neashton/drivaerml) - Hybrid RANS-LES of DrivAer road-car variants: 484 of 500 runs public, about 31 TB, from Amazon Web Services, Upstream CFD and industry partners. Licence: CC BY-SA 4.0.
- [DrivAerNet++](https://github.com/Mohamedelrefaie/DrivAerNet) - Full 3D flow fields of car designs, hosted on Harvard Dataverse: 8,150 designs, about 39 TB by the authors' count and about 11.7 TB as downloaded, from the MIT DeCoDE Lab. Licence: CC BY-NC 4.0.
- [DrivAerRim](https://huggingface.co/datasets/BeyondXia1212/DrivAerRim) - Steady RANS in STAR-CCM+ of a full DrivAer Estateback where only the wheel rim changes, with rotating wheels: 904 rim designs, about 9.32 TB, from Chalmers University of Technology and Tongji University. Licence: CC BY-NC 4.0.
- [DrivAerStar](https://drivaerstar.github.io) - Steady RANS in STAR-CCM+ of Fastback, Estateback and Notchback DrivAer variants from 20 CAD parameters, with access after approval: 12,000 simulations, about 20 TB, from NVIDIA, Baidu and Peking University. Licence: CC BY-NC 4.0.
- [EAGLE](https://eagle-dataset.github.io/) - Ansys Fluent RANS with a Reynolds stress model of the airflow from a 2D drone over generated terrain, on dynamic meshes: 1,184 simulations, 270 GB, from LIRIS at INSA Lyon and partners. Licence: Creative Commons, version not stated.
- [Emmi-Wing](https://huggingface.co/datasets/mistralai/Emmi-Wing) - Steady compressible RANS (OpenFOAM rhoSimpleFoam, Spalart-Allmaras) of transonic 3D wings with varied span, taper, sweep, speed and angle of attack: 29,727 simulations, from Emmi AI (now part of Mistral AI) and JKU Linz. Licence: CC BY-NC 4.0.
- [SHIFT-SUV](https://huggingface.co/datasets/luminary-shift/SUV) - Transient scale-resolving simulations of AeroSUV variants, with access after sign-up: about 4,000 simulations, from Luminary Cloud. Licence: CC BY-NC 4.0.
- [SHIFT-Wing](https://huggingface.co/datasets/luminary-shift/WING) - Transonic wing variants of the NASA Common Research Model, with access after sign-up: thousands of variants, from Luminary Cloud. Licence: CC BY-NC 4.0.
- [UniFoil](https://huggingface.co/datasets/rkanchi/UniFoil) - RANS airfoil simulations in ADflow, fully turbulent and with transition, from subsonic to transonic: over 500,000 samples, from the University of Tennessee. Licence: CC BY-SA 4.0.
- [WindsorML](https://huggingface.co/datasets/neashton/windsorml) - Wall-modelled LES of the Windsor body on more than 280 million cells: 355 variants, 350 of them downloadable, about 8 TB, from Amazon Web Services and Volcano Platforms. Licence: CC BY-SA 4.0.

## Fluids and Turbulence

- [BLASTNet](https://blastnet.github.io) - About 4.8 TB of reacting and non-reacting turbulent flow simulations, mostly contributed by the community and shared through Kaggle. Licence: CC BY-NC-SA 4.0.
- [CFDBench](https://github.com/luo-yining/CFDBench) - Four classic flows (cavity, tube, dam and cylinder) with varied boundary conditions, geometries and fluid properties: about 302,000 frames, from Tsinghua University. Licence: Apache 2.0, per its Hugging Face dataset card.
- [FlowBench](https://huggingface.co/datasets/BGLab/FlowBench) - Fully resolved simulations of flow, and of flow with heat transfer, around complex 2D and 3D shapes: more than 10,000 simulations, from Iowa State University and New York University. Licence: CC BY-NC 4.0.
- [Johns Hopkins Turbulence Database](https://turbulence.idies.jhu.edu) - Direct numerical simulations of turbulence, including isotropic, channel and MHD flows, queried online or cut out as HDF5: petabyte-scale, from Johns Hopkins University. Licence: ODC-By.
- [LagrangeBench](https://zenodo.org/records/10491868) - SPH particle simulations in JAX of Taylor-Green vortex, reverse Poiseuille flow, lid-driven cavity and dam break in 2D and 3D: 7 datasets, from TU Munich. Licence: CC BY 4.0.
- [MegaFlow2D](https://huggingface.co/datasets/cmudrc/MegaFlow2D) - Transient 2D CFD (modified Oasis solver on FEniCS) of flow past circles and ellipses and through nozzles, each on low- and high-resolution meshes: 3,000 geometries, 3,056,000 snapshots, from Carnegie Mellon University. Licence: Apache 2.0.
- [MeshGraphNets Datasets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) - Mesh-based simulations of cylinder flow, airfoils, deforming plates, flags and cloth interacting with a sphere in TFRecord format, from DeepMind. Licence: not stated for the data (the code is Apache 2.0).
- [REALM](https://realm-bench.org) - DNS and LES of reacting flows, mostly with DeepFlame, covering ignition, detonation, scramjet and rocket combustors, and fires: 11 datasets, about 15 TB, from Peking University and partners. Licence: not stated for the data (the code is MIT).
- [TIDE](https://huggingface.co/datasets/ydai17/TIDE) - DNS at 256³ of incompressible 3D turbulence in 15 configurations (forced, rotating, stratified, scalar, decaying): 134 trajectories, about 2.6 TB, from the University of Alabama and partners. Licence: CC BY 4.0.
- [TurtLES](https://huggingface.co/datasets/turtlesprojectml/turtles) - Implicit LES in PyFR of 3D turbulent cylinder wakes over shape, Reynolds number and angle of attack: 400 trajectories, 13 TB by its repository and 14 TB on Hugging Face, from Sorbonne Université and TU Delft. Licence: CC BY 4.0.

## Heat Transfer

- [Dual-Chip Cold Plate CFD](https://datadryad.org/dataset/doi:10.5061/dryad.k0p2ngfp5) - Steady ANSYS Fluent CFD of a liquid-cooled cold plate over two chips, with 2D temperature planes and scalar outputs: 2,000 simulations, 1.38 GB, from the University of Arkansas. Licence: CC0 1.0.
- [OpenTherm](https://github.com/Day333/OpenTherm) - Thermal maps of 2.5D and 3D integrated circuits from HotSpot, a compact thermal model rather than CFD or finite elements: 32,000 3D-IC and 50,000 2.5D chiplet samples, about 4.8 GB, from the University of Technology Sydney. Licence: CC BY 4.0 for the new subsets; the 3D-IC subset keeps its original licences.
- [PhysicsNeMo Datacenter CFD](https://huggingface.co/datasets/nvidia/PhysicsNeMo-Datacenter-CFD) - Steady OpenFOAM airflow and temperature in a data-centre hot aisle with varied rack count and aisle geometry: 187 GB, from NVIDIA and Wistron. Licence: Apache 2.0.
- [SHIFT-Battery](https://huggingface.co/datasets/luminary-shift/Battery) - Conjugate heat transfer CFD of parametric serpentine battery cold plates with water-glycol coolant, with access after approval: over 1,300 configurations, 3.32 TB, from Luminary Cloud. Licence: CC BY-NC 4.0.
- [U-Bend CHT Dataset](https://daks.uni-kassel.de/handle/123456789/50) - Steady turbulent conjugate heat transfer in parametric U-bends with OpenFOAM chtMultiRegionSimpleFoam: 10,000 simulations, 36.3 GB, from the University of Kassel. Licence: CC BY-NC 4.0.

## Multiphase Flows

- [BubbleML 2.0](https://huggingface.co/datasets/hpcforge/BubbleML_2) - Boiling simulations in 2D across three fluids, run with Flash-X, with train and test splits: more than 160 simulations, from the HPCForge Lab at UC Irvine. Licence: CC BY-NC-SA 4.0 on Hugging Face (the paper states CC BY 4.0).
- [MPF-Bench](https://huggingface.co/datasets/BGLab/mpf-bench) - Lattice Boltzmann simulations of rising bubbles and falling drops in 2D and 3D, with access after accepting conditions: 11,000 simulations, 4.07 TB, from Iowa State University. Licence: CC BY-NC 4.0.
- [Neptuna](https://tumaer.github.io/Neptuna/) - Finite-volume simulations in ALPACA of shock-induced bubble collapse and droplet breakup in 2D and 3D: 6 datasets, 3.0 TB, from TU Munich. Licence: CC BY 4.0.

## Solid and Structural Mechanics

- [AgentFEM Bracket Elasticity](https://huggingface.co/datasets/HaomingLuo/AgentFEM-Bracket-Elasticity) - Three-dimensional bracket CAD, meshes and displacement fields from quadratic finite element simulations with AgentFEM: 176 geometries, 76.6 MB, from Haoming Luo. Licence: CC BY 4.0.
- [ConcreteShellFEA](https://researchdata.bath.ac.uk/1519/) - Linear and nonlinear ANSYS FEA of concrete thin shells, with buckling factors and stress fields: 20,000, 20,000 and 25,000 shells in three subsets, from the University of Bath. Licence: CC BY 4.0.
- [DeepJEB](https://huggingface.co/datasets/KAIST-SmartDesignLab/DeepJEB) - FEM of generated jet engine bracket designs under four static load cases plus modal analysis, from an Altair Inspire and SimLab pipeline: 2,138 designs, 171 GB, from KAIST SmartDesignLab. Licence: ODC-By 1.0.
- [DeepJEB++](https://huggingface.co/datasets/KAIST-SmartDesignLab/DeepJEB-PP) - In-house tetrahedral FE of generatively augmented jet engine bracket designs under four load cases, with displacement and von Mises fields: 15,360 designs, 61.4 GB, from KAIST SmartDesignLab. Licence: ODC-By 1.0.
- [FRAMED](https://decode.mit.edu/projects/framed/) - SolidWorks FEA of parametric bicycle frames under three load cases, as a table of ten scalar outputs: 4,500 frames, 4,118 of them valid, from the MIT DeCoDE Lab. Licence: MIT.
- [Mechanical MNIST](https://github.com/elejeune11/Mechanical-MNIST) - Finite element simulations of 2D heterogeneous materials under large deformation, run with FEniCS: collections of 70,000 simulations each, from Boston University. Licence: CC BY-SA 4.0.
- [SFEM](https://huggingface.co/datasets/cmudrc/SFEM) - FEniCSx linear elastic FEA of 3D CAD parts under random point loads, with stress and displacement fields: about 16,000 geometries, 18.6 GB, from Carnegie Mellon University. Licence: MIT.
- [SHIFT-Crash](https://huggingface.co/datasets/luminary-shift/SHIFT-Crash) - OpenRadioss frontal crash simulations of a morphed 2010 Toyota Yaris at 56 km/h, with access after approval: over 5,000 simulations, about 1.4 TB, from Luminary Cloud. Licence: CC BY-NC 4.0.
- [SimJEB](https://simjeb.github.io) - Structural simulations of crowdsourced jet engine bracket designs, each with CAD, meshes and results for four load cases: 381 designs, from MIT. Licence: ODC-By, per the dataset description (the Dataverse licence field says CC0 1.0).
- [SIMSHIFT](https://github.com/psetinek/simshift) - Industrial simulations of hot rolling, sheet metal forming, electric motor rotors and heat sinks, split to test models under shifted conditions, from JKU Linz and the Linz Center of Mechatronics. Licence: MIT.

## Manufacturing Processes

- [DDACS](https://doi.org/10.18419/DARUS-4801) - LS-DYNA FEM of two-stage deep drawing and cutting of DP600 cups, with stress, strain, thickness and springback fields: 32,466 simulations, about 640 GB, from the University of Stuttgart. Licence: CC BY 4.0.
- [Incremental Sheet Metal Forming](https://zenodo.org/records/17917675) - FEM simulations of incremental sheet metal forming with varied die geometry: 1,975 simulations, from VSB – Technical University of Ostrava. Licence: CC BY 4.0.
- [Injection Molding Simulations](https://zenodo.org/records/18598121) - Autodesk Moldflow simulations of glass-fibre polypropylene parts from the ABC CAD dataset, with fill, temperature, pressure, fibre orientation, warpage and residual stress: 624 result files, from the University of Augsburg. Licence: CC BY 4.0.
- [LM6-CastBench](https://github.com/SuhaniKolhatkar/LM6-CastBench) - Transient thermal FEM in Elmer of LM6 aluminium sand casting over geometry and pour and mould temperatures: 450 cases, from COEP Technological University and the Arcticturn Foundation. Licence: CC BY 4.0.

## Electromagnetics

- [PDEArena Maxwell-3D](https://huggingface.co/datasets/pdearena/Maxwell-3D) - 3D Maxwell's-equation field trajectories from a Python FDTD simulator: 6,400 training, 1,600 validation and 1,600 test trajectories, from Microsoft Research. Licence: MIT.
- [Prevalence of 2D Photonic Topology](https://zenodo.org/records/10836524) - MPB band-structure solves of random 2D photonic crystals across 11 symmetry settings, 2 polarisations and 5 dielectric contrasts: 10,000 unit cells per setting, from MIT, Penn State, Emory University and DTU. Licence: CC BY 4.0.
- [Rectangular Patch Antenna Frequency Response](https://huggingface.co/datasets/becklabash/rectangular-patch-antenna-freq-response) - openEMS FDTD S11 responses of coaxial-fed rectangular patch antennas at 1,000 frequencies: 2,051 designs, 9.8 MB, from Northeastern University and Notch Technologies. Licence: MIT.
- [RFPS-AI](https://zenodo.org/records/24322721) - Keysight ADS Momentum S-parameters from 0.1 to 3 GHz of random pixelated four-port RF structures: 70,000 structures, from the Universidad de Las Palmas de Gran Canaria. Licence: CC BY 4.0.

## Acoustics

- [AcousticRooms](https://github.com/facebookresearch/AcousticRooms) - Room impulse responses in furnished rooms with random materials, from Treble hybrid wave-based and geometric simulation: over 300,000 responses in 260 rooms, from Meta, the University of Washington and UMD. Licence: CC BY 4.0.
- [GWA](https://github.com/GAMMA-UMD/GWA) - Room impulse responses in designed 3D houses, from ray tracing calibrated against an FDTD wave solver: about 2 million responses, 488 GB, from the UMD GAMMA lab. Licence: CC BY-NC 4.0.
- [Treble10-RIR](https://huggingface.co/datasets/treble-technologies/Treble10-RIR) - Mono, 6-channel and Ambisonic room impulse responses in 10 furnished rooms, from Treble SDK hybrid wave-based and geometric simulation: 3,085 responses per subset, about 61 GB, from Treble Technologies. Licence: CC BY-NC-SA 4.0.

## Plasma

- [ConStellaration](https://huggingface.co/datasets/proxima-fusion/constellaration) - Ideal-MHD equilibria (VMEC++, with DESC re-solves) and performance metrics of quasi-isodynamic stellarator plasma boundaries: about 158,000 boundaries, from Proxima Fusion. Licence: MIT.
- [GX Stellarator ITG Turbulence](https://zenodo.org/records/14867777) - Nonlinear gyrokinetic heat fluxes from GX across optimised and random stellarator flux tubes: more than 200,000 simulations, from the University of Maryland. Licence: CC BY 4.0.
- [Linear GENE ITG-TEM Dataset](https://zenodo.org/records/24384572) - Linear GENE gyrokinetic growth rates, frequencies and mode labels for tokamak ITG and TEM instabilities over six plasma parameters: 118,436 simulations, from the Korea Institute of Fusion Energy and Nanyang Technological University. Licence: CC BY 4.0.
- [QLKNN11D Training Set](https://zenodo.org/records/8017522) - Tokamak core turbulent transport fluxes from the QuaLiKiz quasilinear gyrokinetic model, for training neural surrogates: about 1 billion flux calculations, from DIFFER. Licence: CC BY 4.0.

## Related Lists

- [Awesome AI4CFD](https://github.com/WillDreamer/Awesome-AI4CFD) - Research papers on machine learning for computational fluid dynamics.
- [Awesome AI4PDE](https://github.com/lizhihao2022/Awesome-AI4PDE) - Research papers on machine learning for partial differential equations.
- [Awesome Machine Learning for Fluid Mechanics](https://github.com/ikespand/awesome-machine-learning-fluid-mechanics) - Papers, tools, courses and datasets on machine learning for fluid mechanics.
- [MIT DeCoDE Engineering Datasets](https://decode.mit.edu/projects/eng-datasets) - Engineering design datasets such as bicycles, airfoils and car meshes.
- [Scientific Databases, Datasets and Workflows](https://github.com/pc2/scientific-databases-datasets-and-workflows) - Databases and datasets across physics, chemistry, materials science and atomistic simulation.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first.

## Footnotes

Sizes, counts and licences were checked against each dataset's own page in December 2026. Licences can change, so confirm on the source page before you use the data.
