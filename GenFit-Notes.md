## Track Fitting
### Track Charge
- Discussion over the course of few FWD upgrade meeting
- Issue with charge bias in fits, and notice of always charge = -1 in zero field
- Suggestion to look at q/p but the result showed a single sided (cut at zero) distribution
- On Feb 9, 2024 (prompted by meeting) I decided to investigate the GenFit code (and read the thesis from main developer):
  * GenFit "TrackReps" are meant to provide fits for various particle's (masses) for energy loss calculations in the Kalman filter
  * However, GenFit fitting (when run correctly) attempts a fit on all available TrackReps and swaps the PDG sign (charge) automatically if the q/p parameter may cross zero. 
  * BUT - GenFit gets very confused when you have two TrackReps of the same PDG (with opposite signs) and bails out never changing the sign.
  * Solution is to provide only one TrackRep (of each particle type, i.e. mass) and let it actually fit to q/p as it should

100 events (5 mu+ and 5 mu- per event)
Code configured to use a single track rep:

```c++
// create the track representations
auto trackRepNeg = new genfit::RKTrackRep(mPdgMuon);
        
// Create the track
mFitTrack = new genfit::Track(trackRepNeg, seedPos, seedMom);
```

and to use the primary fit entry point (it handles multiple track reps and consistency checks for you)
```c++
// OLD: mFitter->processTrackWithRep(&fitTrack, trackRepNeg);
mFitter->processTrack(&fitTrack);
```

This yields a q/p distribution that smoothly cross 0.
![Screenshot 2024-02-09 at 1 25 02 PM](https://github.com/jdbrice/star-sw-1/assets/6765220/cbff768a-b3c0-469f-b95e-0eea1b29c704)

The charge matrix shows that both positive and negative tracks can be fit with the single track rep - charge is being fit (q/p)

![Screenshot 2024-02-09 at 1 24 54 PM](https://github.com/jdbrice/star-sw-1/assets/6765220/881bb196-331a-4e78-bfa8-aae77736ef44)


