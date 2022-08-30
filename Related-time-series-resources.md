A collection of good resources for time-series analysis (including in other programming languages like python and R) are listed here.
See also larger collections of time-series resources, by [Lukasz Mentel](https://github.com/lmmentel/awesome-time-series) and, focused on python: [Max Christ](https://github.com/MaxBenChrist/awesome_time_series_in_python).

## Time-series data

### _CompEngine_ :collision:

[_CompEngine_](http://www.comp-engine.org) is an accompanying web resource that provides a self-organizing database of time-series data.
It allows users to upload, explore, and compare thousands of different types of time-series data.
This vast and growing collection of time-series data can also be downloaded.
Go have a play, read more about it in our [&#x1F4D9; paper](https://doi.org/10.1038/s41597-020-0553-0), or watch a talk about it on [YouTube](https://youtu.be/689Nw3RS690).

## Feature sets derived from _hctsa_

### [`catch22`](https://github.com/DynamicsAndNeuralSystems/catch22)

Is over 7000 just a few too many features for your application?
Do you not have access to a Matlab license?
_catch22_ has all of your faux-rhetorical questions covered.
This reduced set of 22 features, determined through a combination of classification performance (across 93 problems) and mutual redundancy (as explained in [this &#x1F4D7; paper](https://doi.org/10.1007/s10618-019-00647-x)), is available [here](https://github.com/DynamicsAndNeuralSystems/catch22) as an efficiently coded C implementation including dedicated packages to access the features from R, [Rcatch22](https://github.com/hendersontrent/Rcatch22), python, [pycatch22](https://github.com/DynamicsAndNeuralSystems/pycatch22), and Julia, [Catch22.jl](https://github.com/brendanjohnharris/Catch22.jl).

### [`catchamouse16`](https://github.com/NeuralSystemsAndSignals/catchaMouse16)

A reduced set of 16 features (trained on mouse fMRI data), coded in C with wrappers for use in python, R, etc.

## _hctsa_

Packages and resources related to _hctsa_.

### Cluster computing :computer:

- [`distributedhctsa`](https://github.com/benfulcher/distributed_hctsa) provides Matlab code for distributing _hctsa_ calculations across nodes of a computing cluster (using pbs or slurm schedulers).
- [`Autohctsa`](https://github.com/brendanjohnharris/Autohctsa) provides code for setting an _hctsa_ feature-extraction job running on a computing cluster without leaving your local machine (with associated Julia helper code).

### [Candidate Feature Lab](https://github.com/benfulcher/CandidateFeatureLab)

A repository for testing new time-series analysis algorithms for redundancy (and assessing whether to include into _hctsa_).

### [`hctsa-py`](https://github.com/fairscape/hctsa-py)

An work in progress to recode many _hctsa_ time-series analysis features into native python code.

### [`pyopy`](https://github.com/strawlab/pyopy)

This excellent repository allows users to run *hctsa* software from within python.

### [`hctsaAnalysisPython`](https://github.com/benfulcher/hctsaAnalysisPython)

Some preliminary python code for analyzing the results of _hctsa_ calculations.

## Feature-based time-series packages developed by others

There is a list of python-based packages for time-series analysis [here](https://github.com/MaxBenChrist/awesome_time_series_in_python) that is worth taking a look at, in addition to those packages highlighted below.

### [`tsfresh`](https://github.com/blue-yonder/tsfresh) (Python)

Native python time-series code to extract hundreds of time-series features, with in-built feature filtering.
See the [paper](https://www.sciencedirect.com/science/article/pii/S0925231218304843).

### [Kats](https://github.com/facebookresearch/kats) (Python)

Kats is a toolkit for analyzing time-series data in python, and includes basic feature extraction functionality.

### [`theft`](https://github.com/hendersontrent/theft) (R)

[`theft`](https://github.com/hendersontrent/theft) (Tools for Handling Extraction of Features from Time series) allows users to computate various open time-series features sets and contains associated tools for visualizing and analyzing the results.

### [`tscompdata`](https://github.com/robjhyndman/tscompdata), [`tsfeatures`](https://github.com/robjhyndman/tsfeatures), and [`feasts`](https://feasts.tidyverts.org/) (R)

These are R packages for feature-based time-series analysis developed by [Rob Hyndman](https://twitter.com/robjhyndman).

- [`tscompdata`](https://github.com/robjhyndman/tscompdata), makes available existing collections of time-series data for analysis.
- [`tsfeatures`](https://github.com/robjhyndman/tsfeatures), includes implementations of a range of time-series features.
  - (there is also a [python port of `tsfeatures`](https://github.com/FedericoGarza/tsfeatures)).
- [`feasts`](https://feasts.tidyverts.org/) provides a collection of tools for the analysis of tidy time-series data represented as a [tsibble](https://tsibble.tidyverts.org/).

See also the [Rcatch22](https://github.com/hendersontrent/Rcatch22) feature set above (a subset of _hctsa_ features).

### [`TSFEL`](https://github.com/fraunhoferportugal/tsfel) (Python)

'Time Series Feature Extraction Library', is a python package with implementations of 60 simple time-series features (with unit tests).

### [`tsflex`](https://github.com/predict-idlab/tsflex) (Python)

A flexible and efficient toolkit for flexible time-series processing & feature extraction, that makes minimal assumptions about sequential data.
Includes support for a range of feature sets, including tsfresh, catch22, TSFEL, and Kats.

### [NeuroKit](https://github.com/neuropsychology/NeuroKit) (Python)

Includes a wide range of useful signal processing tools (like power spectral densities, detrending and bandpass filtering, and empirical mode decomposition).
It also includes estimation of complexity parameters (many entropies and correlation dimensions, see part of readme [here](https://github.com/neuropsychology/NeuroKit#complexity-entropy-fractal-dimensions-)) as well as detrended fluctuation analysis.

## Other packages and resources

Packages and resources related to time-series analysis.

### Generating time-series data from synthetic models (Matlab)

A Matlab repository for generating time-series data from diverse model systems is [here](https://github.com/benfulcher/TimeSeriesGeneration).


### [`sktime`](https://sktime.org/) (Python)

A unified framework for machine learning with time series.

### [`Khiva`](https://github.com/shapelets/khiva) (Python)

An open-source library of efficient algorithms to analyse time series using GPU and CPU.

### [`pyunicorn`](https://github.com/pik-copan/pyunicorn) (Python)

A python-based nonlinear time-series analysis and complex systems code package.
See this [publication](http://scitation.aip.org/content/aip/journal/chaos/25/11/10.1063/1.4934554).

### [`tslearn`](https://github.com/tslearn-team/tslearn) (Python)

A python package for performing machine learning using time-series data, including loading datasets from the UCR/UAE repository.

### [`TSFuse`](https://github.com/arnedb/tsfuse) (Python)

A python package that can extract features from multivariate time series.
