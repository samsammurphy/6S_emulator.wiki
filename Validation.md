### Background

The LUT approach to atmospheric correction is to define a discrete parameter space and then interpolated that space to derive continuous results. This raises the question: 
  
### How do we know if the interpolation is reasonable?

To answer this question we have defined a set of parameter values that are as far away as possible (i.e. in the middle) of the increments used to create the  atmospheric correction LUTs. The idea is that these mid-points are the 'most difficult' points for the iLUT to estimate. See 'LUT_build.py' for details.

### Performance

To inspect the performance of the LUT approach we have used the VSWIR (visible to short-wave infrared) wavebands of Landsat 8.

We calculated the percentage difference between the true surface reflectance and that estimated by the iLUTs for a wide range of conditions. Here is an example for a continental aerosol model and surface reflectance of 0.1.

![percentage difference histograms example](http://i.imgur.com/DDhKkms.png)

This plot shows a set of 6 overlapping histograms which correspond to the performance of the blue, green, red, nir, swir1 and swir2 wavebands of Landsat 8's OLI sensor (histogram colors: blue, green, red, cyan, yellow and magenta, respectively). The parameter space that we used for our iLUTs performs quite well (i.e. typically with 1 or 2%, in this case). This result was produced using a range of values for: aerosol optical thickness, water vapour, ozone, solar zenith angles and target altitude.

**How does this look over a range of surface reflectances?**

![percentage difference intervals at 95% confidence](http://i.imgur.com/RHxCfbj.png)

![sr intervals at 95% confidence](http://i.imgur.com/fWKy2be.png)


### Future tests

We have tried to define an optimal parameter space so that 

1. LUTs are not *too* large
2. The results are as accurate and reliable and as possible

**NOTE** You might be able to define a different parameter with better performance! We would love it if you did!