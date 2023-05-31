
## What is NI RF Data Recording
NI RF Data Recording uses the Signal Metadata Format (SigMF) format to store recorded datasets and provides an API on top to configure automatic data set recording campaigns.

The NI RF Data Recoding API supports both JSON and YAML configuration files.

## DSS vs NI RF Data Recording
DSS also supports a common definition file for the testbeds, or in NI terms: the NI's USRP SDR platform setup.
In addition, DSS does not limit the storage of data to RF-data only. Furthermore, NI RF Data Recording currently only supports the high-end NI X310 and X410 USRPs.

Aim of DSS: 
- Provides metadata to store data sets in a standardized fashion. 
- API to support general processing, e.g., FFT
- Describe the conducted experiments.

In contrast to DSS's aims, NI RF Data Recording is used to configure an experiment plan, while DSS only describes the experiment plan, allowing it to support hardware-agnostic experiment descriptions. While this is not the intent of DSS, it however, does not limit DSS to be used to also configure experiments. 


DSS supports mobility, i.e., the movement of the UE with respect to the testbed. 


| | DSS | SigMF | NI RF Data Recording|
|--------|-------|--------|--------|
Language | Python | - | Python |
Configuration | YAML | JSON | YAML or JSON|

