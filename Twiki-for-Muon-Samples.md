Welcome to the InjectCSCPatterns wiki!

This page is used to document some important samples we need to use. In general, the RelVal samples
are produced for each pre CMSSW version and the data files are stored in /eos/cms/store/relval/ on lxplus

For example, the RelVal samples for CMSSW_12_5_0_pre4 is under /eos/cms/store/relval/CMSSW_12_5_0_pre4 on lxplus

## RelVal samples 
| Sample short name  | data path |
| ------------- | ------------- |
| PU0, fixed pt=10GeV | [/RelValSingleMuPt10/CMSSW_12_4_0_pre3-123X_mcRun3_2021_realistic_v14-v1/GEN-SIM-DIGI-RAW](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FRelValSingleMuPt10%2FCMSSW_12_4_0_pre3-123X_mcRun3_2021_realistic_v14-v1%2FGEN-SIM-DIGI-RAW&instance=prod/global) |
| PU0, fixed pt=100GeV | [/RelValSingleMuPt100/CMSSW_12_4_0_pre3-123X_mcRun3_2021_realistic_v14-v1/GEN-SIM-DIGI-RAW](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FRelValSingleMuPt100%2FCMSSW_12_4_0_pre3-123X_mcRun3_2021_realistic_v14-v1%2FGEN-SIM-DIGI-RAW&instance=prod/global) |
| PU0, fixed pt=100GeV | [/RelValSingleMuPt1000/CMSSW_12_4_0_pre3-123X_mcRun3_2021_realistic_v14-v1/GEN-SIM-DIGI-RAW](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FRelValSingleMuPt1000%2FCMSSW_12_4_0_pre3-123X_mcRun3_2021_realistic_v14-v1%2FGEN-SIM-DIGI-RAW&instance=prod/global) |
| PU0 Zprime to MuMu |  [/RelValZpToMM_m6000_14TeV/CMSSW_12_3_0_pre2-122X_mcRun3_2021_realistic_v5-v1/GEN-SIM-DIGI-RAW](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FRelValZpToMM_m6000_14TeV%2FCMSSW_12_3_0_pre2-122X_mcRun3_2021_realistic_v5-v1%2FGEN-SIM-DIGI-RAW&instance=prod/global) | 
| Run3 PU Zprime to MuMu | [/RelValZpToMM_m6000_14TeV/CMSSW_12_2_0-PU_122X_mcRun3_2021_realistic_v5-v1/GEN-SIM-DIGI-RAW](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FRelValZpToMM_m6000_14TeV%2FCMSSW_12_2_0-PU_122X_mcRun3_2021_realistic_v5-v1%2FGEN-SIM-DIGI-RAW&instance=prod/global) |

## Physics samples

## Private samples

## Minibias samples
|data path|
| ------ |
|[/RelValMinBias_14TeV/CMSSW_12_2_0_pre3-122X_mcRun3_2021_realistic_v5-v1/GEN-SIM](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FRelValMinBias_14TeV%2FCMSSW_12_2_0_pre3-122X_mcRun3_2021_realistic_v5-v1%2FGEN-SIM&instance=prod/global)|
|[/RelValMinBias_14TeV/CMSSW_12_5_0_pre5-125X_mcRun3_2022_realistic_v3-v1/GEN-SIM](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FRelValMinBias_14TeV%2FCMSSW_12_5_0_pre5-125X_mcRun3_2022_realistic_v3-v1%2FGEN-SIM&instance=prod/global)|


## How to directly download the files from [CMSDAS](https://cmsweb.cern.ch/das)

```
xrdcp root://cmsxrootd.fnal.gov/{filename} .
```
filename should be found by clicking Files under data path on cmsweb.das.ch. for example one data file for RelVal fixed pt=1000GeV sample is [/store/relval/CMSSW_12_4_0_pre3/RelValSingleMuPt1000/GEN-SIM-DIGI-RAW/123X_mcRun3_2021_realistic_v14-v1/2580000/27a95851-6358-485b-b15b-619f3404d795.root](https://cmsweb.cern.ch/das/request?input=file%3D%2Fstore%2Frelval%2FCMSSW_12_4_0_pre3%2FRelValSingleMuPt1000%2FGEN-SIM-DIGI-RAW%2F123X_mcRun3_2021_realistic_v14-v1%2F2580000%2F27a95851-6358-485b-b15b-619f3404d795.root&instance=prod/global)

The corresponding command to download above file is 
```
xrdcp root://cmsxrootd.fnal.gov//store/relval/CMSSW_12_4_0_pre3/RelValSingleMuPt1000/GEN-SIM-DIGI-RAW/123X_mcRun3_2021_realistic_v14-v1/2580000/27a95851-6358-485b-b15b-619f3404d795.root .
```

If you are working in the US, it is best to use cmsxrootd.fnal.gov, while in Europe and Asia, it is best to use xrootd-cms.infn.it. There is also a "global redirector" at cms-xrd-global.cern.ch which will query all locations but might be quite slow.