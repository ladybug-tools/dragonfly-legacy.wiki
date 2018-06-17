Urban Heat Island is the condition where the air temperature in an urban area is a few degrees warmer than the surrounding rural area.  It is a common phenomena that nearly all cities experience on a daily basis.  It happens predominantly because the heat that accumulates in urban areas during the day (from both absorbed solar and, to a lesser extent, anthropogenic sources like automobiles) takes longer to leave the urban canyons of a city than it does in rural areas.

On average, the urban heat island effect is typically very small (on the order of < 1C).  However, it becomes particularly pronounced after sunset, when it can reach anywhere from 1-8 C depending on the urban properties and the meteorological conditions at the time.

Difference between Rural and Urban air temperature over the course of the average day:
![](https://github.com/chriswmackey/hydra_2/raw/master/Urban_Weather_From_Parameters/Urban_Weather_From_Parameters_Rhino.png)

Rural and urban dry bulb temperatures over an entire month of July in Miami:
![](https://github.com/chriswmackey/hydra_2/raw/master/Urban_Weather_Generator_Workflow/UrbanRuralComaprison.png)


Dragonfly and its underlying engine, the [Urban Weather Generator](https://github.com/ladybug-tools/urbanWeatherGen), help model this phenomena by warping rural EPW weather files to reflect urban conditions, given inputs of urban properties.