# Obtaining design parameter derivatives

![Rosenbrock](https://user-images.githubusercontent.com/45898359/78685529-3d921e80-78c8-11ea-9a2c-abd4f2578394.png)

To ease gradient based optimization methods, LovelacePM (version v0.1.6 and on) allows you to calculate derivatives of force coefficients in respect to wing section incidences.

You can do this with function:

```
acft.design_derivatives(wings=[wng])
```

For an ONERA M6 wing at AOA 5 degrees and at Mach 0.7, this should output to your console:

```
=============================================
Design derivatives for incidences in wing 1 [deg]
===========Section 1==========
     dCX      dCY      dCZ      dCD      dCL      dCl      dCm      dCn
-0.006420 -0.003197 0.101692 0.002468 0.101865 0.019979 -0.053700 0.001848
===========Section 2==========
     dCX      dCY      dCZ      dCD      dCL      dCl      dCm      dCn
-0.018657 0.000000 0.284957 0.006250 0.285498 0.000000 -0.112331 -0.000000
===========Section 3==========
     dCX      dCY      dCZ      dCD      dCL      dCl      dCm      dCn
-0.006420 0.003197 0.101690 0.002468 0.101863 -0.019979 -0.053698 -0.001848
=============================================
```

All derivatives above are in degrees.

You can also store results in a variable with code:

```
results=acft.design_derivatives(wings=[wng])
```

Which outputs:

```
=============================================
Design derivatives for incidences in wing 1 [deg]
===========Section 1==========
     dCX      dCY      dCZ      dCD      dCL      dCl      dCm      dCn
-0.006420 -0.003197 0.101692 0.002468 0.101865 0.019979 -0.053700 0.001848
===========Section 2==========
     dCX      dCY      dCZ      dCD      dCL      dCl      dCm      dCn
-0.018657 0.000000 0.284957 0.006250 0.285498 0.000000 -0.112331 -0.000000
===========Section 3==========
     dCX      dCY      dCZ      dCD      dCL      dCl      dCm      dCn
-0.006420 0.003197 0.101690 0.002468 0.101863 -0.019979 -0.053698 -0.001848
=============================================
[[{'dCX': -0.006419858189780963, 'dCY': -0.0031974306569192493, 
'dCZ': 0.10169240551252784, 'dCD': 0.002467648443079744, 'dCL': 0.10186496271664103, 
'dCl': 0.019979467104967726, 'dCm': -0.05369965702003061, 'dCn': 0.001847911544138803}, 
{'dCX': -0.018657054131337246, 'dCY': 1.2209454535507825e-07, 'dCZ': 0.2849566909193706, 
'dCD': 0.006249553640343741, 'dCL': 0.2854984140899452, 'dCl': 3.453352863747868e-07, 
'dCm': -0.1123312034161849, 'dCn': -2.8304748151491707e-08}, 
{'dCX': -0.0064197558939457985, 'dCY': 0.0031974628755415306, 'dCZ': 0.1016899488220829, 
'dCD': 0.0024675362349679437, 'dCL': 0.10186250645897543, 'dCl': -0.019978941941301905, 
'dCm': -0.05369755833365697, 'dCn': -0.0018478947961765575}]]
```

The result above is essentially a list of lists of dictionaries.

Each list groups results for one of the wings specified in kwarg list ```wings``` provided to method ```design_derivatives```. In each sub-list, you have ordered dictionaries, each containing derivatives for a wing section.