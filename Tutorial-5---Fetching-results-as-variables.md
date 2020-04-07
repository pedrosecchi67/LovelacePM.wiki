# Gathering results as variables

![VariableFetching](https://user-images.githubusercontent.com/45898359/78683760-133f6180-78c6-11ea-8d6c-2b04e1f8d1fe.png)

## Getting coefficients

As in previous tutorials, forces can be computed with:

```
acft.eulersolve()
acft.calcforces()
```

You can fetch calculated coefficients with:

```
CL=acft.CL; CD=acft.CD; Cm=acft.Cm #and so on
```

To include a coefficient's variation with a viscous correction application, use:

```
CL_visc=acft.CL+acft.dCL
#and the same for other coefficients
```

## Stability derivatives

To compute stability derivatives, you can use:

```
acft.calcstab()
```

You can use dictionary ```aircraft.stabderivative_dict``` to store stability derivatives, as in:

```
#specify as keys, respectively, the parameter by which to derivate
#and the coefficient you want
CLa=acft.stabderivative_dict['a']['dCL']
#yes, this is a dictionary of dictionaries
```

## Sectional data

In previous tutorials, we have used aerodynamic plotting functions to obtain sectional forces results:

```
plot_Cls(sld, wings=[wng])
plot_Cms(sld, wings=[wng])
plot_gammas(sld, wings=[wng])
```

You can access these variables directly with:

```
y_positions=wng.ys
chord_dimensions=wng.cs
Cls=wng.Cls
Cls_viscous=wng.Cls_corrected
gammas=wng.gammas
#and so on
```