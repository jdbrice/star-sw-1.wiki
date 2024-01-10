## FTT Reconstruction Code

The FTT reconstruction code is responsible for reconstructing raw sTGC data into usable space points for the tracking. It also includes the simulation makers needed for pure simulation or embedding. 

## FTT Reco Chain Options
* `ftt` : `FttDat,FttHitCalib,FttClu,FttPoint` should be used to run the full ftt reconstruction chain (See below for details of each sub chain option)
* `FttDat` : Runs the `StFttRawHitMaker` for reading raw data from DAQ files
* `FttHitCalib`: Used to run the StFttHitCalibMaker - either on the fly caliber or ahead of time (in a calib production)
* `FttClu`: Runs the `StFttClusterMaker` which takes raw hits, applies hardware mapping and clusters them
* `FttPoint`: Runs the `StFttPointMaker` which takes clusters, and converts them into space points
* `FttQA`: runs the `StFttQAMaker` which provides standard QA histograms (See below)
* `fttFastSim` : Ftt fast simulator, produces space points directly (no longer up-to-date)
* `fttSim` : Ftt 'slow' simulator, injects realistic raw hits according to cluster formation - requires standard repo chain (except raw hit maker) to produce space points. This essentially replaces the `FttDat` option in the standard data repo chain


## StFttQAMaker
