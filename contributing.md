# Contribution Guidelines

Thank you for helping. This list is only useful if every entry is accurate, so please read this page before opening a pull request.

## What belongs here

**Scope:** simulation data from engineering physics, meaning the physics that shapes real products:

- Fluid dynamics and aerodynamics
- Heat transfer
- Solid and structural mechanics
- Fluid-structure interaction
- Combustion and reacting flows
- Multiphase flows
- Electromagnetics
- Acoustics
- Plasma
- Electrochemistry
- Manufacturing processes, such as casting, forming and machining

Multi-physics collections are included when most of their data falls in these areas.

Out of scope: weather and climate, materials and molecular simulation, astrophysics and particle physics.

A dataset can be added if it meets all of these:

- It contains results of physics simulations, or experiments, that people can download or query today.
- It is large enough to train or test a machine learning model: dozens of simulations or more.
- It has a page that explains what is in it and how to get it.
- It is not a copy or a subset of a dataset already on the list.

Papers, models and software tools do not belong here. Add them to one of the [related lists](README.md#related-lists).

## How to add a dataset

1. Search the list and the open pull requests to make sure the dataset is not already there.
2. Add one dataset per pull request.
3. Put it in the right category, in alphabetical order.
4. Use this exact format:

   ```markdown
   - [Dataset Name](https://link-to-dataset) - What it contains, how many samples, the solver used and the size. Licence: CC BY 4.0.
   ```

5. Fill in every item of the pull request template, including a link to where the licence is stated.

## Writing the description

- Start with a capital letter and end with a full stop.
- Say what the data is, not how good it is. No marketing words such as "best", "largest" or "revolutionary".
- Give numbers the source page states. Do not round them up.
- End with the licence exactly as the source states it. If the source states no licence, write `Licence: not stated.`

## Rules

- Link to the dataset's own page. Never upload copies of data to this repository.
- If you made the dataset, say so in the pull request. Your own work is welcome.
- Pull requests that are missing information get a comment. If there is no reply within 15 days, they are closed.

## Fixing or removing an entry

Open an issue or a pull request if you find a dead link, a wrong number or a changed licence, with a link to the source. An entry is removed if its data cannot be reached for 30 days, or if its owners ask for it to be removed.
