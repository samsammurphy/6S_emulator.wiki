The Earth’s orbit around the Sun is elliptical. Solar irradiance onto the Earth therefore varies throughout the year (i.e. proportional to the squared inverse of the Earth-Sun distance). 

This *could* be addressed in the same way as for other LUT input variables (i.e. define a parameter set and include them in the permutations used to create a LUT). We have adopted a different approach (described below). It significantly reduces the overall size of each LUT.

Earth-Sun distance is a well-defined function of day-of-year [Chander et al. 2009](http://www.sciencedirect.com/science/article/pii/S0034425709000169). Three of the 6S outputs used to for atmospheric correction (link) depend on this distance, i.e.
* direct solar irradiance (E<sub>dir</sub>)
* diffuse solar irradiance (E<sub>dif</sub>)
* path radiance (L<sub>p</sub>). 

If we create time series by holding all input variables as constant except for day of year, we observe that a single 6S run at perihelion can be used to reliably model the three Earth-Sun distance dependent outputs for all other days of the year using a simple harmonic function.

y=a.cos(doy.b)+c

where y is normalized E<sub>dir</sub>, E<sub>dif</sub> or L<sub>p</sub> for that day of year (doy), and a, b and c are constants. These outputs are normalized by dividing the time series by their maximum value (i.e. the value at perihelion). 

This normalized value is important because it *is* the correction coefficient required to convert E<sub>dir</sub>, E<sub>dif</sub> and L<sub>p</sub> at perihelion to their actual value at any other day of year. 

The figure below displays basic statistics for all the normalized values in one graph, namely: mean (green dots), max (red lines), min (blue lines). A harmonic function (grey line) is fit to the mean values with the following parameter values: a = 0.03275, b = 18.992, c = 0.968047. 

!['harmonic_function.png'](http://i.imgur.com/ctfMHMI.png)

### How this graph was made

We ran 6S for all permutations of the input variables in the table below (i.e. just over 100,000 runs in total). These inputs encompass the expected parameter space.

!['table_elliptical_correction.png'](http://i.imgur.com/4w2rnk9.png)

### Summary
We use this harmonic to correct for the elliptical orbit of the Earth around the Sun, and the subsequent effect this has on E<sub>dir</sub>, E<sub>dif</sub> and L<sub>p</sub>.
