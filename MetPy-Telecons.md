Every other week MetPy developers hold a teleconference to discuss progress, open issues and pull requests, and plan the action items for the next development sprint. Notes from these calls are archived here for reference.

## 2/23/18
**Attending:** John Leeman, Ryan May, Kevin Goebbert

### Planned Satellite MetPy Mondays (Kevin)
1. CLASS data ordering
2. Reading and interpreting the data
3. Plotting

### Higher Priority Issues
* #650
* #447
* #390 - Ryan

## 1/26/18
**Attending:** John Leeman, Ryan May, Kevin Goebbert

### Discussion
#### Color maps
* Would like to add more color maps (AWIPS, GEMPAK, etc.)
* Ideally would be able to couple default ranges and boundaries with color maps.
* Unknown what format that should be (JSON?) and if defaults should be stored with the color maps or separately.

### Action Items

#### Ryan May
* Work on testing Xarray and beginning prototype integration with MetPy.

### John Leeman
Prioritize the following issues.
* [#699 - Make `lat_lon_grid_spacing` aware of sign](https://github.com/Unidata/MetPy/issues/699)
* [#409 - Add calculation for wet bulb temperature](https://github.com/Unidata/MetPy/issues/409)
* [#637 - Rossby Number](https://github.com/Unidata/MetPy/issues/637)
* [#640 - Inertial Advective Wind](https://github.com/Unidata/MetPy/issues/640)

### Kevin Goebbert
* Add 2-4 example notebooks to the Python Gallery.