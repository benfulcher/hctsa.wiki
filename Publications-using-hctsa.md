This page lists scientific research publications that have used _hctsa_

Where journal articles (&#x1F4D7;) are not open access, we also provide a link to the preprint (&#x1F4D9;).
Links to Github code repositories (:octocat:) are provided where possible.

### Our Research :closed_book:

#### Methods papers

The following publications for details of how the highly-comparative approach to time-series analysis has developed since our initial publication in 2013.
We:

- **Reduced the _hctsa_ feature library down to a reduced set of 22 efficiently coded features: _catch22_**.
  - [&#x1F4D7; CAnonical Time-series CHaracteristics](https://doi.org/10.1007/s10618-019-00647-x). *Data Mining and Knowledge Discovery* **33**, 1821 (2019).
  - [:octocat: _catch22_ Code](https://github.com/DynamicsAndNeuralSystems/catch222).
- **Developed a software package for highly-comparative time-series analysis, _hctsa_** (includes applications to high throughput phenotyping of _C. Elegans_ and Drosophila movement time series).
  - [&#x1F4D7; _hctsa_: A Computational Framework for Automated Time-Series Phenotyping Using Massive Feature Extraction](http://www.cell.com/cell-systems/fulltext/S2405-4712\(17\)30438-6). _Cell Systems_ **5**, 527 (2017).
  - [:octocat: Code (fly)](https://github.com/benfulcher/hctsa_phenotypingFly) &
  [:octocat: Code (worm)](https://github.com/benfulcher/hctsa_phenotypingWorm).
- **Introduced the feature-based time-series analysis methodology**
  - [&#x1F4D7; Feature-based time-series analysis](https://www.crcpress.com/Feature-Engineering-for-Machine-Learning-and-Data-Analytics/Dong-Liu/p/book/9781138744387).
    _Feature Engineering for Machine Learning and Data Analytics_, CRC Press (2018).
    [&#x1F4D9; Preprint](https://arxiv.org/abs/1709.08055).
- **Showed that the behavior of thousands of time-series methods on thousands of different time series can be used to organize the interdisciplinary time-series analysis literature**
  - [&#x1F4D7; Highly comparative time-series analysis: the empirical structure of time series and their methods](http://rsif.royalsocietypublishing.org/content/10/83/20130048.full).
    _J. Roy. Soc. Interface_ (2013).

#### Applications papers

We have used _hctsa_ to:

- (in combination with [_pyspi_](https://github.com/DynamicsAndNeuralSystems/pyspi)) to find dynamical signatures of psychiatric disorders from resting-state fMRI data.
    - [&#x1F4D9; _bioRxiv_ (2023)]().
- Predict individual response to rTMS depression treatment from EEG data.
    - [&#x1F4D9; _medRxiv_ (2023)](https://doi.org/10.1101/2023.10.24.23297492).
- Distinguish meditators from non-meditators from 30s of resting-state EEG data.
    - [&#x1F4D7; _Neural Networks_ (2023)](https://doi.org/10.1016/j.neunet.2023.12.007).
- Identify neurophysiological signatures of cortical micro-architecture.
    - [&#x1F4D7; _Nature Communications_ (2023)](https://doi.org/10.1038/s41467-023-41689-6).
- Classify stars from NASA's _Kepler_ Mission.
  - [&#x1F4D7; _Monthly Notices of the Royal Astronomical Society_ (2022)](https://doi.org/10.1093/mnras/stac1515).
- Determine how striatal neuromodulation affect brain dynamics in thalamus and cortex.
  - [&#x1F4D7; _eLife_ (2023)](https://doi.org/10.7554/eLife.78620).
- Uncover the dynamical structure of sleep EEG.
  - [&#x1F4D7; _Sleep Medicine_ (2022)](https://doi.org/10.1016/j.sleep.2022.06.013).
- Show how gradients of variation in time-series properties of BOLD dynamics vary with physiological variation and structural connectivity in the human neocortex.
  - [&#x1F4D7; _eLife_ (2020)](https://doi.org/10.7554/eLife.62116).
- Distinguish targeted perturbations to mouse fMRI dynamics
  - [&#x1F4D7; _Cerebral Cortex_ (2020)](https://doi.org/10.1093/cercor/bhaa084).
  - [:octocat: Code](https://github.com/benfulcher/hctsa_DREADD).
- Connect structural brain connectivity to fMRI dynamics (mouse)
  - [&#x1F4D7; _Chaos_ (2017)](http://aip.scitation.org/doi/10.1063/1.4979281).
- Connect structural brain connectivity to fMRI dynamics (human)
  - [&#x1F4D7; _Network Neuroscience_ (2020)](https://doi.org/10.1162/netn_a_00151).
- Distinguish time-series patterns for data-mining applications
  - [&#x1F4D7; _IEEE Trans. Knowl. Data Eng._ (2014)](http://ieeexplore.ieee.org/lpdocs/epic03/wrapper.htm?arnumber=6786425).
- Classify babies with low blood pH from fetal heart rate time series
  - [&#x1F4D7; _34th Ann. Int. Conf. IEEE EMBC_ (2012)](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=6346629).

### Others' Research :closed_book:

(Let me know if I've missed any!)

_hctsa_ has also been used to:

#### Biology

- Extract acoustic features from social vocal accommodation in adult marmoset monkeys. [&#x1F4D9; _bioRxiv_ (2023)](https://doi.org/10.1101/2023.09.22.559020).
- Track _Drosophila_ in real time for high-throughput behavioral phenotyping. [&#x1F4D7; _eLife_ (2023)](https://elifesciences.org/articles/86695).
- Detect anger from photoplethysmography (PPG) sensors [&#x1F4D7; _Journal of NeuroEngineering and Rehabilitation_ (2023)](https://doi.org/10.1186/s12984-023-01217-5).
- Identify and distinguish marmoset vocalisations from audio, using Adaboost feature selection from _hctsa_ features [&#x1F4D7; _J. Roy. Soc. Interface_ (2023)](https://doi.org/10.1098/rsif.2023.0399).
- Discriminate zebra finch songs in different social contexts. [&#x1F4D7; _PLoS Computational Biology_ (2021)](https://doi.org/10.1371/journal.pcbi.1008820).
- Distinguish electromagnetic field exposure from zebrafish locomotion time series. [&#x1F4D7; _Sensors_ (2020)](https://doi.org/10.3390/s20174818).

#### Cellular Neuroscience

- Assess stress-induced changes in astrocyte calcium dynamics. [&#x1F4D7; _Nature Communications_ (2020)](https://www.nature.com/articles/s41467-020-15778-9).
- Assess the stress controllability of neurons from their activity time series. [&#x1F4D7; _Nature Neuroscience_ (2020)](https://www.nature.com/articles/s41593-020-0591-0).

#### Neuroimaging

- Understand changes in fMRI brain dynamics in patients with epilepsy [&#x1F4D7; _Communications Biology_ (2024)](https://www.nature.com/articles/s42003-024-05819-0).
- Extract EEG markers of cognitive decline. [&#x1F4D7; _npj Aging_ (2024)](https://doi.org/10.1038/s41514-023-00129-x).
- Detect EEG markers of seizure disorders. [&#x1F4D7; _Brain Communications_ (2023)](https://doi.org/10.1093/braincomms/fcad330).
- Estimate brain age in children from EEG. [&#x1F4D7; _45th Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC)_ (2023)](https://ieeexplore.ieee.org/abstract/document/10340663)
- Capture a distinctive fingerprint of a individual's resting-state fMRI data. [&#x1F4D9; _ResearchSquare_ (2023)](https://www.researchsquare.com/article/rs-3344208/v1).
- As a partial source of features for building a cognitive assessment model from resting-state EEG [&#x1F4D9; _ResearchSquare_ (2023)](https://doi.org/10.21203/rs.3.rs-3119061/v1).
- Identify methamphetamine users from EEG time series [&#x1F4D9; _ResearchSquare_ (2023)](https://doi.org/10.21203/rs.3.rs-3052453/v1).
- Compute temporal profile similarity for individual fingerprinting from human fMRI data. [&#x1F4D7; _Network Neuroscience_ (2023)](https://doi.org/10.1162/netn_a_00320).
- Extract gradients from fMRI _hctsa_ time-series features to understand the relationship between schizophrenia and nicotine dependence. [&#x1F4D7; _Cerebral Cortex_ (2023)](https://doi.org/10.1093/cercor/bhad030).
- Classify endogenous (preictal), interictal, and seizure-like (ictal) activity from local field
potentials (LFPs) from layers II/III of the primary somatosensory cortex of young mice (using feature selection methods from an initial pool of _hctsa_ features). [&#x1F4D9; _SciTePress_ (2023)](https://www.scitepress.org/Papers/2023/116256/).
- Characterize subnetworks of the frontoparietal control network from fMRI recordings. [&#x1F4D9; _bioRxiv_ (2023)](https://doi.org/10.1101/2023.09.06.556465).
- Distinguish motor-evoked potentials corresponding to multiple sclerosis. [&#x1F4D7; _Front. Neuroinform._ (2020)](https://doi.org/10.3389/fninf.2020.00028).
- Find time-series properties of motor-evoked potentials that predict multiple sclerosis progression after two years. [&#x1F4D7; _BMC Neurology_ (2020)](https://doi.org/10.1186/s12883-020-01672-w).
- Detect mild cognitive impairment using single-channel EEG to measure speech-evoked brain responses. [&#x1F4D7; _IEEE Transactions on Neural Systems and Rehabilitation Engineering_ (2019)](https://ieeexplore.ieee.org/abstract/document/8693868).

#### Medicine—General

- Differentiate tremor disorders using massive feature extraction, outperforming the best traditional tremor statistic. [&#x1F4D9; _MedRxiv_ (2024)](https://www.medrxiv.org/content/10.1101/2024.03.14.24303988).
- Identify sepsis in very low birth weight (<1.5kg) infants from heart rate signals, identifying heart rate characteristics of reduced variability and transient decelerations. [&#x1F4D9; _MedRxiv_ (2024)](https://www.medrxiv.org/content/10.1101/2024.02.03.24302230v1)
- Identify physiological features predictive of respiratory outcomes in extremely pre-term infants from bedside monitor data. [&#x1F4D9; _MedRxiv_ (2024)](https://www.medrxiv.org/content/10.1101/2024.01.24.24301724v1)
- Identify novel heart-rate variability metrics, including `RobustSD`, to create a parsimonious model for cerebral palsy prediction in preterm neonatal intensive care unit patients. [&#x1F4D7; _Pediatric Research_ (2023)](https://www.nature.com/articles/s41390-023-02853-2).
- Predicting post cardiac arrest outcomes. [&#x1F4D7; _Anaesthesia Critical Care & Pain Medicine_ (2022)](https://doi.org/10.1016/j.accpm.2021.101015).
- Discover signatures of fatal neonatal illness from vital signs. [&#x1F4D7; _npj Digital Medicine_ (2022)](https://doi.org/10.1038/s41746-021-00551-z).
- Prediction of post-cardiac arrest outcomes at discharge from physiological time series recorded on the first day of intensive care. [&#x1F4D7; _Anaesthesia Critical Care & Pain Medicine_ (2021)](https://doi.org/10.1016/j.accpm.2021.101015).
- Detect falls from wearable sensor data. [&#x1F4D7; _Scientific Reports_ (2021)](https://doi.org/10.1038/s41598-021-02537-z).
- Detect falls from wearable sensor data. [&#x1F4D7; _Biosensors_ (2021)](https://doi.org/10.3390/bios11080284).
- Detect falls in elderly people from accelerometer data. [&#x1F4D7; _IEEE International Conference on Information and Communication Technology for Sustainable Development_ (2021)](https://doi-org/10.1109/ICICT4SD50815.2021.9396919).
- Detect falls of elderly people using wearable sensors. [&#x1F4D7; _IEEE Access_ (2021)](https://doi.org/10.1109/ACCESS.2021.3056441).
- Demonstrate that the suppression of essential tremor is due to a disruption of oscillations in the olivocerebellar loop. [&#x1F4D7; _Nature Communications_ (2021)](https://doi.org/10.1038/s41467-020-20581-7).
- Classify heartbeats measured using single-lead ECG. [&#x1F4D7; _IEEE 42nd International Convention on Information and Communication Technology, Electronics and Microelectronics (MIPRO)_ (2019)](https://ieeexplore.ieee.org/abstract/document/8757135).
- Assess muscles for clinical rehabilitation. [&#x1F4D7; _39th Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC)_ (2017)](https://ieeexplore.ieee.org/abstract/document/8037372/).
- Select features for fetal heart rate analysis using genetic algorithms. [&#x1F4D7; _Physiological Measurement_ (2014)](http://iopscience.iop.org/article/10.1088/0967-3334/35/7/1357/meta).

#### Medicine—Pathology

- Screen for COVID-19 using digital holographic microscopy. [&#x1F4D7; _Biomedical Optics Express_ (2022)](https://doi.org/10.1364/BOE.466005).
- Detect COVID-19 from red blood cells using digital holographic microscopy. [&#x1F4D7; _Optics Express_ (2022)](https://doi.org/10.1364/OE.442321).
- Identify the biogeographic heterogeneity of mucus, lumen, and feces. [&#x1F4D7; _PNAS_ (2021)](https://doi.org/10.1073/pnas.2019336118).

#### Engineering

- Detect keyhole porosity formation during laser irradiation of Ti-6Al-4V substrates. [&#x1F4D7; Additive Manufacturing (2023)](https://doi.org/10.1016/j.addma.2023.103810).
- Diagnose a spacecraft propulsion system utilizing data provided by the Prognostics and Health Management (PHM) society, as part of the Asia-Pacific PHM conference’s data challenge, 2023. [&#x1F4D7; _Proceedings of the Asia Pacific Conference of the PHM Society_ (2023)](https://doi.org/10.36001/phmap.2023.v4i1.3596).
- Identify keyhole pores in a laser powder-bed fusion process using acoustic and inline pyrometry time series. [&#x1F4D7; _Journal of Materials Processing Technology_ (2022)](https://doi.org/10.1016/j.jmatprotec.2022.117656).
- Identify faults in a large-scale industrial process. [_PhD Thesis_](https://hdl.handle.net/1721.1/139296).
- Detect false data injection attacks into smart meters. [&#x1F4D7; _IEEE Access_ (2021)](https://www.researchgate.net/publication/355683485_Big_Data-Driven_Detection_of_False_Data_Injection_Attacks_in_Smart_Meters/references).
- Predict pending loss of power stability from generator response signals. [&#x1F4D7; _IEEE Access_ (2021)](https://doi.org/10.1109/ACCESS.2021.3099459).
- Detect seeded bearing faults on a wind turbine subjected to non-stationary wind speed [&#x1F4D7; _Proceedings of the Seventeenth International Conference on Condition Monitoring and Asset Management_ (2021)](https://ris.uni-paderborn.de/record/22507).
- Recognize hand gestures. [&#x1F4D7; _PLoS ONE_ (2020)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0227039).
- Distinguish energy use behaviors from smart meter data. [&#x1F4D7; _Energy and Buildings_ (2019)](https://doi.org/10.1016/j.enbuild.2019.07.019).
- Non-intrusively monitor load for appliance detection and electrical power saving in buildings. [&#x1F4D7; _Energy and Buildings_ (2019)](https://doi.org/10.1016/j.enbuild.2019.05.028).
- Evaluate asphalt irregularity from smartphone sensors. [&#x1F4D7; _International Symposium on Intelligent Data Analysis_ (2018)](https://link.springer.com/chapter/10.1007/978-3-319-68765-0_27).

#### Geoscience

- Detecting earthquakes from seismic recordings [&#x1F4D7; _Geophysical Prospecting_ (2023)](https://doi.org/10.1111/1365-2478.13386).
- Find temporal patterns for reconstructing surface soil moisture time series [&#x1F4D7; _Journal of Hydrology_ (2023)](https://doi.org/10.1016/j.jhydrol.2023.129579).
- Predict earthquakes (in the following month) from seismic indicators in Bangladesh. [&#x1F4D7; _IEEE Access_ (2021)](https://doi.org/10.1109/ACCESS.2021.3071400).
- Detect earthquakes in Groningen, The Netherlands. [&#x1F4D7; _82nd EAGE Annual Conference & Exhibition Workshop Programme_ (2020)](https://www.earthdoc.org/content/papers/10.3997/2214-4609.202011128).
