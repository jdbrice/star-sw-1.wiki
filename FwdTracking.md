# Background Information

# Running the FWD track maker

## Chain Options
In production (with standard options and config etc.) the FWD tracking can be run in the BFC with the `fwdTrack` chain option. For instance a basic chain for FWD detectors and tracking:

```sh
in, dev2022, db, StEvent, MuDST, fcs, fst, ftt, fwdTrack
```

## How to run tracking on simulation

Sim link the `sim` macro directory at project root

```sh
ln -s StRoot/StFwdTrackMaker/macro/sim sim
```

There are three scripts that provide starsim + bfc:

1. Test track seed finder only (no track fitting)

    ```sh
    ./sim/run_batch_seed <JOB_ID>
    ```

    Uses the `seed.xml` configuration file

2. Test track fitting (with MC track finding)

    ```sh
    ./sim/run_batch_fast <JOB_ID>
    ```

    Uses the `fast_track.xml` configuration, check for exaxt options

3. Test track finding + fitting (analog to running on data) 

    ```sh
    ./sim/run_batch_full <JOB_ID>
    ```

    NOTE: "full" does not necessarily mean FST and PV are included, check the config file "full_track.xml"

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

Note: producing the event visualizations is very slow, so make sure to turn it off if you dont need it:

```cpp
fwdTrack->SetVisualize( false );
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


## Products and artifacts

The primary product of `StFwdTrackMaker` is the collection of `FwdTracks` stored in `StEvent/StFwdTrackCollection`. See the `StEvent/StFwdTrack.h` for the data included there. In principle it is everything needed for an analysis. And if not, feel free to make a pull request.

The `StFwdTrackMaker` can also be configured to output QA histograms. These are mostly used to debug the tracking itself:

```cpp
fwdTrack->SetGenerateHistograms( true );
```

The output filename is specified in the configuration with the top-level node:

```xml
<Output url="qa_histogram_file.root" />
```

The `StFwdTrackMaker` can also be configured to output a simple `ROOT TTree`. This is very useful for simple analysis or for investigating the performance of the tracking:

```cpp
fwdTrack->SetGenerateTree( true );
```

The TTree data members are defined by the `struct FwdTreeData` at the top of `StFwdTrackMaker.h`

```cpp
struct FwdTreeData {
  
    // hits from the sTGC;
    int fttN;
    vector<float> fttX, fttY, fttZ;
    vector<int> fttVolumeId;
    // Only avalaible for hits if MC
    vector<float> fttPt;
    vector<int> fttTrackId, fttVertexId;

    // todo: add FST hits

    // RC tracks
    int rcN;
    vector<float> rcPt, rcEta, rcPhi, rcQuality;
    vector<int> rcTrackId, rcNumFst, rcCharge;

    // MC Tracks
    int mcN;
    vector<float> mcPt, mcEta, mcPhi;
    vector<int> mcVertexId, mcCharge;

    // MC Level vertex info
    // maybe use also for TPC vertex if available in data
    int vmcN;
    vector<float> vmcX, vmcY, vmcZ;

    // track projections (those stored in StFwdTrack)
    int tprojN;
    vector<float> tprojX, tprojY, tprojZ;
    vector<int> tprojIdD, tprojIdT;

    // RAVE reco vertices
    int vrcN;
    vector<float> vrcX, vrcY, vrcZ;

    // Track hit deltas, useful for alignment checks
    int thdN;
    vector<float> thdX, thdY, thaZ;

    // Track finding computed criteria 
    // WIP, not filled as off 06-02-2022
    std::map<string, std::vector<float>> Crits;
    std::map<string, std::vector<int>> CritTrackIds;
};
```

Finally, the tracking code can produce visualization data in the [Wavefront OBJ](https://en.wikipedia.org/wiki/Wavefront_.obj_file) file format for 3D graphics. If you are interested ask me for more details.

# Configuration
