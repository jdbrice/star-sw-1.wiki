## List of presentations
[08/25/2023] https://drupal.star.bnl.gov/STAR/system/files/Jpsi_ZeroField.pdf
* First look at using StFcsDiLeptonMaker to find J/psis in a small zero-field data sample with StEvent

--

## Dec 20, 2023
- sim/jpsi.C : can generate j/psi to ee or j/psi to mumu
- verification of truth J/psi (using giant track table, J/psi reco mass is perfect)
- verify J/psi reco in ideal sim: See figure below. Width is very wide even in ideal sim (using only tracking) - need to verify momentum resolution
- J/psi with realistic tracking - all tracks are charge=-1! No J/psi reconstructed... (The "realistic" tracking was using zero-B field, so tracks were not fit correctly)