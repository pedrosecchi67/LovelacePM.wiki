# Your first aircraft

![fullconfig](https://user-images.githubusercontent.com/45898359/78396698-30beb380-75c6-11ea-843e-53c584986937.png)

## Setting up the multiprocessing guard

Like we did in our last tutorial, we can add the default LovelacePM Windows recursive multiprocessing guard as:

```
from LovelacePM import *
if multiprocess_guard():
    sld=Solid()
    #...
```

## Creating a viscous polar

You can use our Xfoil automation to generate a viscous polar with:

```
n4412_polar=polar_correction(name='n4412')
```

With Selig file for airfoil NACA-4412 as "n4412.dat" in your current directory.

It is advisable for you to check the documentation for our Xfoil automation with:

```
from LovelacePM.documentation import *
help(xfoil_visc)
help(polar_correction)
```

Simpler instructions for its use are also present on [Tutorial 7](https://github.com/pedrosecchi67/LovelacePM/wiki/Tutorial-7---Viscous-corrections-with-Xfoil).

Using the documentation summoned above, you will be able to automatically generate stable viscous polars with Xfoil, save them and load them for further use.

For the automation to run, **you must have an Xfoil binary in your computer's PATH env. variable**. We have chosen not to equip this program with a built-in binary, as some previous automations have done, to allow for machine-specific compilation of Xfoil.

## Building a fuselage

After defining parameters with:

```
a=0.0
Uinf=15
rho=1.225
mu=1.72*10e-5
b=1.2
taper=0.5
croot=0.2
fuselage_aftlen=0.4
fuselage_rearlen=0.6
fuselage_width=0.1
```

You can create a tubular body with a circular section, an ellipsoidal nose and a cone-shaped tail with:

```
sld=Solid()

fuselage=standard_body(sld, defsect=circdefsect, body_width=fuselage_width, nose_loc=np.array([-fuselage_aftlen, 0.0, -0.01]))
```
Above, a function called ```circdefsect``` is used as an argument.
A defsect, in our lingo, is a function capable of returning an instance of class "body_section" based solely on its maximum dimension from its center (in this case, the section's radius), y and z axis scaling factors and a position, in 3D space, for the section's center.

Defsects ```circdefsect``` and ```squaredefsect``` are defined within module ```body```, automatically imported along with LovelacePM. To find information on how to define your own defsect function, you can use our documentation:

```
from LovelacePM.documentation import *
help(body)
help(body_section)
help(smooth_angle_defsect_function)
```

## Setting up wings

You can then create wings according to instructions in the last tutorial (my first wing).

```
sect1=wing_section(afl='n4412', CA_position=np.array([0.0, -b/2, 0.0]), c=croot*taper, xdisc=20, correction=n4412_polar, Re=Uinf*rho*croot*taper/mu, closed=True)
sect2=wing_section(afl='n4412', CA_position=np.array([0.0, -fuselage_width/2, 0.0]), c=croot, xdisc=20, correction=n4412_polar, Re=Uinf*rho*croot/mu)

wingquad_left=wing_quadrant(sld, sect1=sect1, sect2=sect2)

sect3=wing_section(afl='n4412', CA_position=np.array([0.0, fuselage_width/2, 0.0]), c=croot, xdisc=20, correction=n4412_polar, Re=Uinf*rho*croot/mu)
sect4=wing_section(afl='n4412', CA_position=np.array([0.0, b/2, 0.0]), c=croot*taper, xdisc=20, correction=n4412_polar, Re=Uinf*rho*croot*taper/mu, closed=True)

wingquad_right=wing_quadrant(sld, sect1=sect3, sect2=sect4)

wing_left=wing(sld, wingquads=[wingquad_left])
wing_right=wing(sld, wingquads=[wingquad_right])
```

Note that we have provided all sections with their respective viscous correction and a Reynolds number to be provided for it.

You can make sure that your wings are not penetrating your body with:

```
wing_right.trim_bybody(fuselage, sectside=1) #trims left side
wing_left.trim_bybody(fuselage, sectside=2) #trims right side
```

We can then assemble a horizontal tail with:

```
stabsect1=wing_section(CA_position=np.array([fuselage_rearlen, -0.3, 0.3]), inverse=True, c=0.05, incidence=0.0, xdisc=30, \
    correction=n4412_polar, Re=Uinf*rho*0.05/mu, closed=True)
stabsect2=wing_section(CA_position=np.array([fuselage_rearlen, 0.0, 0.3]), inverse=True, c=0.1, incidence=0.0, xdisc=30, \
    correction=n4412_polar, Re=Uinf*rho*0.1/mu, closed=True)
stabsect3=wing_section(CA_position=np.array([fuselage_rearlen, 0.3, 0.3]), inverse=True, c=0.05, incidence=0.0, xdisc=30, \
    correction=n4412_polar, Re=Uinf*rho*0.05/mu, closed=True)

horz_emp_left=wing_quadrant(sld, sect1=stabsect1, sect2=stabsect2)
horz_emp_right=wing_quadrant(sld, sect1=stabsect2, sect2=stabsect3)
horz_emp=wing(sld, wingquads=[horz_emp_left, horz_emp_right])
```

Note that argument ```inverse``` in our wing section constructors can apply an inverted airfoil to our horizontal tail. Argument ```incidence``` also provides control over incidence and twist.

## Vertical lifting surfaces

For this tutorial we will not use a vertical tail for simplicity. For information on how to create one, however, you can use the piece of code below.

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

In a vertical fin, gamma should be set to -90 degrees so as to give us a downward pointing surface, on z-axis. ```gamma=-90.0``` specifies that our airfoil should be projected into xy plane, and not into yz plane as it would be with default value ```gamma=0.0```

## Viscous corrections for non-lifting bodies

While our boundary layer solver ([check it out! =D]( https://github.com/pedrosecchi67/chochoBL)) is not yet ready, you can apply an approximate, flat-plate friction coefficient based parasite drag correction to your fuselage:

```
acft.bodies_eqflatplate_apply(rho=rho, mu=mu)
```

## What we have so far

You can assemble the aircraft with:

```
Sref=croot*(1+taper)*(b+fuselage_width)/2
acft=aircraft(sld, elems=[wing_left, wing_right, fuselage, horz_emp], Sref=Sref, bref=b)
```
To plot what you have so far and get the image that starts this section, you can use method ```plot_input```:

```
acft.plot_input()
```

## Running parameter definitions and simulation

We can discretize our aircraft with:

```
horz_emp.patchcompose(ydisc=24)
wing_right.patchcompose(ydisc=20)
wing_left.patchcompose(ydisc=20)

fuselage.patchcompose(leftqueue=[wing_left], rightqueue=[wing_right], xdisc=60, \
    thdisc_upleft=5, thdisc_downleft=5, thdisc_downright=5, thdisc_upright=5)
```

Providing argument in format ```ydisc=[20, 30, 20]``` can also allow you to discretize each wing quadrant individually in a multi-quadrant wing.

Note the arguments "leftqueue", "rightqueue", etc. in the "fuselage.patchcompose" method. They are lists identifying the lifting surfaces which are connected to the body a given side of it, ordered in x-axis's positive direction.

Arguments "thdisc_downleft", "thdisc_upright", etc. identify the angular discretization (in number of panels) specified for the body between queues "lowqueue" and "leftqueue", "upqueue" and "rightqueue", etc.

We can now define our final parameters with:

```
acft.edit_parameters({'a':a, 'Uinf':Uinf})
acft.addwake(offset=10.0, wakedisc=30, strategy=lambda x: x)
```

Notice that we have created a shorter wake, as it is proper for wake roll-up (see arg. ```offset```), discretized in 30 panels uniformly spaced from TE and on (```strategy``` is a lambda function defining equal spacing. default is exponential. Check ```help(aircraft.addwake)``` for more info).

A shorter wake is preferable to a longer one (```offset=1000.0``` is its default length) for wake roll-up because the wake's deformation may diverge in far x positions, which is undesirable.

To run the simulation we can use:

```
acft.eulersolve(wakeiter=1)
```

A command which runs our simulation with one wake roll-up iteration.

After it, we'll have our geometry:

```
acft.plotgeometry(velfield=False)
```

![WakeRollup](https://user-images.githubusercontent.com/45898359/78399675-babd4b00-75cb-11ea-9eb1-8be95c23d963.png)

## Gathering results

You can print results with:

```
acft.forces_report()
acft.stabreport()
acft.balance()
```

Method ```acft.balance()``` should balance your aircraft to a static margin of 10% (use argument ```SM``` to adjust it) and reruns result post-processing and reports.

You can also plot aerodynamic variables from across your wings and fuselage with:

```
plot_Cps(sld, elems=[wing_left, wing_right])
plot_Cls(sld, wings=[wing_left, wing_right])
plot_Cds(sld, wings=[wing_left, wing_right])
plot_Cms(sld, wings=[wing_left, wing_right])
plot_gammas(sld, wings=[wing_left, wing_right])
plot_Cps(sld, elems=[horz_emp])
plot_Cls(sld, wings=[horz_emp])
plot_Cds(sld, wings=[horz_emp])
plot_Cms(sld, wings=[horz_emp])
plot_gammas(sld, wings=[horz_emp])
```
