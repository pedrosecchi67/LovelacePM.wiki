# Applying viscous corrections with Xfoil

![viscous](https://user-images.githubusercontent.com/45898359/79688732-99449c00-8226-11ea-8ddd-6730d54bd06d.jpeg)

LovelacePM gives you the option of creating, saving and loading viscous polars from Xfoil to be applied to your aircraft using strip theory assumptions. This significantly increases the precision level of profile drag prediction.

## Creating a viscous polar with Xfoil

On python, you can use LovelacePM's built-in Xfoil automation to produce viscous polars.

For the automation to run, **you must have an Xfoil binary in your computer's PATH env. variable**. We have chosen not to equip this program with a built-in binary, as some previous automations have done, to allow for machine-specific compilation of Xfoil.

With airfoil file "n0012.dat" on your "/home/users/johndoe/LLPM" folder, you can use:

```
n0012_visc=polar_correction('n0012', afldir='/home/users/johndoe/LLPM', aseq=[-5.0, 5.0, 0.5])
```

To produce a ```polar_correction``` class instance. 

For this specific example, argument ```aseq``` determines your viscous polar will be splined with coefficients obtained between AOAs of -5 to 5 degrees, with a 0.5 degree step (default value for ```aseq``` is ```aseq=[-5.0, 20.0, 2.0]```).

You can provide it to a wing's section definitions with:

```
Re=Uinf*rho*c/mu

sl=wing_section(afl='n0012', c=c, CA_position=np.array([0.0, -b/2, 0.0]), xdisc=30, closed=True, \
correction=n0012_visc, Re=Re)
sr=wing_section(afl='n0012', c=c, CA_position=np.array([0.0, b/2, 0.0]), xdisc=30, closed=True, \
correction=n0012_visc, Re=Re)
```

You can also save the polar to a file:

```
n0012_visc.dump(polname='n0012', poldir='/home/users/johndoe/LLPM', ext_append=False)
#ext_append flag would add ".plr" to your polar file as an extension
```

It can later be loaded in another script with:

```
n0012_visc=read_polar(polname='n0012', poldir='/home/users/johndoe/LLPM', ext_append=False)
#you can also suppress console output from this function using echo=False in kwargs
```

The polars can also have a desired Reynolds number range set with:

```
n0012_visc=polar_correction('n0012', Re_high=4e5, Re_low=2e5, aseq=[-5.0, 5.0, 0.5])
```

Meaning that coefficients provided for wing sectional corrections will be linearly interpolated between polars for Reynolds numbers of 200,000 and 400,000.

## On good and bad polars

LovelacePM uses a cubic spline to fit dimensionless coefficients obtained with Xfoil. This implies That the value of ```aseq``` argument has significant impact over the quality of your fit.

You should select ```aseq``` to provide your polar with values from within your desired AOA range: otherwise the spline used as an interpolation may reduce overall precision of viscous corrections.

Setting a smaller step for angles of attack considered (say, ```aseq=[0.0, 10.0, 0.2]```) will also improve not just the quality of your fit, but also the probability that Xfoil will converge while providing solutions for the airfoil's viscous-inviscid coupling problem for all requested angles of attack.

Note that providing viscous corrections for inverted airfoils on horizontal tails (check keyword argument ```inverse=True``` on reference for ```wing_section``` constructor) should also have a wider range of negative AOAs considered.

```Re_low``` and ```Re_high``` kwargs should also be set to include your design Reynolds number within the interpolation range.