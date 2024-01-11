# Data Driven Alignment for the FWD Tracking System
The plan for the FWD Tracking System alignment is to use zero-field data collected during Runs 22 and 23 for the alignment. We have roughly 40 million events in the zero-field alignment data set. 

In the forward tracking software, we fit tracks using GenFit2 using the Kalman Filter method. These reconstructed tracks can then be refit with a General Broken Lines (GBL) track fit, where the track is described by the offsets of the hits at each plane. The GBL method allows us to describe an entire track trajectory with a singular set of parameters. The benefit of this GBL track fit is that we can use the Millepede II minimization program which can minimize track residuals by a simultaneous fit of local (track) and global (alignment) parameters. 

## List of presentations
[10/06/2023](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20231005_AlignmentUpdate.pdf)
* Brief update of status. Discusses hierarchical alignment.

[08/25/2023](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20230825_FwdAlignmentUpdates_20230825(1).pdf)
* General status updated. No plots, but attempted to allow all sTGC and FST parameters to be free. Did not work (no constraints on the values).

[08/18/2023](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20230818_ForwardAlignmentUpdate.pdf)
* First look at residuals from FST first tracking in data. These are local residuals and therefore, the azimuthal and r distributions will not make much sense for the FST.

[07/20/2023](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20230720_ForwardAlignmentUpdate.pdf)
* Status/plan. Merged code from local alignment code version to the most up to date.

[06/16/2023](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20230616_ForwardAlignmentUpdate.pdf)
* Changed local coordinate system definition.

[06/09/2023](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20230609_ForwardAlignmentUpdate.pdf)
* FTT pentagon alignment w/ and w/o varying parameters that rotate or shift the module in the z-direction. 

[05/26/2023](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20230526_sTGCAlignmentUpdate.pdf)
* Testing increased precision for sensitive portion of FTT GEANT geometry volume. No difference.

[05/19/2023](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20230519_sTGCAlignmentUpdate.pdf)
* Added an alignment TTree which keeps track of hit volume id and positions for MC, track, and reco. Showed some residuals for the FTT.

[04/28/2023](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20230428_sTGCAlignmentUpdate.pdf)
* Tested track sample size dependence of Millepede II alignment parameter errors.

[02/28/2023](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20230228_VaryingParametersAndPT.pdf)
* Static misalignment of FST with varied pT of tracks shows no significant pT dependence of alignment. Also looked at w/ and w/o B field and require all/at least 1 FST plane hit(s). 
* How recovered alignment parameters for an individual sensor change with respect to other variances in parameters.

[12/06/2022](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20221206_FwdAlignmentUpdate.pdf)
* Large update with residuals shown to the forward upgrade group.

[11/10/2022](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20221110_FwdAlignmentUpdate.pdf)
* Updated inner FST sensor alignment results.

[10/24/2023](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20221024_Gavin_WeeklyUpdate_20221024.pdf)
* Many distributions for FST hit/track residuals.

[10/18/2023](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20221018_Gavin_WeeklyUpdate_20221018.pdf)
* Many distributions for FST hit/track residuals. With Misalignments.

[09/27/2022](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20220927_F2FMeeting_FwdAlignmentUpdate.pdf)
* General discussion of how we approach the forward tracking system alignment with GenFit2 and Millepede II.

[09/21/2022](https://drupal.star.bnl.gov/STAR/system/files/userfiles/6551/20220921_FwdAlignmentUpdate.pdf)
* Look at single inner FST sensor alignment and residuals.  

## Closure tests
We ran some of the following closure tests for FTT first tracking. We now wish to repeat these tests for FST first tracking with a FTT refit. The FST first tracking method has been found to recover more good quality tracks from data and improved ECAL and HCAL matching as opposed to the FTT first tracking.

Tests to run with MC:
- Field OFF:
  - sTGC only shift - Shift a single pentagon module of the sTGC and test if we can recover the alignment parameters. 
  - FST sensor only shift - Shift a single silicon sensor of the FST and test if we can recover the alignment parameters.
  - FST module (wedge) only shift - Shift an entire FST module without shifting the individual sensors. This will show that we can recover a set of larger structure parameters without individual sensor shifts. This is known as hierarchical alignment.
  - FST module and sensor shifts - Shift both an entire FST module and the individual sensors.  
  - FST multiple shifts of modules and sensors - Shift multiple wedges and sensors and recover these parameters simultaneously.
  - FST half shift only - Shift entire half of FST and recover only shifts in the half, rather than many shifts in the smaller structures.
  - FST halves + modules shifts - Shift modules and halves simultaneously and recover parameters.
  - FST halves + modules + sensors shifts - Shift sensors, modules, and halves simultaneously and recover all parameters. 
  - sTGC + FST Shift - We will shift all sTGC parameters and FTT parameters and recover all parameters. 
- Field ON (same cases as above)
