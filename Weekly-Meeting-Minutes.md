# June 18
- we missed 2 meetings in a row bc of my travel
- Discussion of the lambda, psi, single particle gen scripts and submit files
- Use of Alma9 nodes for running jobs (see tutorials here: https://star-juniors.github.io/software/a9.html)
- FZD and productions under corresponding directories on FWDCalib disk: /gpfs01/star/pwg_tasks/FwdCalib/
- Emily's presentation
 - Try using tighter track selection (chi^2 cuts) and selecting global / BLC / primary
 - Use the newest Pythia sample to be consistent
- Todo:
  - Make sure GitHub is up-to-date
  - post productions for all sets, including running on the production_pp data

# May 21, 2025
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

* Notes from David:
  * Integrate EPD vertex finding code from David 
  * FCS Collection PreShower calibration based on calibrated EPD nMIPs (good project for undergrad)
  * Cross check the scale factor for EPD time difference to vertex. Use TPC vertex to check EPD vertex to see if there is an offset / scale (timing of EPD electronics)
* Notes from Barak:
  * we need to check the fitting to see if we have a singularity at theta=0, maybe design the fit seeds to prevent this
  * Try skipping global track fit, going straight to beamline, primary (use the seeds directly) -> this gives e.g. seeds of 2 hit points a better chance since the PV (beamline) provides enough constraint for a real track fit (3 points minimum). 

~40% efficiency (Blue is all global seeds, Red are GOOD global fits)
![Screenshot 2025-05-21 at 12 05 28 PM](https://github.com/user-attachments/assets/e5cd2804-2a56-46bd-9328-16027e9fb161)



