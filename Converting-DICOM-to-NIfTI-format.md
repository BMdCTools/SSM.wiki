Esiest and more reliable way to convert your DICOMfiles do NIfTI is using the Chris Rorden's [MRIcroGL](https://github.com/rordenlab/MRIcroGL).

Download the software and install. 

Lunch MRIcroGL:

<p align="center">
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/b79c824a-d70a-4992-aff6-577a4bfeac2c" />
</p>

Go to the "Import" menu, and "Convert DICOM to NIfTI":

<p align="center">
<img width="600" height="467" alt="image" src="https://github.com/user-attachments/assets/5dc74cf3-2ccf-47f1-9f3c-e2ca293ea627" />
</p>

The first step is to define the “Output filename” pattern.

This field has a detailed tooltip that is displayed when you place the mouse cursor over it. Basically, a series of codes can be used to define the final filename pattern of the converted images.

The NIfTI filename is particularly important because, unlike DICOM files, NIfTI files have limited support for storing metadata such as the patient name, scanner name, acquisition time, protocol name, and other acquisition-related information. After conversion, the filename should therefore contain all the information you need to identify and organize your images.

For example:

* %b = keeps the input DICOM filename
* %n = patient name
* %t = acquisition time
* %p = protocol name

A pattern such as %n_%t_%p would result in a filename such as:

Richard_Phillips_Feynman_19180511163913_T13D.nii

You can modify the other conversion options according to your needs. However, for use with S²M, you should generate a simple, uncompressed NIfTI file (.nii) without a BIDS sidecar file.

<p align="center">
<img width="686" height="548" alt="image" src="https://github.com/user-attachments/assets/f0aa7b13-11d1-4814-890f-b5798ddf9684" />
</p>

Open or drag and drop your DICOM files, and they will be automatically converted and saved in the same folder containing the original DICOM files.

**Important**: All converters in the MRIcro family **automatically** navigate through the current folder and all of its subfolders, **converting all DICOM files they find along the way**.

Therefore, make sure that the files you want to convert are stored in a separate folder with no subfolders inside. Otherwise, the converter may automatically process additional DICOM files that you did not intend to include.


