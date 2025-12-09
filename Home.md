Welcome to the fwd-software wiki!

# Weekly meetings
When: Tuesday, 1pm EST

ZOOM connection:  
https://osu.zoom.us/j/92668696344?pwd=UVpzV2FmeU8ycGtaUzVtQ3FTNjJzdz09

Table of Content:
- [Accessing Code on RCF or locally](#accessing-up-to-date-code)
- [Productions and Locations on Disk](#productions-and-locations)
- [PicoDst Analysis examples](https://github.com/jdbrice/star-sw-1/wiki#accessing-up-to-date-code)


# Single Particle Efficiency (June 25, 2025) 

![efficiency_comparison_muon_minus](https://github.com/user-attachments/assets/5c7f457f-0d9f-4992-b502-aaad30884d68)
![efficiency_comparison_pion_plus](https://github.com/user-attachments/assets/88ad85e0-f1fa-48c3-bec5-b69909781e39)

# Single Particle Charge MisID rate
![charge_comparison_eta_muon_minus](https://github.com/user-attachments/assets/b6efd17c-8e90-4a35-9e6d-8792376017f7)
![charge_comparison_eta_pion_plus](https://github.com/user-attachments/assets/9975e279-4135-4eb4-88bf-62fbbbe0acc1)


# Accessing up-to-date code

As of Dec 2025: 
- All essential packages are available in StRoot (official star library)
- use `starver dev` or `starver SL25b`
- `SL25b` is the production library for the Run22 pp production 
- Up-to-date private codes (not yet in STAR StRoot) can be found on this repository (at https://github.com/jdbrice/star-sw-1 on the `dev` branch)

The `dev` branch has all of the new codes for FWD development:
```
git clone --no-checkout https://github.com/jdbrice/star-sw-1 star-sw-fwd
cd star-sw-fwd

git config core.sparseCheckout true
echo "StRoot/StFwd*" > .git/info/sparse-checkout
echo "StRoot/StFtt*" >> .git/info/sparse-checkout
echo "StRoot/StFst*" >> .git/info/sparse-checkout
echo "StRoot/StFcs*" >> .git/info/sparse-checkout
echo "StRoot/StMu*" >> .git/info/sparse-checkout
echo "StRoot/StEvent*" >> .git/info/sparse-checkout
echo "StRoot/StPico*" >> .git/info/sparse-checkout

git checkout dev
```

Note: The `main` branch is kept in sync with the star-bnl repo and therefore is essentially the same as `dev`.

# Environment on RCF / SDCC

The standard `dev` environment should work for all fwd macros:
```
starver dev
```
OR
```
starver SL25b
```

You can (and generally should) run in 64bit mode by executing this after the library version?:

```
setup 64b
```

# Running inside a container (using docker or e.g. apptainer)
First, install and configure docker.
Then run this from within the code directory (`star-sw-fwd`):
```
docker run --rm -ti -v `pwd`:/work/ --name fwd ghcr.io/star-bnl/star-sw:main-root5-gcc11
```

The first time this will pull and extract the `ghcr.io/star-bnl/star-sw:SL23f_0-root5-gcc11` image. If for some reason this image no longer works, you can find pre-built images at: https://github.com/star-bnl/star-sw/pkgs/container/star-sw
just update the tag (e.g. `main-root5-gcc11` above) with some recent tag from the webpage. 

inside the container:
```
cd /work/
export LD_LIBRARY_PATH=".sl79_gcc11/LIB:$LD_LIBRARY_PATH"
cons

root4star -b -q -l ...
```
Note: the `LD_LIBRARY_PATH` must be updated as above or the local code will not be seen by running scripts. If you use a different image, check the local build cache and update it (if different from `.sl79_gcc11` as above).
 

# Productions and locations
- DAQ files on disk: /gpfs01/star/pwg_tasks/FwdCalib/DAQ
- generically productions at: /gpfs01/star/pwg_tasks/FwdCalib/PROD

### Production of Run22 p+p (without fwd tracking) 
```
get_file_list.pl -delim / -keys path,filename -cond  production=P23if,trgsetupname=production_pp500_2022,filetype=daq_reco_mudst,storage=NFS -limit 100
```
Sample files:
```/star/data67/reco/production_pp500_2022/ReversedFullField/P23if/2021/356/22356022/st_fwd_22356022_raw_2500032.MuDst.root
/star/data61/reco/production_pp500_2022/ReversedFullField/P23if/2021/356/22356014/st_fwd_22356014_raw_6000032.MuDst.root
/star/data31/reco/production_pp500_2022/ReversedFullField/P23if/2021/356/22356011/st_fwd_22356011_raw_5000014.MuDst.root
/star/data53/reco/production_pp500_2022/ReversedFullField/P23if/2021/349/22349029/st_fwd_22349029_raw_7000001.MuDst.root
/star/data36/reco/production_pp500_2022/ReversedFullField/P23if/2021/354/22354057/st_fwd_22354057_raw_5500012.MuDst.root
```

### 2024 Production of st_fwd stream with no TPC and no tracking
 - Details
   + Production Tag: P24ia
   + Chain Options: "B2022a,BAna,ppOpt,trgd,ZDCvtx,fcs,fst,ftt,fstMuRawHit,-ITTF,-TpcIT,-iTpcIT,-tpx,-tpcx,-TpcHitMover,BEmcChkStat,-EventQA,-picoWrite"
   + All runs after and including 22359013
   + How to "get file list" of data on distributed disk 
```
get_file_list.pl -keys path,filename -cond 'trgsetupname=production_pp500_2022,filetype=daq_reco_mudst,production=P24ia,sname2=st_fwd' -distinct -delim '/' -limit 10
```


```
/star/data102/reco/production_pp500_2022/ReversedFullField/P24ia/2021/359/22359013/st_fwd_22359013_raw_1000039.MuDst.root
/star/data106/reco/production_pp500_2022/ReversedFullField/P24ia/2021/359/22359013/st_fwd_22359013_raw_1000040.MuDst.root
```
