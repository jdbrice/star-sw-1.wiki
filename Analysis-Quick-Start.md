
This is a Quickstart tutorial for PicoDst based analysis of the FWD tracks


## Example PicoDst analysis codes:
Quickstart code is available in `StRoot/StFwdTrackMaker/macro/pico`
- See the `lambda_ana.C` for an example macro that reads from PicoDst to analyze both the MC tracks and FwdTracks (this example is used below). 
- An analysis to look for Lambda's in real data (similar to above, without the McTrack parts) - `data_lambda.C`
- General QA (`qa.C`)


```sh
root -b -q -l lambda_ana.C
```
will produce `lambda_analysis.root` with various histograms


## Accessing Specific Collections
### Looping on FwdTracks (this loop is the generic example for any TClonesArray type)
```cpp
for (int j = 0; j < fwdTracks->GetEntriesFast(); ++j) {
   StPicoFwdTrack *fwdTrack = static_cast<StPicoFwdTrack*>(fwdTracks->At(j));
   if (!fwdTrack) continue;
   if ( fwdTrack->trackType() != testTrackType ) continue; // Only tracks of chosen type
   // Get the corresponding Mc track (check if null after)
   auto mcTrack = static_cast<StPicoMcTrack*>(mcTracks->At(fwdTrack->idTruth() - 1));
}
```


## Standalone (ROOT dependency only)
To make analysis easier, I have provided standalone branch types for the most common branches needed in an analysis of FWD detector systems. (This is how the `lambda_ana.C` example above works)
The example includes access to the following PicoDst branches:
- McTrack
- McVertex
- FwdTracks
- FwdVertices
- FcsHits
- FcsClusters
Since these are the most commonly used for a Fwd analysis, though additional branches can be added easily. 

## Accessing Additional PicoDst branches
Reading from an additional branch requires these items:
1. Add a stub version of the class (see e.g. `StPicoFcsCluster.hpp` as an example) - no implementation is needed, so just take the header and "implement" the ctor etc. by making them empty functions `{}`. NOTE: make sure the headers use the `.hpp` extension (if you use `.h` then cons will try to compile them into the ROOT dictionary and it will break)
2. Create a `TClonesArray` object
3. Set the branch address for your new object to the corresponding PicoDst branch
4. Make sure to clear the TClonesArray at the beginning of each event.


These steps are followed for the existing branches:

```c++
#include "StPicoMcTrack.hpp"
#include "StPicoMcVertex.hpp"
#include "StPicoFwdTrack.hpp"
#include "StPicoFwdVertex.hpp"
#include "StPicoFcsHit.hpp"
#include "StPicoFcsCluster.hpp"
```

```c++
// make a TClonesArray for each branch
TClonesArray *mcTracks = new TClonesArray("StPicoMcTrack", 1000);
TClonesArray *mcVertices = new TClonesArray("StPicoMcVertex", 1000);
TClonesArray *fwdTracks = new TClonesArray("StPicoFwdTrack", 1000);
TClonesArray *fwdVertices = new TClonesArray("StPicoFwdVertex", 1000);
TClonesArray *fcsHits = new TClonesArray("StPicoFcsHit", 1000);
TClonesArray *fcsClusters = new TClonesArray("StPicoFcsCluster", 1000);
```


```c++
// Set the branch address for each 
chain->SetBranchAddress("McTrack", &mcTracks);
chain->SetBranchAddress("McVertex", &mcVertices);
chain->SetBranchAddress("FwdTracks", &fwdTracks);
chain->SetBranchAddress("FwdVertices", &fwdVertices);
chain->SetBranchAddress("FcsHits", &fcsHits);
chain->SetBranchAddress("FcsClusters", &fcsClusters);
```

```c++
mcTracks->Clear(); // Clear the TClonesArray for each entry
mcVertices->Clear(); // Clear the TClonesArray for each entry
fwdTracks->Clear(); // Clear the TClonesArray for each entry
fwdVertices->Clear(); // Clear the TClonesArray for each entry
fcsHits->Clear(); // Clear the TClonesArray for each entry
fcsClusters->Clear(); // Clear the TClonesArray for each entry
```