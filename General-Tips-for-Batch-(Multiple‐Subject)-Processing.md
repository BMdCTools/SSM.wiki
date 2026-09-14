Before starting here, we recommend that you read the instructions for single-subject analysis of your modality of interest:

* [Gray Matter Modality](https://github.com/BMdCTools/SSM/wiki/Gray-Matter-Modality)
* [White Matter Modality Modality](https://github.com/BMdCTools/SSM/wiki/White-Matter-Modality)
* [Focal Cortical Dysplasia Modality](https://github.com/BMdCTools/SSM/wiki/Focal-Cortical-Dysplasia-Modality)

Although S²M is designed to provide individual results and reports, it also supports batch processing, allowing multiple input data to be loaded and analyzed at the same time.
Again, the results will remain individual, but loading multiple images at once enables additional options and preprocessing possibilities.

**As an example, we will use the most complex case possible: the FCD Modality, including FLAIR images and a personalized harmonization procedure.**

Images from the same center, scanner, and protocol from 89 subjects will be included:

<p align="center">
<img width="700" height="800" alt="image" src="https://github.com/user-attachments/assets/468475cd-a0b0-40ae-a088-5d667e982962" />
</p>

Besides the T1-WI, FLAIR images from the same subjects, **following the same alphabetical order**, were also included:

<p align="center">
<img width="700" height="180" alt="image" src="https://github.com/user-attachments/assets/55df9e4c-3c20-4992-abfc-a6b9e89d73ee" />
</p>

**Harmonization**: 

For this sample, T1-WI and FLAIR images from 89 subjects were loaded. This sample comprises healthy controls and patients with epilepsy undergoing investigations for FCD. Note that focal cortical dysplasia lesions are extremely heterogeneous and idiosyncratic. Their patterns vary in contrast, shape, size, and location, so there is no consistent overlap of lesions across subjects. 

And what does this mean, or WHY we saying all this?

The harmonization procedure minimizes batch differences, and this is genuinely what we want. However, if your loaded sample contains a pathological feature that is consistently present across subjects, the harmonization procedure may suppress this pattern as if it were a batch-related bias, similar to what it would do with scanner-, coil-, or protocol-specific signatures.
For FCD, as mentioned, the patterns are expected to vary considerably among subjects. However, even in these cases, the best practice for batch harmonization is to include healthy controls, either within the same batch or during a separate preprocessing run.

This example sample have images from 54 healthy controls subjects and from 35 patients. Our idea is to perform the harmonization to the whole sample but estimating only based on the loaded CONTROLS subjects. 

1. Click on the **"Harmonize with the S²M ref. dataset"** checkbox

<p align="center">
<img width="700" height="190" alt="image" src="https://github.com/user-attachments/assets/b55e2e9a-857f-4c80-8dae-d373b99e2ac7" />
</p>

2. Among the available options, this time we will select **"Estimate using loaded cases"**.

This option will estimate the harmonization parameters and then apply the correction to all images.

<p align="center">
<img width="700" height="450" alt="image" src="https://github.com/user-attachments/assets/d6cc0e10-81ad-4ba5-b2b1-31946ecdb8dc" />
</p>

3. After clicking **"Estimate using loaded cases"**, a question dialog will pop up asking, basically, whether you want to consider your entire sample (controls and patients) for harmonization **ESTIMATION**. In other words, whether you want to consider your entire loaded sample as reference subjects for harmonization.

<p align="center">
<img width="700" height="290" alt="image" src="https://github.com/user-attachments/assets/c8085432-be34-4a71-8a20-c0a066fd4c36" />
</p>

By clicking "Yes", S²M will estimate the harmonization parameters from the entire sample and apply the correction to the whole sample.

By clicking "No" (which will be our choice here), the tool will ask you to provide a tabulated file (.xls, .xlsx, .txt, or .csv) containing a binary column vector indicating which subjects should be considered for harmonization estimation (1) and which should be excluded from the estimation and only corrected afterward (0):

<p align="center">
<img width="887" height="499" alt="image" src="https://github.com/user-attachments/assets/a2a86801-8382-42ce-9484-048f1e8b34a3" />
</p>

A file like this should be loaded:

<p align="center">
<img width="300" height="500" alt="image" src="https://github.com/user-attachments/assets/a520ee33-7743-4419-88d4-946a0af83985" />
</p>

And you can check if S²M interpreted all correctly:

<p align="center">
<img width="700" height="450" alt="image" src="https://github.com/user-attachments/assets/dff162b7-4795-4034-93de-ed37080cb6ed" />
</p>

Click on **"Save and Close"** button.

Using calming green text, S²M will reinforce your good decisions in the main GUI:

<p align="center">
<img width="700" height="186" alt="image" src="https://github.com/user-attachments/assets/126c3613-22b3-4e92-8cfa-dcb049c3cb77" />
</p>

Besides defining age and sex through the GUI, for multiple loaded cases, age and sex must be defined by loading specific files:

**For age**: a tabulated file (.xls, .xlsx, .txt, or .csv) containing a column vector with the age of each subject, in the same order as the loaded images. You can use the "Check Subject Order..." button in the same panel to double-check this order.

**For sex**: a tabulated file (.xls, .xlsx, .txt, or .csv) containing a binary column vector, with:
* 0 for female
* 1 for male

You can use the "Check Subject Order..." button in the same panel to double-check this order.

<p align="center">
<img width="767" height="117" alt="image" src="https://github.com/user-attachments/assets/fdfdf76d-45ec-47a7-abd4-db6c91c614ba" />
</p>

The next major difference when processing in batch is the enabling of the "Individualized Settings Panel". This panel was designed to enable the automatic selection of a case-centered Reference Dataset. If you decide to use this feature, instead of defining a fixed interval of minimum and maximum ages or a fixed sex criterion for the Reference Dataset used, you will define a relative age range, e.g., ±10 years, and specify whether only Reference Dataset controls of the same sex should be included or whether both sexes should be included.
The algorithm will automatically and dynamically create individualized Reference Datasets based on the defined age range and sex criteria, using the loaded Age and Sex lists.

<p align="center">
<img width="700" height="95" alt="image" src="https://github.com/user-attachments/assets/f6e36fc9-e28e-461c-85ce-4429fc517a46" />
</p>

You can note the subpanel **"Ref. dataset: gap-filling option"**. Here a brief explanation of what it means:

