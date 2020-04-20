# My first wing

![ONERAM6_CL](https://user-images.githubusercontent.com/45898359/78394970-f7387900-75c2-11ea-8653-5a485b19ed6c.png)

You can install LovelacePM's most recent stable distribution via pip:

```
pip3 install LovelacePM
```

**Note that, on Windows, pip might require that you install [Visual C++ Compiler for Python](https://wiki.python.org/moin/WindowsCompilers), which is needed for compilation of FORTRAN modules.**

Or else clone this repository, navigate to its folder and execute:

```
pip3 install -e .
```

You can then import the package with:

```
from LovelacePM import *

#for documentation only, kept separate for memory saving:
from LovelacePM.documentation import *
```

## Adding a Windows multiprocessing recursion guard

On Windows, a script which executes a default multiprocessing package dependent program (such as LovelacePM) needs a guard against recursive multiprocessing. LovelacePM implements it with a function called ```multiprocess_guard()```, which you can use as:

```
from LovelacePM import *
if multiprocess_guard():
    #do everything here
```

This guard is close to the standard ```if __name__=='__main__'``` guard, but allows your script to be ran from APIs which execute it as a subprocess other than "main" (such as [openMDAO](https://openmdao.org/)).

## Defining a solid

LovelacePM bases its analysis on Solid class, the instances of which contain information about vortexes, panels and solution results. To instantiate a solid, simply use:

```
sld=Solid()
```

## Defining wing sections

Wing sections can be defined with their own specific class. You can define wing sections with:

```
b=1.1963; croot=0.806; taper=0.56; sweep=26.7

root_sect=wing_section(afl='onerad', c=croot, xdisc=30, sweep=sweep) #CA_position set to origin as default
left_tip_sect=wing_section(afl='onerad', c=croot*taper, CA_position=np.array([b*tan(radians(sweep)), -b, 0.0]), closed=True, xdisc=30, sweep=sweep)
right_tip_sect=wing_section(afl='onerad', c=croot*taper, CA_position=np.array([b*tan(radians(sweep)), b, 0.0]), closed=True, xdisc=30, sweep=sweep)
```

File for airfoil "onerad.dat" [(you can get it here in Selig format)](http://airfoiltools.com/airfoil/seligdatfile?airfoil=oa209-il) should be in your directory for the code above to fetch the airfoil's coordinates.

In the code above:
* ```CA_position``` defines the section's quarter chord position.
* Argument ```afl``` indicates the name of a Selig format (with extension ".dat") airfoil file located within you analysis directory. Another directory can be selected with keyword argument ```afldir```;
* Argument ```xdisc``` sets the number of chordwise panels the wing should be discretized with;
* Argument ```closed``` defines the wing section as a closed wing tip;
* Argument ```sweep``` applies sweep effects on the airfoil's thickness as it is imported from its file.

## Mending your wing

You can compose your wing with:

```
left_wingquad=wing_quadrant(sld, sect1=left_tip_sect, sect2=root_sect)
right_wingquad=wing_quadrant(sld, sect1=root_sect, sect2=right_tip_sect)
wng=wing(sld, wingquads=[left_wingquad, right_wingquad])
```

Above, we have united each two wing sections (from left to right) in a wing quadrant. A sequence of wing sections can be mended into a wing, also from left to right.

## Building an aircraft and meshing it

You can build an aircraft with:

```
acft=aircraft(sld, elems=[wng])
alpha=5.0; Uinf=10.0
acft.edit_parameters({'a':alpha, 'Uinf':Uinf, 'M':0.5})

wng.patchcompose(ydisc=50)
acft.addwake()
acft.plotgeometry()
```

Above, we have provided our wing to "aircraft" class's constructor. Then, we have edited (through a dictionary which can accept key parameters 'a' (AOA, degrees), 'b' (sideslip, degrees), 'p' (x axis normalized angular velocity, radians), 'q' (y-axis ") and 'r' (z-axis ")) your analysis to fit your desired freestream parameters.

```acft.plotgeometry()``` should give us the wireframe plot below:

![ONERAWING](https://user-images.githubusercontent.com/45898359/78394683-71b4c900-75c2-11ea-9a42-7bd722d41f7c.png)

Note that, above, method ```addwake()``` has been executed after parameter definition and ```patchcompose``` method execution (which creates a panel patch meshing the wing into ```ydisc``` spanwise panels).

## Simulating your wing

You can run a Poisson equation solver and collect results with:

```
acft.eulersolve()
acft.forces_report()
acft.stabreport()
plot_Cls(sld, wings=[wng])
plot_Cds(sld, wings=[wng])
plot_Cms(sld, wings=[wng])
plot_Cps(sld, elems=[wng])
```

The methods called above should give you aerodynamic coefficients and pressure coefficients as they're distributed along the wing. For your sectional lift coefficient, as an example, you get:

![ONERAM6_CLdist](https://user-images.githubusercontent.com/45898359/78395400-cc025980-75c3-11ea-8fd9-4fc96c74ef5b.png)

(Note that, since our first analysis was purely inviscid, some weird drag coefficients may arise. That is perfectly natural and will be overridden as we add viscous corrections. Check the next tutorial for further guidance on how to add them.)

You can also re-run calculations after changing parameters with method ```acft.resolve()```, which has the same structure as ```acft.eulersolve()```:

```
acft.edit_parameters({'a':10.0})
acft.resolve()
```

To save RAM, you can also delete your AIC matrixes using ```sld.aic_memory_clean()``` before other tasks are ran.