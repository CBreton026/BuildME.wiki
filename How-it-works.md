BuildME runs through five steps, based on the user-defined [settings](#buildme-settings):
1. [Pre-processing](#pre-processing)
1. [Creates folder and files combinations](#creating-combinations)
1. [Simulates the scenarios](#simulating-scenarios)
1. [Calculates energy and materials requirements](#calculating-energy-and-materials)
1. [Exports results](#exporting-results)

## BuildME settings
The settings.py script is where the user must define the settings, constants and paths required for BuildME to run. Important parameters include:
- ep_version : the EnergyPlus binaries must be compatible with the ones used in the archetypes IDF files;
- climate_files_path : the BuildME climate files are provided by [Meteonorm](https://meteonorm.com/en/) and are protected under copyright (see [#48](https://github.com/nheeren/BuildME/issues/48)). BuildME users may need to provide their own climate files and change the path accordingly. Free climate files can be found on [climate.onebuilding.org](https://climate.onebuilding.org/WMO_Region_4_North_and_Central_America/default.html) or on the U.S. DOE [Prototype Building Models](https://www.energycodes.gov/prototype-building-models).
- debug_combinations : these combinations can be used for reducing runtime, e.g. to test BuildMe or to run a small subset of simulations.
- combinations : these represent all possible combinations currently supported by BuildME. This should only be run on [TODO].


_See the code [here](https://github.com/nheeren/BuildME/blob/master/BuildME/settings.py)_.


## Pre-processing
BuildME first validates if the archetype IDF files match the installed EnergyPlus binaries. It then creates the mixed mode ventilation combinations [TODO].

_See the code [here](https://github.com/nheeren/BuildME/blob/master/BuildME/pre.py)_.


## Creating combinations
In the line `simulate.create_combinations(settings.SELECTED_COMBINATION)`, SELECTED_COMBINATION can take two values defined in the [settings](#buildme-settings):
- debug_combinations : this runs a subset of total combinations
- combinations : this runs all possible BuildME combinations

_See the code [here](https://github.com/nheeren/BuildME/blob/master/BuildME/simulate.py)_.


## Simulating scenarios
[TODO]

_See the code [here](https://github.com/nheeren/BuildME/blob/master/BuildME/simulate.py)_.


## Calculating energy and materials
[TODO]

_See the code [here](https://github.com/nheeren/BuildME/blob/master/BuildME/simulate.py)_.


## Exporting results
[TODO]

_See the code [here](https://github.com/nheeren/BuildME/blob/master/BuildME/simulate.py)_.