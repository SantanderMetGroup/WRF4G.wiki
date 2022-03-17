# Introduction

WRF4G is a framework for executing and monitoring weather and climate experiments with the WRF Modeling System (see this [presentation][presentation]) for an introduction to WRF). It provides a flexible and easy way of designing complex experiments involving many simulations (multiple start/end dates, multi-ensemble simulations, long climate runs and so on). The monitor allows a precise control of the experiment's state, where broken simulations are automatically detected and relaunched at the next submission.

Given a list of computing resources that the user can access, WRF4G submits the experiment to them according to the experiment needs. Users can configure different (Distributed Computing Infrastructures (DCIs) such as HPC, Grid and Cloud resources. The output files are going to be stored depending on the resources used to run the simulations.

<img src="resources/images/wrf4g_workflow_ani.gif " width="480">

## Installation
The current version of WRF4G (3.0.2) can be installed in any Linux machine using the [wrf4g pip package][wrf4g_pip]. If you want to try new features, you can download the source code from the [WRF4G github site][wrf4g_github]. More information about the installation process can be found in [Installation Instructions](Installation)

If you are still using WRF4G 2.0, we encourage to upgrade to version 3.0. Documentation of WRF4G 2.0 can be accessed from the [old WRF4G site][wrf4g_2].

## WRF4G Documentation

Configuration files and command line interface:

 * [First steps with WRF4G](demo_experiment)
 * [Experiment Configuration](Experiment)
 * [Resources Configuration](Resources)
 * [wrf4g: Command Line Interface](Command-line-interface)

 How to create different kind of experiments with WRF4G:

 * Create a [reforecast experiment](Reforecast_Tutorial)
 * Create an [ensemble experiment](EnsembleExperiment)

 Advanced documentation:

 * How to customize your experiment with [Preprocessors](Preprocessor), [Postprocessors](Postprocessor) and [WRF4G_files](WRF4G_files).
 * Publishing a new [WRF4G release](Publishing-a-release) 


## Citation

If you are writing a research paper please cite:

```bibtex
@article{fernandez-quiruelas_large-scale_2015,
        series = {Special {Section}: {A} {Note} on {New} {Trends} in {Data}-{Aware} {Scheduling} and {Resource} {Provisioning} in {Modern} {HPC} {Systems}},
        title = {Large-scale climate simulations harnessing clusters, grid and cloud infrastructures},
        volume = {51},
        issn = {0167-739X},
        doi = {10.1016/j.future.2015.04.009},
        journal = {Future Generation Computer Systems},
        author = {Fernández-Quiruelas, V. and Blanco, C. and Cofiño, A. S. and Fernández, J.},
        year = {2015},
        keywords = {Cloud, Grid, HPC, Hybrid DCIs, Regional climate model, WRF},
        pages = {36--44},
}
```

[presentation]: resources/docs/2012_Garcia-Diez_VALUE_WRF.pdf
[wrf4g_2]: https://meteo.unican.es/trac/wiki/WRF4G2.0
[wrf4g_github]: https://github.com/SantanderMetGroup/WRF4G
[wrf4g_pip]: https://pypi.org/project/wrf4g/
