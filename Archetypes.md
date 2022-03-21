The current BuildME archetypes are derived from the U.S. Department of Energy (DOE) [Prototype Building Models](https://www.energycodes.gov/prototype-building-models), which include 16 commercial building types, a single-family detached house, and a multi-family low-rise apartment building.

## Currently available archetypes
### Commercial archetypes
The U.S. DOE commercial reference building models are available for different standards/categories:
- IECC
- ANSI/ASHRAE/IES Standard 90.1
- [New construction](https://www.energy.gov/eere/buildings/new-construction-commercial-reference-buildings)
- [Existing buildings constructed in or after 1980 ("post-1980")](https://www.energy.gov/eere/buildings/existing-commercial-reference-buildings-constructed-or-after-1980)
- [Existing buildings constructed before 1980 ("pre-1980")](https://www.energy.gov/eere/buildings/existing-commercial-reference-buildings-constructed-1980)

BuildME currently supports the [TODO].

| Commercial archetypes  | Floor Area (FT<sup>2</sup>) |Number of floors|Included in BuildME |
|:--- |---:|---:|:---:|
| Small Office                 |5 500  |1 | <ul><li>- [ ] </li> |
| Medium Office                |53 628 |3 | <ul><li>- [ ] </li> |
| Large Office                 |498 588|12| <ul><li>- [ ] </li> |
| Stand-alone Retail           |24 962 |1 | <ul><li>- [ ] </li> |
| Strip Mall                   |22 500 |1 | <ul><li>- [ ] </li> |
| Primary School               |73 960 |1 | <ul><li>- [ ] </li> |
| Secondary School             |210 887|2 | <ul><li>- [ ] </li> |
| Outpatient Healthcare        |40 946 |3 | <ul><li>- [ ] </li> |
| Hospital                     |241 351|5 | <ul><li>- [ ] </li> |
| Small Hotel                  |43 200 |4 | <ul><li>- [ ] </li> |
| Large Hotel                  |122 120|6 | <ul><li>- [ ] </li> |
| Warehouse (non-refrigerated) |52 045 |1 | <ul><li>- [ ] </li> |
| Quick Service Restaurant     |2 500  |1 | <ul><li>- [ ] </li> |
| Full Service Restaurant      |5 500  |1 | <ul><li>- [ ] </li> |
| Mid-rise Apartment           |33 740 |4 | <ul><li>- [ ] </li> |
| High-rise Apartment          |N/A    |N/A | <ul><li>- [ ] </li> |
| Supermarket                  |45 000 |1 | <ul><li>- [ ] </li> |

More information on the BuildME commercial archetypes is available here:
- [Large office building](https://github.com/nheeren/BuildME/blob/master/docs/archetypes/Office.md)
- [Residential tower](https://github.com/nheeren/BuildME/blob/master/docs/archetypes/RT/doc_RT.md)


The U.S. DOE prototypes are further described in:
- Deru et al. 2011. US Department of Energy commercial reference building models of the national building stock. [https://doi.org/10.2172/1009264
 ](https://doi.org/10.2172/1009264)

### Residential archetypes
The U.S. DOE residential IECC archetypes can be further fragmented based on:
- Heating System Type (electric resistance, gas furnace, oil furnace, heat pump)
- Foundation Type (slab, crawlspace, heated basement, unheated basement)

BuildME currently supports [TODO] category.

| Residential archetypes  | Included Heating System Types | Included Foundation Types |
|:--- |:---|:---|
| Single-family detached | <ul><li>- [ ] Electric resistance </li><li>- [ ] Gas furnace </li><li>- [ ] Oil furnace </li><li>- [ ] Heat pump </li> | <ul><li>- [ ] Slab </li><li>- [ ] Crawlspace </li><li>- [ ] Heated basement </li><li>- [ ] Unheated basement </li>|
| Multi-family low-rise apartment |  <ul><li>- [ ] Electric resistance </li><li>- [ ] Gas furnace </li><li>- [ ] Oil furnace </li><li>- [ ] Heat pump </li> | <ul><li>- [ ] Slab </li><li>- [ ] Crawlspace </li><li>- [ ] Heated basement </li><li>- [ ] Unheated basement </li>|

More information on the BuildME residential archetypes is available here:
- [Residential archetypes](https://github.com/nheeren/BuildME/blob/master/docs/archetypes/New_residential_archetypes/Docs_new_archetypes.md)


The U.S. DOE residential archetypes are further described in:
- Kneifel. 2012. Prototype Residential Building Designs for Energy and Sustainability Assessment. [https://doi.org/10.6028/NIST.TN.1765](https://doi.org/10.6028/NIST.TN.1765)

## Adapting custom archetypes
To be compatible with BuildME, custom archetypes must meet [TODO] criterias:
- The IDF file must be from a [compatible EnergyPlus version](https://github.com/nheeren/BuildME/blob/master/docs/energyplus.md);
- The archetype must be compatible with one of BuildME's [four energy standards](https://github.com/nheeren/BuildME/blob/master/docs/algorithm.md) ('non-standard', 'standard', 'efficient', 'ZEB').
