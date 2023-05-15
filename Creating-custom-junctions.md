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

Only `data` and `Composite` blocks are allowed at the "root level". All other types must be enclosed inside a `Composite` block. Note that `Composite` blocks are treated as unions by default, so any point in any subshapes will be included. Intersect blocks include only points that are inside all of the shapes specified in the contents of the block. Union blocks include points that are inside any of their content shapes. Difference blocks contain points which are inside the first shape in the block, but not the second.

## specifying junction shapes
Shapes are described using [constructive solid geometry](https://en.wikipedia.org/wiki/Constructive_solid_geometry) (CSG). Shapes are described as nested intersections, unions or compliments of primitive shapes. For example, the following code sample will produce a cylinder stacked on top of a box:
```
union() {
  Box([0,0,0],[1,1,1]);
  Cylinder([0.5,0.5,1],1,0.5)
}
```
### primitives
Primitives are specified using the following format, <primitive type>(<parameters>). The following primitives are available
* `Box(vec(x1,y1,z1),vec(x2,y2,z2))`: creates an axis aligned box that includes all points (x,y,z) such that x1<x<x2, y1<y<y2, and z1<z<z2.
* `Plane(n, o)`: n should be a vector (specified by `vec(n1,n2,n3)` or `[n1,n2,n3]` and `o` should be a real number). `n` gives the normal vector to the plane, and `o` gives the displacement of the plane from the origin along the vector `n`. All points "below" the plane (![r.n<o](https://latex.codecogs.com/svg.image?\bf{r}\cdot\bf{n}<o)) are included while all points above the plane are excluded.
* `Sphere(c,r)`: c should be a vector and r should be a real number. `c` gives the center of the sphere and `r` gives its radius.
* `Cylinder(c,h,r)` or `Cylinder(c,h,r1,r2)`: `c` should be a vector, `h`,`r`, `r1`,`r2` should all be real numbers. `c` gives the base of the cylinder as a position while `h` specifies height and `r` the radius. The axis of the cylinder is always taken to point in the z direction, cylinders rotated about other axes can be obtained by applying a rotation. If both `r1` and `r2` are supplied, then `r1` is taken to be the radius at the base of the cylinder, and `r2` is the radius at the top. For instance, `Cylinder([0,0,0],1,1,0)` will produce a cone with a base at the origin extending up to the point `[0,0,1]`.
### combinations
The following groupings for combinations of objects are available:
* `Composite` equivalent to `union`
* `data` equivalent to `union`
* `union() { obj1();obj2(); }` Take points from either object, i.e. a point is in a `union` if it is in either `obj1` or `obj2`
* `intersect() { obj1();obj2(); }` Take points in both objects, i.e. a point is in an `intersect` if it is in both `obj1` and `obj2`
* `difference() { obj1();obj2(); }` Take points from the second object subtracted from the first, i.e. a point is in a `difference` if it is in `obj1` but not `obj2`
 
## specifying pulses
Incident EM pulses are specified inside junction files using data blocks. Currently, there are two types of field source available, `Gaussian_source`, and `CW_source` which describe a Gaussian envelope and continuous wave respectively. `Gaussian_source` requires 6 arguments and has a call signature `Gaussian_source(component, wavelength, amplitude, width, phase, region)`.
1. `component` can be `"Ex"`, `"Ey"`, `"Ez"` for electric fields polarized along the given direction or `"Hx"`, `"Hy"`, or `"Hz"` for magnetic sources. Elliptical polarization can be produced by using a combination of multiple overlapping sources.
2. `wavelength` specifies the pulse wavelength in um.
3. `amplitude` specifies the amplitude of the pulse (in arbitrary units).
4. `width` specifies the width of the pulse in fs (the standard deviation).
5. `phase` specifies the Carrier-Envelope-Phase (CEP) of the pulse.
6. `geometry` specifies the region in which the source is produced. This always is the last argument (even if named arguments were supplied) it be a type `Box`.
Optional arguments:
7. `start_time` the start time for the pulse in f_s. Note that this is not the center of the pulse, but the center translated by `n_w*w` oscillation periods.
8. `cutoff` Since we can't run simulations for indefinite amounts of time, we have to end the simulation at some point. `cutoff` specifies the number of standard deviations to include in the envelope. Thus, the simulation is run for `start_time+2*cutoff*width` fs.

The format for `CW_source` is `CW_source(component, wavelength, amplitude, start_time, end_time, geometry)`:
1. `component` can be `"Ex"`, `"Ey"`, `"Ez"` for electric fields polarized along the given direction or `"Hx"`, `"Hy"`, or `"Hz"` for magnetic sources. Elliptical polarization can be produced by using a combination of multiple overlapping sources.
2. `wavelength` specifies the pulse wavelength in um.
3. `amplitude` specifies the amplitude of the pulse (in arbitrary units).
4. `start_time` specifies the starting time in fs.
5. `end_time` specifies the starting time in fs.
6. `geometry` specifies the region in which the source is produced. This always is the last argument (even if named arguments were supplied) it be a type `Box`.