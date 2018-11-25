# Workflows for Envimet models
The generation of enviment model is divided in two main stages:
1. geometry modeling; 
1. creating configuration file.
## Workflow 1 - Urban Modeling And Simulation File
[**SEE AN EXAMPLE FILE**](http://hydrashare.github.io/hydra/viewer?owner=AntonelloDN&fork=hydra&id=Urban_Modeling_And_Simulation_File_for_ENVI_MET&slide=0&scale=1&offset=0,0)
![Example of urban model](https://github.com/AntonelloDN/hydra/blob/master/Urban_Modeling_And_Simulation_File_for_ENVI_MET/FactoryExample.png)
This workflow let you create an urban model with <u>soils</u>, <u>buildings</u> and <u>2d trees</u>. <br>It is possible to create buildings using Rhino, Grasshopper or other plugin. 
Please, keep in mind that only closed and clean breps or meshes are allowed. Once your model is complete you can run the simulation easily, just running envimet4.exe and loading the config file created by Grasshopper.
