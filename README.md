# Scalable-lidar-processing-for-forest-monitoring-with-Python-and-Dask
Airborne laser scanning (ALS) gives 3D point clouds of whole forest landscapes. Using it for monitoring needs processing that is correct at the level of single points and also scales to state-wide data.


Research questions
1.  Can the full point-cloud workflow (inspection, noise, downsampling, registration, ground, objects, trees, biomass) run as one automated Python pipeline?
2.  Which noise filter and which downsampling method keep forest structure intact?
3.  Are the overlapping flight strips of the test data registered well enough for height metrics?
4.  How well does mean canopy height predict biomass, and how does run time scale with parallel workers?
