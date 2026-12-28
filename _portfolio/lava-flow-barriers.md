---
title: "Lava Flow Modelling with Barriers"
excerpt: "Unimelb research internship: Adapting **HEC-RAS**, a GIS-based hydraulic simulation software, to model lava flow with barriers, automating the simulation workflow in Python with **rascommander** and extracting flow results along the barrier with **GeoPandas** and **xarray**."
collection: portfolio
date: 2025-10-30
---
- Adapted HEC-RAS from flood simulation to lava flow, representing lava barriers as SA/2D connections and generating barrier profiles raised by 1 to 7 metres to compare scenarios
- Automated the cloning and configuration of HEC-RAS plan and geometry files with rascommander, and ran 8 simulation plans in parallel (about 2 minutes in total on a 4-core machine)
- Sampled points along the barrier and matched them to their nearest mesh cells and faces with GeoPandas, extracting time series of lava surface elevation, depth and flow velocity
- Documented the workflow in 2 tutorial notebooks, including troubleshooting notes and suggested improvements for future interns

- [**Code**](https://github.com/ple30/rascommander-lava-barrier.git)
