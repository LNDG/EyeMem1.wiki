## 1. Data Preparation
* Anatomical Image: /EYEMEM###_t1.nii.gz
* Functional Images: /EYEMEM###/mri/<condition> EYEMEM###_<condition>.nii.gz
* Preprocessing Images: /EYEMEM###/preproc2/<condition>/EYEMEM###_<condition>.nii.gz 
* Configuration Script: preproc2_config.sh 

> Important: When reviewing the IC's it was noticed that several participants had large spikes in the beginning of the timecourse, which led us to consider deleting volumes. We chose to delete the first 4 volumes for resting state images and the first 12 volumes for task  images. 

## 2. BET
Brain extraction is done using ANTs (antsBrainExtraction)
* Script: A_preproc2_BET_ANTs.sh
* Input: EYEMEM###/mri/t1/EYEMEM###_t1.nii.gz
* Output: EYEMEM###/mri/t1/EYEMEM###_t1_brain.nii.gz
#### Parameters
     ImageDimension: 3
     AnatImage: /EYEMEM###_t1.nii.gz
     TemplateImage: /ANTS/MICCAI2012-Multi-Atlas-Challenge-Data/T_template0.nii.gz
     ProbabilityImage: T_template0_BrainCerebellumProbabilityMask.nii.gz
     RegistrationMask: T_template0_BrainCerebellumRegistrationMask.nii.gz
     KeepTemporaryFiles: 0

## 3. Prepare Fieldmap


    
## 3. FEAT 
* Script: 02_preproc2_FEAT.sh 
* Input: /EYEMEM###/mri/<condition>/EYEMEM###_<condition>.nii.gz 
* Output: EYEMEM###/preproc2/<condition>/FEAT.feat 

#### Parameters:
     TR: 1.0 
     Volumes: Resting State: 600; Test Conditions: 474
     Deleted Volumes: 12 (task) or 4 (rest)
     Smoothing: 7
     Bandpass: OFF
     BET Input: YES
     MNI registration: 3mm 
    
## 4. Detrend and Highpasss Filter
Script: 03_preproc2_detrend_highpass_call.sh
### 4.1 Detrending
* Input: ./FEAT.feat/filtered_func_data.nii.gz
* Output: ./EYEMEM###_<condition>_feat_detrended.nii.gz
#### Parameters
     Polynomical Order:3 
### 4.2 Highpass Filter
* Input:  ./EYEMEM###_<condition>_feat_detrended.nii.gz
* Output: ./EYEMEM###_<condition>_feat_detrended_highpassed.nii.gz 
#### Parameters
    TR: 1.0
    LowCutoff: 0.01
    No High Cut Off
    Filter Order: 8 
    
## 5. ICA 
* Script: 04_preproc2_ICA.sh   
* Input: ./EYEMEM###_<condition>_feat_detrended_highpassed.nii.gz 
* Output: ./FEAT.feat/filtered_func_data.ica 
#### Parameters
    Dimest: mdl 
    Bgthreshold: 3 
    Report: ./FEAT.feat/filtered_func_data.ica/report.html 
    TR: 1.0 
    Mmthresh: 0.5 
    Background: ./anat2func.nii.gz 
