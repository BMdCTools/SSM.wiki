For the FCD modality, a folder containing the following tags will be created:

* FCD: for Focal Cortical Dysplasia
* Morph: for Morphometry
* SK8: for the smoothing kernel size (in this case, 8 means 8 × 8 × 8 mm³ FWHM)
* FLA: for a FLAIR image included (optional)
* Harm: for harmonization performed (optional)
* 2601011200: for the study start date/time [YYMMDDHHmm] (in this example, January 1, 2026, at 12:00)

<p align="center">
<img width="856" height="380" alt="image" src="https://github.com/user-attachments/assets/718391d0-131f-4f4e-b024-929261759a00" />
</p>

Inside the example folder "FCD_Morph-SK8-Fla-Harm_2606091100":

* A text file containing some test information, such as statistical thresholds, Reference Dataset choices, etc.: Demographic_Description_FR_18y-64y.txt
* A report files containing testing information, statistical thresholds, slice-view images, and anatomical descriptions of the results in HTML and PDF format: FinalReport.
* A text file containing a raw anatomical description of the thresholded results: sub-00001_acq-iso08_T1w_AAL_FCD_map_Zsc3.7_ClustSz25vx_s8.txt
* Native/subject-space UNthresholded FCD interactional map in compressed NIfTI format: Native_sub-00001_acq-iso08_T1w_Interactional_Zmap_s8.nii.gz
* Native/subject-space THresholded FCD map with suggestive FCD regions in compressed NIfTI format: Native_sub-00001_acq-iso08_T1w_FCD_map_Zsc3.7_ClustSz25vx_s8.nii.gz. Note that the filename explicitly contains the statistical threshold (Zsc3.7), extent threshold (ClustSz25vx), and smoothing kernel size (s8).
* Normalized (MNI-152) UNthresholded FCD interactional map in compressed NIfTI format: sub-00001_acq-iso08_T1w_Interactional_Zmap_s8.nii.gz
* Normalized (MNI-152) THresholded FCD map with suggestive FCD regions in compressed NIfTI format: sub-00001_acq-iso08_T1w_FCD_map_Zsc3.7_ClustSz25vx_s8.nii.gz. Note that the filename explicitly contains the statistical threshold (Zsc3.7), extent threshold (ClustSz25vx), and smoothing kernel size (s8).
* Slice-view PNG images for the THresholded and UNthresholded maps.


<p align="center">
<img width="477" height="358" alt="image" src="https://github.com/user-attachments/assets/988f2e3e-0f0d-449e-8d2b-20db9b401bc8" />
</p>

The normalized maps can be overlaid on the resulting "wm" image inside the "mri" folder using, for example, [MRIcroGL software](https://github.com/rordenlab/MRIcroGL):

<p align="center">
<img width="914" height="613" alt="image" src="https://github.com/user-attachments/assets/97223fd9-a144-4eb5-afd8-8a2622fdfe7a" />
</p>

The Native/subject-space maps can also be overlaid on the original input T1WI also using [MRIcroGL software](https://github.com/rordenlab/MRIcroGL):

<p align="center">
<img width="840" height="701" alt="image" src="https://github.com/user-attachments/assets/591e0212-8e7b-4ea8-b892-2fef9da65c0c" />
</p>