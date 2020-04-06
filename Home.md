# QC DX Normi13 Module

![digi13](https://user-images.githubusercontent.com/5629047/78531648-1cf19800-77e6-11ea-890a-0d27132febea.jpg)

## Summary
This module analyses CR and DR images a Normi13 phantom; RF and XA images could be used as well. It is a rewritten version of the CR_Pehamed_Wellhofer module. Analysis comprises XRay Edges, Bar Pattern, Cu steps, Low contrast, Uniformity. 

The results of the QC are strongly dependent on the acquisition protocol used.

## Status
Released.

## Dependencies
### Packages (apt/yum)

None

### Packages (pip)

* pillow
* numpy
* pydicom
* scipy
* matplotlib

## Acquisition protocol
Use a fixed acquisition protocol with a simple (linear) pixel scaling and no non-linear post processing. Typically use 81 kV and 120 cm SID for a table acquisition, and 125 kV and 200 cm SID for a wall stand. 

## Selector

### input data
The analysis module expects a dicom_series.

### config
Several config.json files for analysis at dicom_series level are provided. Most configs are for Philips machines. Generally each combination of tube and detector has its own config and its own selector.

The config describes 4 different actions for the module:

* **acqdatetime** Extracts the correct data/time for the analysed dicom file. Does not take any parameters.
* **header_series** Extracts several tags from the analysed dicom file, that can be used to validate if the correct acquisition protocol has been used. Needs the same pidmm and auto_suffix parameters as qc_series.
* **qc_series** The actual image analysis. The parameters for this action mostly define the details of the specific phantom used (e.g. type of bar pattern) and the distances between the detector and the phantom and between the detector and the tube (if they cannot be determined from the dicom header).
* **uniformity_series** The actual image analysis. The parameters for this action include the "sidmm" and "artefactborderpx".

### meta
<FIXME!>

### rules
Modality, SeriesDescription, PatientName, RemoteAET

## Analysis
<FIXME!>

## Results
<FIXME!>
