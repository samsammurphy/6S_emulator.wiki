### Background

The LUT approach to atmospheric correction defines a discrete parameter space and then interpolates that space. This raises the question: 
  
### How do we know if the interpolation is reasonable?

To answer this question we have defined a set of parameter values that are as far away as possible (i.e. in the middle) of the increments used to create the  atmospheric correction LUTs. The idea is that these mid-points are the 'most difficult' points for the interpolated LUT to estimate.

### Performance

To inspect the performance of the LUT approach we have used the VSWIR (visible to short-wave infrared) wavebands of Landsat 8.

We calculated the percentage difference between the true surface reflectance and the LUT estimate for a [wide range of conditions](https://github.com/samsammurphy/6S_LUT/wiki/Validation-Conditions). Here is an example histogram plot.

![percentage difference histograms example](http://i.imgur.com/DDhKkms.png)

This plot shows a set of 6 overlapping histograms that correspond to the performance of the blue, green, red, nir, swir1 and swir2 wavebands of Landsat 8's OLI sensor (colors: blue, green, red, cyan, yellow and magenta, respectively). The LUT performs quite well (i.e. typically with 1 or 2%), for this case, which uses continental aerosol model and a surface reflectance of 0.1.

**How does this look over a range of surface reflectances?**

The percentage difference between the true surface reflectance (ρ<sub>true</sub>) and the model surface reflectance (ρ<sub>model</sub>) will depend on the magnitude of ρ<sub>true</sub>. To visualize performance over various ρ<sub>true</sub> values we have used a 95 % confidence limit. We define this limit as the reflectance interval which encloses 95 % of the deviation between the ρ<sub>true</sub> and ρ<sub>model</sub>. For example, a reflectance interval of 0.01 signifies that ρ<sub>model</sub> is within 0.01 of ρ<sub>true</sub> 95 % of the time.

![sr intervals at 95% confidence](http://i.imgur.com/fWKy2be.png)

We see that performance depends on waveband (same colors as before). The blue band is the most difficult to model (i.e. because it is the least linear). The shortwave infrared bands (yellow and magenta) have larger reflectance intervals for higher surface reflectance, which is counter-intuitive. Perhaps their non-linearity is subdued at lower surface reflectances.

### Final comments

For many applications (e.g. NDVI) this level of accuracy is sufficient. In which case, using the LUT *as is* would be a great way to correct for atmospheric effects. However, you could easily design a new parameter space (i.e. see LUT_build.py) and this could improve performance for your specific goals (if required). We would love it if you played/hacked with it.