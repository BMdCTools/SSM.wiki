Instead of using a single maximum voxel, this approach identifies the maximum median statistical value within a spatially constrained blob for each permutation. This reduces the influence of isolated statistical extremes potentially arising from noise, residual artifacts, or boundary effects, while emphasizing spatially sustained effects.
The blob radius is defined as half of the FWHM of the smoothing kernel. Considering:

<p align="center">
<img width="250" height="100" alt="image" src="https://github.com/user-attachments/assets/aa3cd54e-9ec3-4850-b92e-4903463c8f04" />
</p>

where ($\sigma$) is the Gaussian kernel standard deviation. And also considering (After some basic but magical arithmetic...):

<p align="center">
<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/3ca68a61-2cb2-4e5b-84e0-ce4ba1f28db0" />
</p>

where (d) is the distance between voxels, for Gaussian smoothing, the spatial dependence induced between smoothed values can be approximated by:

<p align="center">
<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/263c3330-dea7-4534-ade8-e2b89874dc52" />
</p>

So, the induced correlation is approximately ($\rho$ = 0.707), indicating approximately 70.7% spatial correlation.

<p align="center">
<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/8c377501-cb23-4d3c-ae55-d7fbe1c4253a" />
</p>

Thus, defining the blob radius as half the smoothing-kernel FWHM provides a local neighborhood within which substantial smoothing-induced spatial dependence is expected.