# Creating fuselage sections

![panelling monoplace png](https://user-images.githubusercontent.com/45898359/78450551-bfc6dc80-7655-11ea-8e8d-6ecd4d14cd98.png)

LovelacePM generates and meshes fuselages and non-lifting bodies based on a type of function we call a "defsect". Defsects make it easier for the user to create fuselage sections based on less parameters than would be necessary if each of them had to be defined panel by panel or point by point. Check out our function prototype for a circular defsect:

```
def circdefsect(y_expand=1.0, z_expand=1.0, R=1.0, center=np.array([0.0, 0.0, 0.0]), cubic=True, disc=360):
    #...a bunch of code...
    
    #returning a body_section class instance:
    return body_section(coords=gen_circdefsect_coords(disc), R=R, y_expand=y_expand, z_expand=z_expand, center=center, cubic=cubic)
```

As you can see, with this defsect, we can generate a fuselage or engine section based solely on its radius, y and z axis scaling factors (so you can turn it into an elliptic section if you need one) and a position for its center point.

All defsects in LovelacePM use the argument structure above, which makes it viable to quickly switch between defsects if necessary without facing any bug.

(You don't need to worry about arguments ```cubic``` and ```disc``` for now, and we'll add detail to them in as we move forward in this tutorial, in case you eventually need them.)

## Existing defsects

LovelacePM's module "body" (automatically imported along with the rest of the program) has definitions for the following functions:

* ```circdefsect```: a defsect returning a circular body section;
* ```squaredefsect```: a defsect returning a square-shaped body section (argument R, here, denotes half of its side's length);
* ```smooth_angle_defsect_function```: this is not a defsect. This is a function that returns a defsect as a lambda function for a square-shaped defsect with ellipsoidal corners, for a smoother, more realistic depiction of some aircraft. You can input it with the following arguments:

```
smooth_angle_defsect_coords(r_1x=0.5, r_2x=0.5, r_1y=0.5, r_2y=0.5, ldisc=30, thdisc=20)
```

Above, ```r_1x``` and ```r_1y``` define semi-axis dimensions for the ellipsis in lower corners, and ```r_2x``` and ```r_2y``` do the same for the upper corners.

We've also added to this tutorial information on how to **create your own defsect geometries**, which you can read on the final section of this page.

## Building a fuselage based on individual sections

We can build a fuselage using function ```smooth_angle_defsect_coords``` as:

```
fusdefsect=smooth_angle_defsect_function(r_1x=0.5, r_2x=0.5, r_2y=0.5, r_1y=0.5, ldisc=20, thdisc=10)

sects=[
    fusdefsect(center=np.array([-spinner_length-motor_length, 0.0, motor_spinner_height]), R=0.0), \
    \
    fusdefsect(center=np.array([-motor_length, 0.0, motor_spinner_height]), \
    R=motor_width/2, z_expand=radiator_height/motor_width), \
    \
    fusdefsect(center=np.array([-screen_aft_projection, 0.0, (fuselage_height-cabin_screen_height)/2]), \
    R=(fuselage_height-cabin_screen_height)/2, \
    y_expand=motor_width/(fuselage_height-cabin_screen_height)), \
    \
    fusdefsect(center=np.array([-cabin_aft_projection, 0.0, fuselage_height/2]), \
    R=fuselage_width/2, z_expand=fuselage_height/fuselage_width), \
    \
    fusdefsect(center=np.array([cabin_length-cabin_aft_projection, 0.0, fuselage_height/2]), \
    R=fuselage_width/2, z_expand=fuselage_height/fuselage_width), \
    \
    fusdefsect(center=np.array([cabin_length-cabin_aft_projection+tailcone_length, 0.0, tailcone_height]), R=0.0)
]

fuselage=body(sld, sections=sects)
```

The pieces of code above may seem a little bit complicated and daunting at first, but they are actually just geometry definitions:

Above, we define:

* A ```R=0.0``` section for our nose/propeller spinner;
* A flattened, ```z_expand<1``` section to indicate our aircraft's radiator intake;
* Another section where our windscreen begins and the fire-wall and engine mount should be located;
* Another section where the windscreen ends and the actual cabin begins;
* Another identical section where the cabin should end;
* Another ```R=0.0``` section to indicate the tip of our tail cone.

We finish by providing our "body" class constructor with a list of our sections, ordered positively in the x-axis.

With the lines of code above, we can visualize, using method ```aircraft.plot_input()```, the fuselage we have created:

![monoplane_fuselage](https://user-images.githubusercontent.com/45898359/78451460-3961c900-765c-11ea-9fc6-95d2cc5015c6.png)

## Mixing defsects

It is possible to use different defsects to compose the same body. This is where argument ```disc``` we have used above comes in.

A body, in LovelacePM, is initially discretized in quadrilateral panels which allow for detection of its intersections with nearby wings and fins (which is essentially what ```wing.trim_bybody()```, which we've used in the past tutorial, does). This discretization (which is purely geometric and has no relationship with aerodynamic panels) is ran automatically as "body" class is instantiated.

A circular defsect produces a circular-shaped wing section discretized in "```disc```" of those input panels.

For function ```wing.trim_bybody()``` to work, if we add another, square defsect to the fuselage, we have to guarantee it is discretized with the same number of input panels - so that they can correctly connect our two body sections.

Thus, to concatenate a circular and a square defsect in a body, we can use:

```
body(sld, sects=[..., circdefsect(..., disc=360), squaredefsect(..., disc=360), ...])
```

Function ```smooth_angle_defsect_function``` accepts arguments ```ldisc``` and ```thdisc```, defining respectively a discretization pattern for the straight line segments and the ellipsoidal corners of its returned defsect: its total number of input panels is ```8*ldisc+4*thdisc```.

You can check the default values for discretization variables in each defsect's documentation:

```
from LovelacePM import *; from LovelacePM.documentation import *
help(circdefsect)
#...
```

# Tails, vertical surfaces and wing dihedral

We can create vertical and horizontal fins using the same procedures we have used in tutorial 1 to create a simple wing.

For a horizontal tail:

```
#horizontal tail ("empenage")

horzemp_tip1=wing_section(afl='atr_emp', CA_position=np.array([cabin_length-cabin_aft_projection+tailcone_length-0.75*emph_c-emph_offset, -emph_b/2, emph_height]), \
    c=emph_c*emph_taper, inverse=True, xdisc=20, closed=True)

horzemp_root1=wing_section(afl='atr_emp', CA_position=np.array([cabin_length-cabin_aft_projection+tailcone_length-0.75*emph_c-emph_offset, 0.0, emph_height]), \
    c=emph_c, inverse=True, xdisc=20)

horzemp1_quad=wing_quadrant(sld, sect1=horzemp_tip1, sect2=horzemp_root1)
horzemp1=wing(sld, wingquads=[horzemp1_quad])

#trimming our rightmost section so as to not penetrate the fuselage
horzemp1.trim_bybody(fuselage, sectside=2)

horzemp_tip2=wing_section(afl='atr_emp', CA_position=np.array([cabin_length-cabin_aft_projection+tailcone_length-0.75*emph_c-emph_offset, emph_b/2, emph_height]), \
    c=emph_c*emph_taper, inverse=True, xdisc=20, closed=True)

horzemp_root2=wing_section(afl='atr_emp', CA_position=np.array([cabin_length-cabin_aft_projection+tailcone_length-0.75*emph_c-emph_offset, 0.0, emph_height]), \
    c=emph_c, inverse=True, xdisc=20)

horzemp2_quad=wing_quadrant(sld, sect2=horzemp_tip2, sect1=horzemp_root2)
horzemp2=wing(sld, wingquads=[horzemp2_quad])

#same for leftmost section
horzemp2.trim_bybody(fuselage, sectside=1)
```

For a vertical tail, we can use:

```
#vertical tail (empenage)
vertemp_root=wing_section(c=empv_c, afl='atr_rud', CA_position=np.array([cabin_length-cabin_aft_projection+tailcone_length-0.75*empv_c-empv_offset, 0.0, empv_height]), \
    gamma=-90.0, xdisc=15)

vertemp_tip=wing_section(c=empv_c*empv_taper, afl='atr_rud', CA_position=np.array([cabin_length-cabin_aft_projection+tailcone_length-0.75*empv_c-empv_offset, 0.0, empv_height+empv_b]), \
    gamma=-90.0, xdisc=15, closed=True)

vertemp_quad=wing_quadrant(sld, sect1=vertemp_tip, sect2=vertemp_root)
vertemp=wing(sld, wingquads=[vertemp_quad])

#trimming our lowest section so as to not penetrate the fuselage
vertemp.trim_bybody(fuselage, sectside=2)
```

You can see that, in defining sections for our vertical tail, we have added an extra argument we hadn't used before:

```
... gamma=-90.0, ...
```

Variable gamma indicates an angle by which your airfoil will be rotated around x-axis before being applied into a wing section.

In a vertical fin, gamma should be set to -90 degrees so as to give us a downward pointing surface, in z-axis. ```gamma=-90.0``` specifies that our airfoil should be projected into xy plane, and not into yz plane as it would be with default value ```gamma=0.0```.

We can also add dihedral to our wings using argument gamma:

```
tip_1=wing_section(afl='atr_foil', afldir=os.getcwd(), c=c*taper, CA_position=np.array([0.0, -b/2, wing_height+tan(radians(dihedral))*b/2]), \
gamma=-dihedral, xdisc=20, closed=True)

tip_2=wing_section(afl='atr_foil', afldir=os.getcwd(), c=c*taper, CA_position=np.array([0.0, b/2, wing_height+tan(radians(dihedral))*b/2]), \
gamma=dihedral, xdisc=20, closed=True)
```

Note that ```gamma``` indicates an angle by which we'll rotate our airfoil points around x-axis, not the dihedral angle itself. That's why we have, above, defined ```gamma=-dihedral``` for our left wing and ```gamma=dihedral``` for our right wing.

We now have our geometry for a complete monoplane:

![monoplane](https://user-images.githubusercontent.com/45898359/78452265-b727d380-7660-11ea-9b7b-9762c1ab38fb.png)
![panelling monoplace](https://user-images.githubusercontent.com/45898359/78452267-b8f19700-7660-11ea-9a8f-dccade9b96c1.png)

# Things to think about when meshing bodies

Remember that method ```body.patchcompose()``` was used for meshing our body in tutorial 2?

This method should be ran **after wing.patchcompose() is ran for all connected lifting surfaces**. ```body.patchcompose()``` fetches information from panels belonging to previously defined wings so as to mesh our fuselage. Thus, fuselage meshing obeys previous wing meshes, and not otherwise.

Thus, bodies should be meshed after all connected lifting surfaces - otherwise ```body.patchcompose()``` will issue error messages.

Also, in a previous tutorial, we have used arguments ```leftqueue```, ```rightqueue```, ```upqueue``` and ```lowqueue```: these lists should be provided with connected lifting surfaces **ordered positively in x-axis**. This convention is necessary for panel locations to be defined exactly as necessary to avoid panels with an area too small, which can lead to numerical imprecisions.

Adding an excessively fine mesh definition may also lead to those such erros, and you might get warnings from the program.

If any panel displays an area too small, a warning will be issued in ```stdio```:

```WARNING: panel 3249 displayed incoherent area 0.0000036 with 3 lines```

When adding vortex line segments, LovelacePM ignores lines of length smaller than a minimum tolerance so as to make possible to generate geometries such as sphere poles and tail cone tips without creating length-0 vortex line segments.

If more than one line in a single vortex ring is ignored, it will only have two line segments and would therefore not be a panel at all! In that case, the following warning will be issued:

```WARNING: panel 3249 displayed incoherent area 0.0 with 2 lines```

To solve the warnings above, **using coarser meshes** (throught arguments ```xdisc```, ```ydisc```, ```thdisc_upright```, etc.) **is usually a solution**.

You can also plot your mesh as a wireframe using ```aircraft.plotgeometry()```, which allows you to identify where exactly the mesh is excessively fine.

# Creating your own defsect

You can create your own defsect to suit your customized fuselage definitions!

As we can see in documentation for class "body_section":

```
>>from LovelacePM import *; from LovelacePM.documentation import *
>>print(body.body_section.__doc__)

Class computing information about a section of a body in the yz plane. Should be lined, in body class instances, in the direction of the x axis.

=========
variables
=========

R: biggest dimension
coords: coordinates of points (array of shape (npoints, 3))
thetas: array with polar coordinates of points (positive as counterclockwise around x axis, on yz plane. 0 on z axis, ranging from -pi to pi)
Rs: correspondent radii, used along with array thetas
center: the sections center, around which polar coordinates will be calculated
polar_rule: lambda returning R with th=theta (polar coordinate as described before) argument. Defined as spline or linear interpolation, according to argument in constructor
...
```

A defsect is essentially a function which defines these variables according to arguments (check doc at ```print(body.body_section.__init__.__doc__)``` to see how to define these variables with "body_section" class's constructor).

For example, ```circdefsect()```'s prototype is written as:

```
def circdefsect(y_expand=1.0, z_expand=1.0, R=1.0, center=np.array([0.0, 0.0, 0.0]), cubic=True, disc=360): #generate circular defsect based on 
    #discretization necessities
    return body_section(coords=gen_circdefsect_coords(disc), R=R, y_expand=y_expand, z_expand=z_expand, center=center, cubic=cubic)
```

While ```gen_circdefsect_coords()``` is as:

```
def gen_circdefsect_coords(disc): #present input coordinates for circular defsect
    thetas=np.linspace(-pi, pi, disc)
    return np.vstack((np.sin(thetas), np.cos(thetas))).T
```

You can also use functions ```linear_pts``` and ```elliptic_pts``` to assist in your writing of a defsect.
Their documentation is available at:

```
>>from LovelacePM import *; from LovelacePM.documentation import *
>>help(utils.linear_pts)
>>help(utils.elliptic_pts)
```