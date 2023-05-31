
## What is NI RF Data Recording
NI RF Data Recording uses the Signal Metadata Format (SigMF) format to store recorded datasets and provides an API on top to configure automatic data set recording campaigns.

The NI RF Data Recoding API supports both JSON and YAML configuration files.

## What is different
DSS also supports a common definition file for the testbeds, or in NI terms: the NI's USRP SDR platform setup.
In addition, DSS does not limit the storage of data to RF-data only. Furthermore, NI RF Data Recording currently only supports the high-end NI X310 and X410 USRPs.

DSS supports mobility, i.e., the movement of the UE with respect to the testbed. 


| | DSS | SigMF | NI RF Data Recording|
|--------|-------|--------|--------|
Language | Python | - | Python |
Configuration | YAML | JSON | YAML or JSON|

