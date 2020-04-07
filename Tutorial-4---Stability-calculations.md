![ShortPeriod](https://user-images.githubusercontent.com/45898359/78676947-7f699780-78bd-11ea-9131-717d39fd05d8.png)

# Calculating stability derivatives

In Tutorial 3, we have created a script to analyze the aerodynamic coefficients of a generic monoplane with a customized fuselage geometry.

We can re-run its aircraft class instance definition as:

```
acft=aircraft(sld, elems=[fuselage, wing1, wing2, horzemp1, horzemp2, vertemp], cref=mac, \
Sref=2*S, bref=b, CG=np.array([0.0, 0.0, fuselage_height/2]))
```

Above, keyword argument ```CG``` defines a position for the aircraft's center of gravity in respect to origin. All momentum calculations will be executed around the point specified by this keyword argument.

You can then proceed to calculating the aircraft's stability derivatives with:

```
acft.addwake()
acft.eulersolve()
acft.forces_report()
acft.stabreport() #or aircraft.calcstab()
```

Stability derivatives should be output to console. You can also access them through dictionary ```aircraft.stabderivative_dict```, as in:

```
#specify as keys, respectively, the parameter by which to derivate
#and the coefficient you want
CLa=acft.stabderivative_dict['a']['dCL']
#yes, this is a dictionary of dictionaries
```

## Balancing

You can automatically balance your aircraft to a given static margin with:

```
acft.balance(SM=0.1)
```

Method ```balance``` computes the aircraft's original static margin based on the ratio between lift coefficient and moment coefficient derivatives in respect to angle of attack. It then changes your aircraft's ```acft.CG``` variable's x component to the needed x position for its balancing, and recalculates all moment coefficients around it.

Note that only changes on x-axis position of the aircraft's CG is computed, and to set a z-axis position for it you must initially specify it with ```CG``` kwarg in "aircraft" class's constructor.

## Dynamic simulations

LovelacePM has a built-in dynamic simulation module which allows you to simulate your aircraft's dynamic response to freestream perturbations in varied flight conditions. As an example, after an Euler solution is computed for the monoplane of Tutorial 3, you can run:

```
acft.addmass(m=m, Ixx=Ixx, Iyy=Iyy, Izz=Izz)
external_history, alpha_history, beta_history, euler_history, time_history=acft.dynamic_simulation(nstep=2.5e3, dt=1e-4, perturbations={'w':10.0})
plt.plot(time_history, alpha_history)
plt.xlabel('t [s]')
plt.ylabel('Var. in angle of attack [rad]')
plt.show()
```

This should plot the graph on this tutorial's front page, which corresponds to the aircraft's short period oscillation pattern when subject to a 10 m/s upward gust wind.

In method ```addmass```, we have added mass and inertia data to it. Kwargs specifying non-principal axis moments of inertia can also be added with ```Ixy=1.0, Ixz=1.0, Iyz=1.0```.

The solution is performed using a finite-difference solution of the aircraft's equations of motion, using ```nstep``` time steps of duration ```dt```.

Variable ```external_history``` is a shape ```(nstep, 3)``` array storing your aircraft's cartesian axis position over time, in an external frame of reference. ```alpha``` and ```beta_history``` store the aircraft's angle of attack and sideslip over time.

Variable ```euler_history``` stores the evolution of the aircraft's Euler angles over time (an array of shape ```(nstep, 3)``` storing in columns, respectively, angles phi, theta and psi).

Perturbation dictionary accepts perturbation parameters:

* 'u', 'v', 'w', for velocities in the aircraft's frame of reference (e. g. 'v' set to ```10.0``` sets the simulation for a 10 m/s lateral gust);
* 'phi', 'theta', 'psi', for Euler angles to specify different flight conditions (e. g. an angle of climb);
* 'p', 'q', 'r', for angular velocities in radians (normalized). Can be used, for example, to simulate pilot induced oscillations.

**All angles are stored and recieved in radians!**
**All properties follow the aircraft's stability coordinate system (inverted z and x axis)!**

For more information on how to use this feature, use:

```
from LovelacePM import *; from LovelacePM.documentation import *
help(aircraft.dynamic_simulation)
```