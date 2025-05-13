# Background Information
The STAR Fwd tracker follows a common track finding + fitting procedure:
1. `Hits` are loaded from various detectors (FST, sTGC, EPD) and sorted into hitmaps 
2. Track Finding via pattern recognition using a cellular automata approach.
3. Track Fitting of all track `seeds` found in the pattern recognition step
4. Track Fitting in multiple steps:
> 1. Global track fitting: Only measurements from FWD detectors are used
> 2. Beamline track fitting: FWD measurements + beam line (0, 0, 0) -> (+/-0.1, +/-0.1, +/-100) (TODO: use calibrated beam line)
> 3. Primary track Fitting: FWD measurements + event primary vertex
> 4. FWD vertex + track fitting: FWD vertices are fit from global tracks (see ...) and then tracks are refit with the vertices they belong to.

# Running the FWD track maker

## Chain Options
In production (with standard options and config etc.) the FWD tracking can be run in the BFC with the `fwdTrack` chain option. For instance a basic chain for FWD detectors and tracking:

```sh
in, dev2022, db, StEvent, MuDST, fcs, fst, ftt, fwdTrack
```

## Run tracking on data from DAQ files

The Forward upgrade group has shared disk space at:

```sh
/gpfs01/star/pwg_tasks/FwdCalib/
```

Restored daq files can be found in the `DAQ` sub-directory (previously at my personal `/star/data03/pwg/jdb/FWD/daq/`).
Feel free to add (and organize) any restored DAQ files into this location.


In order to run on DAQ files, first sim link the `daq` macro directory at project root:

```sh
ln -s StRoot/StFwdTrackMaker/macro/daq daq
```

the run on a daq file named (or symlinked) `input.daq` with the config in `daq/daq_track.xml`:

```sh
./daq/daq_track.C >& LOG
```

or specifying the optional parameters:

```sh
root4star -b -q -l 'daq/daq_track.C( "path_to_input_file.daq", "path_to_config.xml", "dev2022" )'
```

the `daq_track.C` macro just loads necessary libraries and performs some setup to run the basic BFC chain:

```sh
in, dev2022, db, StEvent, MuDST, fcs, fst, ftt
```

### Submitting jobs to condor

See the provided submission script: [StFwdTrackMaker/macro/daq/submit.xml](https://github.com/jdbrice/star-sw-1/blob/fwd-tracking/StRoot/StFwdTrackMaker/macro/daq/submit.xml)

You need to change:

1. Number of events to process  (first argument in)
   ```sh
   root4star -b -q -l 'daq/daq_track.C( 2, "'$INPUTFILE0'" )'
   ```
3. Filelist as input (and num files)
   ```xml
   <input URL="filelist:/gpfs01/star/pwg_tasks/FwdCalib/DAQ/zeroField_Alignment.lis" nFiles="1" />
   ```
5. output paths
   ```xml
    <stdout URL="file:/star/data03/pwg/jdb/scratch/log/log_$JOBID.log" />
    <stderr URL="file:/star/data03/pwg/jdb/scratch/log/err_$JOBID.err" />
    <output fromScratch="job_*.root" toURL="file:/star/data03/pwg/jdb/scratch/" />

    <Generator>
      <Location>/star/data03/pwg/jdb/scratch/gen</Location>
    </Generator>
   ```

Submit from the project root with:

```sh
star-submit daq/submit.xml
```


## StFwdHitLoader
The StFwdHitLoader is responsible for loading in the FST, sTGC and EPD hits from various sources (GEANT, StEvent, MuDst)
source:
- `StRoot/StFwdTrackMaker/StFwdHitLoader.h`
- `StRoot/StFwdTrackMaker/StFwdHitLoader.cxx`

### Usage
The default hit source for all detectors is `StEvent`. Even when running e.g. MuDst->PicoDst conversion, the StMuDst2StEventMaker is run, so the default `StEvent` source works for all production cases. 

You may want to override the hit source for various reasons (running on simulation). You do not use the StFwdHitLoader directly, you can set the hit source via:
```cpp
void StFwdTrackMaker::setFttHitSource( StFwdHitLoader::DataSource ds );
void StFwdTrackMaker::setFstHitSource( StFwdHitLoader::DataSource ds );
void StFwdTrackMaker::setEpdHitSource( StFwdHitLoader::DataSource ds );
```

The `enum` is provided for clarity:
```cpp
enum DataSource { GEANT=0, STEVENT, MUDST, IGNORE };
```

However, in root5 it doesnt seem to work in a macro without including the header, so you can use [0, 1, 2, 3] accordingly. 
Note: you can set a detector to `IGNORE` (3) to intentionally ignore all hits from that detector. 
