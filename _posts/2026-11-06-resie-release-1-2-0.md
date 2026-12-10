---
layout: entry
title: "Release of new ReSiE version 1.2.0"
date: 2026-12-10 10:00:00 +0100
categories: release
excerpt_separator: <!--more-->
---

We have released version 1.2.0 of our energy system simulation engine ReSiE.

This is a small release fixing several issues and changing internals of ReSiE. It also contains **an important change** for the parameters of economic and emissions calculation.

The latest release can be found [here](https://github.com/QuaSi-Software/resie/releases) and details are available in [the documentation of the QuaSi project](https://quasi-software.readthedocs.io).

<!--more-->

Listed below are the changes since the last release v1.1.0:

* Rename parameter `lifetime_years` of component-specific economic and emissions parameters to `economic_lifetime_years` and `emissions_lifetime_years` respectively
  * **Note: This is a breaking change.** If you have used these parameters in a previous project, please update the project file accordingly.
* Fix several issues with plots generated for GeothermalHeatCollector and SeasonalThermalStorage
* Switched axis title in geothermal heat collector to match axis values
* Using OteraEngine internally for specific html plot creation
* Fix wrong display name of parameters in component fixed supply