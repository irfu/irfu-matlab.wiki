The *irfu-matlab* package includes many [MATLAB](https://www.mathworks.com/products/matlab.html) routines to work with data from different space missions, particularly from Cluster mission. There is also some general code related to plasma physics.

*irfu-matlab* includes different parts:
* General plasma physics: estimates of different plasma parameters, plasma wave dispersion relations, plasma wave visualization
* General time series analysis routines: minimum variance, Hofmann-Teller, Walén analysis,...
* Multi-spacecraft analysis methods: gradient methods (e.g. curlometer), timing
* Data reading supports: Cluster Active Archive, OMNI, [cdf](https://cdf.gsfc.nasa.gov/)
* Plotting routines: time series, spectrograms, spacecraft location, (publishing quality figures!)


## Examples ##
Once you have obtained the code, add the *irfu-matlab* and its subdirectories to the matlab path. This can be done by running `irf;` in matlab from the root directory of *irfu-matlab*.

All examples can be reconstructed directly after installing *irfu-matlab* and running the corresponding routines. It is also possible to run through a quick demonstration of *irfu-matlab* by simply running `irf('demo')`. To see some of the most common routines execute in matlab `help irfu-matlab`.


### Plasma physics ###

#### Cold plasma dispersion relation ####
[irf_disp_surf](https://github.com/irfu/irfu-matlab/blob/master/irf/irf_disp_surf.m)
[[https://github.com/irfu/irfu-matlab.wiki/blob/master/img/disp_relation.png|alt=Dispersion relation plot|width=400px]]
Dispersion surfaces can be plotted for different plasma parameters and colored depending on polarization, E/B, ellipticity...

#### Plasma wave movies ####
[irf_plasma_wave_visualization](https://github.com/irfu/irfu-matlab/blob/master/irf/irf_plasma_wave_visualization.m)
[[https://github.com/irfu/irfu-matlab.wiki/blob/master/img/alfven_shear45.gif|alt=Alfven shear plot|width=400px]]
Example shows shear Alfvén wave propagating at 45 degree angle. 


### Cluster satellites ###

#### Cluster location ####
[c_pl_sc_conf_xyz](https://github.com/irfu/irfu-matlab/blob/master/mission/cluster/c_pl_sc_conf_xyz.m)
[[https://github.com/irfu/irfu-matlab.wiki/blob/master/img/cluster_position.png|alt=Cluster location plot|width=400px]]
Location can be shown in different formats - 2D, 3D, relative/absolute.

#### Cluster separation during mission ####
[Example_Cluster_separation](https://github.com/irfu/irfu-matlab/blob/master/plots/Example_Cluster_separation_during_mission.m)
[[https://github.com/irfu/irfu-matlab.wiki/blob/master/img/Cluster_separation.png|alt=Cluster separation plot|width=400px]]
Distance between two Cluster spacecraft is shown using the colors of both spacecraft

#### Cluster data example 1 ####
[Example_1](https://github.com/irfu/irfu-matlab/blob/master/plots/Example_1.m)
[[https://github.com/irfu/irfu-matlab.wiki/blob/master/img/Example_1.png|alt=Cluster data example 1 plot|width=400px]]

#### Cluster data example 2 ####
[Example_2](https://github.com/irfu/irfu-matlab/blob/master/plots/Example_2.m)
[[https://github.com/irfu/irfu-matlab.wiki/blob/master/img/Example_2.png|alt=Cluster data example 2 plot|width=400px]]

#### Cluster data example 3 ####
[Example_3](https://github.com/irfu/irfu-matlab/blob/master/plots/Example_3.m)
[[https://github.com/irfu/irfu-matlab.wiki/blob/master/img/Example_3.png|alt=Cluster data example 3 plot|width=400px]]


This page is also available, in part, at [https://sites.google.com/site/irfumatlab/](https://sites.google.com/site/irfumatlab/).
