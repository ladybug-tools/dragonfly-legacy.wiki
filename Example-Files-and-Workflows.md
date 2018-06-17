# Workflows for Urban Weather Generator Input
There are 3 ways of inputting the properties of an urban area that are needed for simulation of urban heat island with the Urban Weather Generator (UWG).

## Workflow 1 - Building Solids
[**SEE AN EXAMPLE FILE**
![](https://github.com/chriswmackey/hydra_2/raw/master/Urban_Weather_Generator_Workflow/Urban_Weather_Generator_Workflow_Rhino.png)](http://hydrashare.github.io/hydra/viewer?owner=chriswmackey&fork=hydra_2&id=Urban_Weather_Generator_Workflow)
This workflow takes fully-detailed urban geometry in the form of closed building solids.  It can also take detailed tree and grass surfaces.
This type of workflow is recommended in the following cases:
* Urban areas where clean 3-D geometry is available (or there is a smaller number of large, tall buildings that can be cleaned easily).
* Urban areas where building geometry differs significantly from simple extrusions.
* Situations where the highest level of control over input to the UWG is required (such as validation studies).


## Workflow 2 - Building Footprints
[**SEE AN EXAMPLE FILE**
![](https://github.com/chriswmackey/hydra_2/raw/master/Urban_Weather_From_Buildibg_Footprints/Urban_Weather_From_Buildibg_Footprints_Rhino.png)](http://hydrashare.github.io/hydra/viewer?owner=chriswmackey&fork=hydra_2&id=Urban_Weather_From_Buildibg_Footprints)
This workflow takes building footprints as Rhino surface.  It also requires an average number of stories for the buildings in order to derive all of the properties needed to model urban heat island.
This type of workflow is recommended in the following cases:
* Urban areas with a large number of smaller buildings.
* Urban areas where building geometry can be well-approximated with extrusions.
* Situations where available urban building data is only 2-D.


## Workflow 3 - Parameters
[**SEE AN EXAMPLE FILE**
![](https://github.com/chriswmackey/hydra_2/raw/master/Urban_Weather_From_Parameters/Urban_Weather_From_Parameters_Closeup.png)](http://hydrashare.github.io/hydra/viewer?owner=chriswmackey&fork=hydra_2&id=Urban_Weather_From_Parameters)
This workflow takes no geometry but requires several numerical parameters to define the city in enough detail for the urban weather generator.
This type of workflow is recommended in the following cases:
* Cases where little-to-no geometry data exists (such as very early stages of design before massing).
* Sensitivity studies where one is trying to understand the relative importance of different urban properties by running many combinations of parameters.