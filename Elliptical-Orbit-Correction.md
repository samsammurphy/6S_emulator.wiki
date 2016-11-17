The Earth’s orbit around the Sun is elliptical. Solar irradiance onto the Earth therefore varies throughout the year (i.e. proportional to the squared inverse of the Earth-Sun distance). Although this could be addressed in the same way as for other LUT input variables (i.e. define a parameter set and include them in the permutations used to create a LUT) we have adopted a different approach which significantly reduces overall LUT size.

Earth-Sun distance is a well-defined function of day-of-year (Chander et al. 2009). Three of the 6S outputs used to for atmospheric correction (link) depend on this distance, i.e. i) direct solar irradiance (Edir), ii) diffuse solar irradiance (Edif), iii) path radiance (Lp). If we hold all input variables constant except for day of year (i.e. creating a time series), we observe that a single 6S run at perihelion can be used to reliably model the three Earth-Sun distance dependent outputs for all other days of the year using a simple harmonic function.


y=a.cos(x.b)+c

where y is normalized Edir, Edif or Lp for that day of year (i.e. x), and a, b and c are constants. These outputs are normalized by dividing the time series by their maximum value (i.e. the value at perihelion). This normalized value is important because it *is* the correction coefficient required to convert Edir, Edif and Lp at perihelion to their actual value at any other day of year. 

The values of a, b and c are essentially constant regardless of input values. To demonstrate , we ran 6S for all permutations of the input variables in Table 2 (i.e. just over 100,000 runs in total). These inputs encompass the expected parameter space.

[Table 2]

The figure below is a plot of some basic statistics of these normalized values, i.e. mean (green dots), max (red lines), min (blue lines). A harmonic function (grey line) is git to the mean values with the following parameter values: a = 0.03275, b = 18.992, c = 0.968047. 

[Figure 1]

We use this harmonic to correct for the elliptical orbit of the Earth around the Sun, and the subsequent effect his has on Edir, Edif and Lp.
