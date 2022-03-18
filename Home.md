# BuildME
Welcome to the BuildME wiki!

1. [What Is BuildME?](#1)
2. [How does BuildME work?](#2)
3. [How can I contribute?](#3)

## What is Buildme? <a id="1"></a>
BuildME is a framework to calculate building material & energy expenditures. This model was originally developed by Niko Heeren for the work on the [UNEP IRP report on Ressource Efficiency](https://doi.org/10.5281/zenodo.3542680). It has since been further developed, and used in [other publications](https://github.com/nheeren/BuildME#readme).

## How does BuildME work? <a id="2"></a>
The BuildME framework builds on [EnergyPlus](https://energyplus.net/), which is a free, open-source, and cross-platform whole building energy simulation program. BuildME reads and interacts with EnergyPlus input data files (IDF) through the great [eppy](https://github.com/santoshphilip/eppy) package.

BuildME generates a combination of archetypes based on user-defined settings: occupation type, energy standards, ressource efficiency scenarios, climate regions, climate scenarios and cooling model. It then simulates the archetypes in EnergyPlus, calculates the energy and material intensities, and exports the results.

## How can I contribute? <a id="3"></a>
Coming soon.