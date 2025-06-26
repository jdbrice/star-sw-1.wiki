
# Single Particle guns
- 100K Lambda->p + pi-
  - FZD: /gpfs01/star/pwg_tasks/FwdCalib/FZD/lambda/
  - PROD: /gpfs01/star/pwg_tasks/FwdCalib/PROD/LambdaGun
- 100K Jpsi -> e+ + e-
  - FZD: /gpfs01/star/pwg_tasks/FwdCalib/FZD/jpsi/
  - PROD:
- 100K pi+
  - FZD: /gpfs01/star/pwg_tasks/FwdCalib/FZD/single_muon_plus/
  - PROD: 
- 100K pi-
  - FZD: /gpfs01/star/pwg_tasks/FwdCalib/FZD/single_pion_minus/
  - PROD: 
- 500K mu-
  - FZD: /gpfs01/star/pwg_tasks/FwdCalib/FZD/single_muon_minus/
  - PROD:
- 500K mu+
  - FZD: /gpfs01/star/pwg_tasks/FwdCalib/FZD/single_muon_plus/
  - PROD: 


## Pythia FZD files
- Sample m302024: /gpfs01/star/pwg/mrosales/jetFinderTest2024/star-sw/Jet_Data_NoFilter_500/
  - Each file contains 10K Events ~ 1M total
  - Each file was produced under the StarPythia Framework ( [STAR TUNE](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.100.052005) ) version 6.4.28 for reference of the macro that was used see [runPythia.C](https://github.com/jdbrice/star-sw-1/blob/main/StRoot/StFwdTrackMaker/macro/sim/runPythia.C) 
  - The corresponding processes that are allowed are those that fall under QCD and are set through msel=1. 
  - Additionally a minimum partonic PT cut was made of 5 GeV thcouh ckin(3). 

## Produced simulation files
- sample m302024: /gpfs01/star/pwg_tasks/FwdCalib/PROD/pythia-oct-30-2024-with-FCS/ (date oct 30, 2024, git: 01f5d0)
  - Includes: Event, MuDst, PicoDst, FwdTree, and FwdFitQA
  - ~1M events 
- sample m302024: /gpfs01/star/pwg_tasks/FwdCalib/PROD/pythia-oct-30-2024-wo-FCS/ (date oct 30, 2024, git: 01f5d0
  - NO FCS (will rerun asap and provide a new production)
  - Includes: Event, MuDst, PicoDst, FwdTree, and FwdFitQA
  - 420K events
