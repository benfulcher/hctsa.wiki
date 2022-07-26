A collection of good resources for time-series analysis (including in other programming languages like python and R) are listed here.
See also larger collections of time-series resources, by [Lukasz Mentel](https://github.com/lmmentel/awesome-time-series) and, focused on python: [Max Christ](https://github.com/MaxBenChrist/awesome_time_series_in_python).

## _hctsa_

Packages and resources related to _hctsa_.

### Cluster computing

- [`distributedhctsa`](https://github.com/benfulcher/distributed_hctsa) provides code for distributing _hctsa_ calculations across nodes of a computing cluster.
- [`Autohctsa`](https://github.com/brendanjohnharris/Autohctsa) provides code for setting an _hctsa_ feature-extraction job running on a computing cluster without leaving your local machine (with associated Julia helper code).

### [Candidate Feature Lab](https://github.com/benfulcher/CandidateFeatureLab)

A repository for testing new time-series analysis algorithms for redundancy (and assessing whether to include into _hctsa_).

### [`hctsa-py`](https://github.com/fairscape/hctsa-py)

An work in progress to recode many _hctsa_ time-series analysis features into native python code.

### [`pyopy`](https://github.com/strawlab/pyopy)

This excellent repository allows users to run *hctsa* software from within python.

### [`hctsaAnalysisPython`](https://github.com/benfulcher/hctsaAnalysisPython)

Some preliminary python code for analyzing the results of _hctsa_ calculations.

## Feature sets derived from _hctsa_

### [`catch22`](https://github.com/DynamicsAndNeuralSystems/catch22)

A reduced set of 22 features (trained on 93 time-series classification problems), coded in C. There are also packages to access the features from R, [Rcatch22](https://github.com/hendersontrent/Rcatch22), python, [pycatch22](https://github.com/DynamicsAndNeuralSystems/pycatch22), and Julia, [Catch22.jl](https://github.com/brendanjohnharris/Catch22.jl).

### [`catchamouse16`](https://github.com/NeuralSystemsAndSignals/catchaMouse16)

A reduced set of 16 features (trained on mouse fMRI data), coded in C with wrappers for use in python, R, etc.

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

A flexible and efficient toolkit for flexible time-series processing & feature extraction, that makes minimal assumptions about sequential data. Includes support for a range of feature sets, including tsfresh, catch22, TSFEL, and Kats.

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
