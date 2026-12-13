# Awesome Physics Simulation Datasets [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Numerical simulations of fluids, heat and solids, released as open data for training and testing machine learning models.

Physics has no Common Crawl. Open simulation data exists, but it is scattered across GitHub, Hugging Face, Zenodo and lab websites. This list collects the datasets worth using, and states each one's size, solver and licence.

Licences decide what you can build. CC BY, CC BY-SA, ODC-By, ODbL, MIT and Apache 2.0 allow commercial use with attribution, and share-alike licences add conditions. Licences marked NC are for non-commercial use only. Where a source states no licence, the entry says so.

## Contents

- [Multi-Physics Collections](#multi-physics-collections)
- [External Aerodynamics](#external-aerodynamics)
- [Fluids, Heat and Turbulence](#fluids-heat-and-turbulence)
- [Solid Mechanics and Manufacturing](#solid-mechanics-and-manufacturing)

## Multi-Physics Collections

- [PDEBench](https://github.com/pdebench/PDEBench) - Simulations of standard equations such as advection, Burgers, diffusion-reaction, Darcy flow, shallow water and compressible Navier-Stokes, stored as HDF5 on the DaRUS repository. Licence: CC BY 4.0.
- [PLAID Datasets](https://plaid-lib.github.io/datasets) - Mesh-based simulations in one shared format with fixed train and test splits, covering structural mechanics and aerodynamics. Licence: varies by dataset; the six original datasets use CC BY-SA 4.0 and the AirfRANS variants use ODbL.
- [The Well](https://github.com/PolymathicAI/the_well) - About 15 TB across 16 datasets in fluid dynamics, biology, acoustics and astrophysics, with a PyTorch loader. Licence: CC BY 4.0, per its paper.

## External Aerodynamics

- [AhmedML](https://huggingface.co/datasets/neashton/ahmedml) - Scale-resolving CFD of 500 variants of the Ahmed body, a simplified car shape, about 3 TB. Licence: CC BY-SA 4.0.
- [AirfRANS](https://github.com/Extrality/AirfRANS) - RANS simulations of 1,000 2D airfoils run with OpenFOAM and validated against NASA experiments. Licence: ODbL 1.0.
- [DrivAerML](https://huggingface.co/datasets/neashton/drivaerml) - Hybrid RANS-LES of DrivAer road-car variants, with 484 of 500 runs public, about 31 TB. Licence: CC BY-SA 4.0.
- [DrivAerNet++](https://github.com/Mohamedelrefaie/DrivAerNet) - Full 3D flow fields for 8,150 car designs, hosted on Harvard Dataverse, about 39 TB by the authors' count and about 11.7 TB as downloaded. Licence: CC BY-NC 4.0.
- [SHIFT-SUV](https://huggingface.co/datasets/luminary-shift/SUV) - About 4,000 transient scale-resolving simulations of AeroSUV variants from Luminary Cloud, with access after sign-up. Licence: CC BY-NC 4.0.
- [SHIFT-Wing](https://huggingface.co/datasets/luminary-shift/WING) - Thousands of transonic wing variants of the NASA Common Research Model from Luminary Cloud, with access after sign-up. Licence: CC BY-NC 4.0.
- [WindsorML](https://huggingface.co/datasets/neashton/windsorml) - Wall-modelled LES of 355 variants of the Windsor body, 350 of them downloadable, on more than 280 million cells, about 8 TB. Licence: CC BY-SA 4.0.

## Fluids, Heat and Turbulence

- [BLASTNet](https://blastnet.github.io) - About 4.8 TB of reacting and non-reacting turbulent flow simulations, mostly contributed by the community and shared through Kaggle. Licence: CC BY-NC-SA 4.0.
- [BubbleML 2.0](https://huggingface.co/datasets/hpcforge/BubbleML_2) - More than 160 2D boiling simulations across three fluids, run with Flash-X, with train and test splits. Licence: CC BY-NC-SA 4.0 on Hugging Face (the paper states CC BY 4.0).
- [CFDBench](https://github.com/luo-yining/CFDBench) - About 302,000 frames of four classic flows (cavity, tube, dam and cylinder) with varied boundary conditions, geometries and fluid properties. Licence: Apache 2.0, per its Hugging Face dataset card.
- [FlowBench](https://huggingface.co/datasets/BGLab/FlowBench) - More than 10,000 fully resolved simulations of flow, and of flow with heat transfer, around complex 2D and 3D shapes. Licence: CC BY-NC 4.0.
- [Johns Hopkins Turbulence Database](https://turbulence.idies.jhu.edu) - Petabyte-scale direct numerical simulations of turbulence, including isotropic, channel and MHD flows, queried online or cut out as HDF5. Licence: ODC-By.
- [MeshGraphNets Datasets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) - DeepMind's mesh-based simulations of cylinder flow, airfoils, deforming plates, flags and cloth interacting with a sphere in TFRecord format. Licence: not stated for the data (the code is Apache 2.0).

## Solid Mechanics and Manufacturing

- [Mechanical MNIST](https://github.com/elejeune11/Mechanical-MNIST) - Collections of 70,000 finite element simulations each of 2D heterogeneous materials under large deformation, run with FEniCS. Licence: CC BY-SA 4.0.
- [SimJEB](https://simjeb.github.io) - Structural simulations of 381 crowdsourced jet engine bracket designs, each with CAD, meshes and results for four load cases. Licence: ODC-By, per the dataset description (the Dataverse licence field says CC0 1.0).
- [SIMSHIFT](https://github.com/psetinek/simshift) - Industrial simulations of hot rolling, sheet metal forming, electric motor rotors and heat sinks, split to test models under shifted conditions. Licence: MIT.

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
