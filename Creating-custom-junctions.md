# introduction
Junctions are saved in the junctions folder of the repository directory. Each folder within contains two files, `junc_template.geom` and `params.conf`. The `junc_template.geom` file is not used directly, rather when the script `set_dims.py` is called, the `junc_template.geom` file is read and a modified version is sent to stdout. This lets us automatically alter junction geometries in predefined shell scripts. Just remember that the `geom_fname` field in your `params.conf` field should refer to whatever file you use to save the output of `set_dims.py` and _not_ `junc_template.geom`.

# The .geom file format
Junction parameters are saved in .geom files. These use constructive solid geometry to generate geometry used during simulations. Specification is divided into blocks, blocks start with a type indicator, followed by options enclosed in parenthesis. The contents of blocks are enclosed between curly braces. The general format is as follows,

```
<type_indicator>(<option 1>, <option 2>, ...) {
  <contents>
}```
The `type_indicator` may be any of the following:
```
data
Composite
intersect
union
difference```
`data` blocks are used to set miscellaneous variables and parameters. Pretty much anything that isn't problem geometry should be placed in a `data` block. `Composite` blocks specify problem geometry. When performing FDTD simulations, we need to specify macroscopic properties of each material in the simulation. Material properties are expressed as options, and the shape of the material is specified by the contents of the block. More information is given in the Composite blocks section.

Only `data` and `Composite` blocks are allowed at the "root level". All other types must be enclosed inside a `Composite` block. Intersect blocks include only points that are inside all of the shapes specified in the contents of the block. Union blocks include points that are inside any of their content shapes. Difference blocks contain points which are inside the first shape in the block, but not the second.

# specifying pulses
Incident EM pulses are specified inside junction files using `data` blocks. For any EM source, the first option should always be `type=field_source`. The second option should be `envelope = "<envelope type>(parameters)"`. Currently, the only allowed values for `envelope_type` are `Gaussian` and `Continuous`.
The format for specifying a Gaussian envelope is `Gaussian(component, f, w, t_s, n_w, a)`. 
1. `component` can be `Ex`, `Ey`, `Ez` for electric fields polarized along the given direction or `Hx`, `Hy`, or `Hz` for magnetic sources. Elliptical polarization can be produced by using a combination of multiple overlapping sources.
2. `f` specifies the pulse frequency in meep units. See [units in meep](https://meep.readthedocs.io/en/latest/Introduction/#units-in-meep) for more information. Note that the conversion factor between meep units and micrometers, `a`, listed in the meep documentation can be set by the `um_scale` field in the parameters file.
3. `w` specifies the width of the pulse. Note that the units are oscillation periods rather than meep units or femtoseconds. Thus, the width of the pulse in meep time units is `w*f` rather than `w`.
4. `t_s` the start time for the pulse. Note that this is not the center of the pulse, but the center translated by `n_w*w` oscillation periods.
5. `n_w` Since we can't run simulations for indefinite amounts of time, we have to end the simulation at some point. `n_w` specifies the number of standard deviations to include in the envelope.
6. `a`: the amplitude of the pulse. As long as the problem only considers linear materials, this parameter should be set to unity. The amplitude can be adjusted after running simulations by applying a constant scaling factor.