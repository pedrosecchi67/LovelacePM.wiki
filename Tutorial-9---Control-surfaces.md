# Creating control surfaces

![control](https://user-images.githubusercontent.com/45898359/79690653-da8e7900-8231-11ea-9ff6-ca5b822cf243.png)

You can add a flap to a wing quadrant with commands such as:

```
sect1=wing_section(afl='n4412', c=c, CA_position=np.array([0.0, -b/2, 0.0]), xdisc=30)
sect2=wing_section(afl='n4412', c=c, CA_position=np.array([0.0, 0.0, 0.0]), xdisc=30)
sect3=wing_section(afl='n4412', c=c, CA_position=np.array([0.0, b/2, 0.0]), xdisc=30)
wngqd1=wing_quadrant(sld, sect1=sect1, sect2=sect2)
wngqd2=wing_quadrant(sld, sect1=sect2, sect2=sect3, control_names=['aileron'], \
control_axpercs_x=[[0.75, 0.75]], control_axpercs_thickness=[[0.5, 0.5]])
```
This produces the geometry presented in the image above.

The argument structure used above is:

* ```control_names```: a list with names for each control surface implementation;
* ```control_axpercs_x```: a list of lists with percentages-of-chord positions for the control axis. ```control_names=['aileron', 'tab'], control_axpercs_x=[[0.5, 0.7], [0.9, 0.95]]```, for example, defines a control axis for ```aileron``` control surface at 50% of chord in section ```sect1``` and 70% of chord in section ```sect2```. The same goes for control ```tab```;
* ```control_axpercs_thickness```: with the same structure as ```control_axpercs_x```, to define z-axis position of the control surface's axis based on airfoil thickness percentages;
* ```control_multipliers```: a list with multipliers to be applied to each control surface, in the specific realm of a single wing quadrant. Default is 1.0. Can be set to negative and positive values on different quadrants to produce antissimetric deflection for ailerons.

You can control your surfaces from ```aircraft``` class using method ```aircraft.edit_parameters()```:

```
acft.edit_parameters({'Uinf':10.0, 'aileron':20.0, 'tab':-5.0})
```

They should be displayed with ```acft.parameter_report()``` along with freestream parameters.

Lift distribution for the example above (50% span aileron on NACA-4412 wing):

![control_Cls](https://user-images.githubusercontent.com/45898359/79691070-d2373d80-8233-11ea-8b6d-2c2baf4618ff.png)

## On issues

Control surface modelling is still a beta feature. Please notify our community if errors arise during its usage.