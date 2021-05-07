### FITs pipeline - June 2021
* Processing raw TM to LB, L0, L1 fits files (L1 to L2 IDL for now)
* Packages: STIXcore
* Inputs: raw TM, spice kernels, SOC data, IDB

### Basic science (count-rate) - July 2021
* Search, download and plot count-rate data for all products (expected inputs are L1/L2 fits) 
* Combine data from requests and transform data from one product to another e.g. compressed pixel data to visibly or spectrogram
* Slice and combine time/energy bins
* Apply energy offsets and per detector energy channels corrections
* Packages: stixpy
* Inputs: ELUTS, Energy offsets, FITs files


### Basic science (photon) - August 2021
* Convert count-rate to incident photon rates
* Build spectrometer response matrix, detector response matrix, detector model (based on IDL code)
* Packeges:
   * rontogen? possible extend need to add versioned xcom data + detector model
   * STIXcore - build per-detector SRM 
   * stixpy - use per-doctor SRM to convert count to photons
* Inputs: 

### Basic Imaging - December 2021
* Apply phase correction to  
* Packages:
  * stixpy - main interface will use STIXcore and xrayvsion
  * STIXcore - non-visibility based imaging
  * xrayvision - visibility imaging
* Inputs: 

### Spectral Fitting - December 2021
* Fit observer x-ray spectrum to solar models
* Packages:
  * stixpy
  * sunxspex
  * STIXcore
  * roentgen
* 