**The first step is to install S²M, SPM25 and CAT by adding them to the MATLAB path library**

1 - Download [S²M](https://github.com/BMdCTools/SSM/archive/refs/heads/v1.1.zip)

2 - Download [SPM](https://github.com/spm/spm/releases/);

<p align="center">
<img width="1000" height="400" alt="Spm_Inst" src="https://github.com/user-attachments/assets/b799c27d-d648-4ceb-a04d-4f27fd731221" />
</p>

3 - Download [CAT](https://neuro-jena.github.io/cat/)

For this version of S²M, we recommend CAT Version [3347](https://dbm.neuro.uni-jena.de/cat12/?C=M;O=D) (CAT26.0.rc4)

<p align="center">    
<img width="1300" height="350" alt="Cat_Inst1" src="https://github.com/user-attachments/assets/33ccb286-f56d-4e8f-b566-c4e10cef6bed" />
</p>

<p align="center">    
<img width="633" height="240" alt="Cat_Inst2" src="https://github.com/user-attachments/assets/75babd7c-f0cc-4ce8-bea8-db3cbb6903d3" />
</p>

4 - Download [S²M Database files](https://forms.gle/iUoFJN22A2t2tHyeA)

This step is optional and is only necessary if you intend to use the provided S²M Standard Normative Database instead of creating your own database from your own control images.

Note that you can download different normative datasets for gray matter (GM) and white matter (WM), with smoothing kernels ranging from 4 × 4 × 4 mm³ to 12 × 12 × 12 mm³ FWHM.
The S²M Standard option requires a dataset smoothed with an 8 × 8 × 8 mm³ FWHM kernel. We recommend that new users start by downloading both the GM and WM datasets for this smoothing kernel.
The choice of smoothing kernel involves a trade-off between sensitivity and specificity. Lower smoothing levels preserve more spatial detail and may increase sensitivity to small focal alterations. However, they also tend to increase intersubject variability, which can result in more false-positive detections due to natural anatomical variability, noise, and subtle imaging artifacts. Conversely, higher smoothing levels reduce spatial variability and noise but may decrease sensitivity to small or spatially restricted abnormalities.

<p align="center">  
<img width="614" height="635" alt="image" src="https://github.com/user-attachments/assets/a9f291df-2588-44ec-9cea-22252ba40535" />
</p>

So far, you should have downloaded the S²M ZIP file, the SPM25 ZIP file, the CAT ZIP file, and, if applicable, a sample of the S²M Standard Database.
You should now have a folder containing the following files:

<p align="center">  
<img width="889" height="272" alt="image" src="https://github.com/user-attachments/assets/b5ad757a-6ccf-4ce3-a49f-d3d6f124bf74" />
</p>

5 - Unzip all files:

<p align="center">  
<img width="812" height="281" alt="image" src="https://github.com/user-attachments/assets/d368a684-ddcc-4aa3-9d92-a7cf7ddfacd4" />
</p>

6 - Now, add the CAT folder to the spm > toolbox folder:

<p align="center">  
<img width="675" height="688" alt="image" src="https://github.com/user-attachments/assets/2170f11d-f634-4b8c-b731-e34038434f49" />
</p>

7 - Now, add the CONTENT of ALL S²M Standard Database folders that you downloaded to the same SSM-1.1 > SSM_Enc_DB folder:

<p align="center">  
<img width="660" height="373" alt="image" src="https://github.com/user-attachments/assets/748b0a8f-babc-4187-83c0-0b761ef8210c" />
</p>

Don't worry if you are asked to replace or ignore some duplicate files.

8 – Finally, add both folders to the MATLAB Path:

<p align="center"> 
<img width="782" height="406" alt="image" src="https://github.com/user-attachments/assets/2aab2fac-f9f7-4ece-8832-b913b4af7183" />
</p>

And then,

<p align="center">
<img width="796" height="435" alt="image" src="https://github.com/user-attachments/assets/94ff9e38-4c3d-45c3-975a-171ac34969c2" />
</p>

Done, you are now able to [run S²M](https://github.com/BMdCTools/SSM/wiki/Running-S%C2%B2M-for-the-first-time)