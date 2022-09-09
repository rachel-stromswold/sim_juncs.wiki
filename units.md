Meep uses ![\epsilon_0=\mu_0=1\implies c=1)](https://latex.codecogs.com/svg.image?\epsilon_0=\mu_0=1\implies{c=1}) units. Thus, Maxwell's equations become
* ![\nabla\cdot\bf{E}=\rho](https://latex.codecogs.com/svg.image?\nabla\cdot\bf{E}=\rho)
* ![\nabla\cdot\bf{B}=0](https://latex.codecogs.com/svg.image?\nabla\cdot\bf{B}=0)
* ![\nabla\times\bf{E}=-\frac{\partial\bf{B}}{\partial{t}}](https://latex.codecogs.com/svg.image?\nabla\times\bf{E}=-\frac{\partial\bf{B}}{\partial{t}})
* ![\nabla\times\bf{B}=\frac{\partial\bf{B}}{\partial{t}}+\bf{J}](https://latex.codecogs.com/svg.image?\nabla\times\bf{B}=\frac{\partial\bf{B}}{\partial{t}}+\bf{J})

# Conversions
Since Maxwell's equations are scale-free, we can fix one unit length in meep to represent any physical length we wish. Let ![a(\mu{m})=1(l)](https://latex.codecogs.com/svg.image?a(\mu\text{m})=1(l)) be the conversion factor between micrometers and meep unit length. Since ![c=1](https://latex.codecogs.com/svg.image?c=1) in meep units, we may express meep time units t in terms of femtoseconds by the following,

![c=1(l\cdot{t}^{-1})=0.3(\mu;m\cdot\text{fs}^{-1})\implies\frac{a}{0.3}fs=1t](https://latex.codecogs.com/svg.image?c=1(l\cdot{t}^{-1})=0.3(\mu\text{m}\cdot\text{fs}^{-1})\implies\frac{a}{0.3}fs=1t)

Now that we have units of time we can consider frequencies. Say we have a monochromatic source in vacuum with wavelength ![\lambda;\mu\text{m}](https://latex.codecogs.com/svg.image?\lambda;(\mu{m})). The optical period of this source is thus,

![\frac{\lambda}{c};\text{fs}=\frac{\lambda}{c}\frac{c}{a};t=\frac{\lambda}{a};t](https://latex.codecogs.com/svg.image?\frac{\lambda}{c}\text{fs}=\frac{\lambda}{c}\frac{c}{a}t=\frac{\lambda}{a}t)

Hence we may convert from wavelengths of the form ![\lambda\mu\text{m}](https://latex.codecogs.com/svg.image?(\mu{m})) to frequencies in meep units by the expression ![f=a/\lambda](https://latex.codecogs.com/svg.image?f=a/\lambda)

## energy
We can further impose ![hc=1](https://latex.codecogs.com/svg.image?hc=1) since we have not yet imposed any constraints on mass units. Note that, ![hc=1.2(\text{eV}\cdot\mu\text{m})](https://latex.codecogs.com/svg.image?hc=1.2(\text{eV}\cdot\mu\text{m})). Thus, ![1\text{eV}=(1/1.2)(\mu\text{m}^{-1})(a\mu\text{m}/l)=(a/1.2)l^{-1}](https://latex.codecogs.com/svg.image?1\text{eV}=(1/1.2)(\mu\text{m}^{-1})(a\mu\text{m}/l)=(a/1.2)l^{-1}) is the conversion between electron-volts and meep energy units.

## charge
Consider the binding energy for two electrons separated by one micrometer. Since ![\epsilon_0=5.5\times{10}^{-16}(e^2\cdot{eV}^{-1}\cdot\mu{m}^{-1})](https://latex.codecogs.com/svg.image?\epsilon_0=5.5\times{10}^{-16}(e^2\cdot{eV}^{-1}\cdot\mu{m}^{-1})), we have

![\frac{e^2}{5.5\times&space;10^{-16}}\text{eV}\left(\frac{a}{1.2}l^{-1}\cdot{eV}^{-1}\right)=\frac{ae_{meep}^2}{1.2}l^{-1}](https://latex.codecogs.com/svg.image?\frac{e^2}{5.5\times&space;10^{-16}}\text{eV}\left(\frac{a}{1.2}l^{-1}\cdot{eV}^{-1}\right)=\frac{e_{meep}^2}{1/a}l^{-1})
![\implies&space;e_{meep}=\sqrt{1.2/5.5}\times&space;10^8&space;e=3.8\times&space;10^7&space;e](https://latex.codecogs.com/svg.image?\implies&space;e_{meep}=(1.2\cdot{5.5})^{-1/2}\times&space;10^8&space;e=3.8\times&space;10^7&space;e)

gives the conversion between meep charge units and electron charge. Note that charge in meep is unitless in meep, so the absence of the scale factor a is not surprising.