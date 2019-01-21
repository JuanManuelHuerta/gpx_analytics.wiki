Let's take a look at the instantaneous velocity points as calculated from a gpx file captured in the Strava app on an iPhone. The run was uploaded, and then the gpx file was downloaded from the Strava site. The instantaneous velocity is simply defined as the distance (Haversine) of adjacent lat-long pairs divided over the elapsed times between those measurements:

![](https://github.com/JuanManuelHuerta/gpx_analytics/blob/master/images/no_filter.png)

The plot above seems to show that there is a very strong noise component in the signal. For the same run, this is what Strava shows in their site:

![](https://github.com/JuanManuelHuerta/gpx_analytics/blob/master/images/StravaCurve.png)

Evidently, there's a difference between the measured instantaneous velocity and the strava curve. If the noise is independently distributed, additive and uncorrelated to the signal we might be able to reduce it with linear filtering. 

The curves below show the 



![](https://github.com/JuanManuelHuerta/gpx_analytics/blob/master/images/2c.png)


