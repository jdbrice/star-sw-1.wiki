# FWD Software Weekly Meetings

## May 21, 2025
* FwdFitQAMaker: Does a lot of things that people should be aware of - go through Pythia Plots as examples -> please add to this instead of creating your own QA maker! Note the difference with the FwdQAMaker
* Pythia Production: Track types and refit (+EPD) -> Global, Beamline, Primary, Secondary
  * Refit (hit adding) is now done after each initial fit
  * Global fit uses generic seed, but now other fits use the result of the global fit as their seed -> is this better? I ran a few tests (10 events) and saw little difference in the # of e.g. Beamline tracks converge, but I did not study quantitatively.
* Another data production can happen now, just needs to be submitted. 
* EPD - see EPD page, including in tracking now - both simulation and data show good correlations. Show FwdFitQA from Pythia as example
* Any look at the one Run of production data?
* Many updates to code structure to make it more useable and more consistent: Show sim.C and the new options added to the StFwdTrackMaker.h
* Alignment Status: on hold last week as student is busy with conference. Ask about "LOCAL" FST hit position -> talk about the issue that was found with it.
* People at OSU now working on FWD: Balasz (Lambda), Amarise (Track finding), Olivia (Resolution studies), Xihe (Alignment)

