# Distortions
Optical distortions (radial and decentering) can be obtained by modifying the field `rend.camera.distortion`. 
Optical distortions are modeled in ABRAM using a Brown distortion model with radiometric consistency, not just with a post-processing of the final image, rather modifying the actual ray paths. The energy carried by each point is distributed to a location displaced consistently with the distorted optical ray paths, and only in this way radiometry is conserved. The following image depicts all the possible distortions:

<img width="744" height="180" alt="image" src="https://github.com/user-attachments/assets/d98e9cb5-5482-4abf-a446-2d119be30476" />

# Multiple Lights
Multiple lights feature is used to simulate Earthshine or really any other planet shining over another. Considering the imaging of the Moon, the earthshine effect is appreciable only at very high phase angles (and long exposure times), given that the reflected radiance from earth is orders of magnitude lower than the emitted radiance from the Sun. The basic idea is to coadd the image of Earthshine to the original image of the Moon. the Earthshine image is generated setting the light position equal to the position of the Earth and to set the the light spectrum equal to the radiance reflected by Earth.

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/d19ab595-519f-4fcd-ac45-fe5794a9218a" />
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/5e005d5a-0b83-4516-8924-67c5eafb044d" />

# Smearing
The smearing model is used to simulate charge transfer for CCD detectors. This effect is typically only visible when modifying the image colorscale to a small domain as the DN noise level is similar to the background. Example for a 12 bit image (max DN = 4096): 

<img width="530" height="490" alt="image" src="https://github.com/user-attachments/assets/11d7c750-7216-4e4d-9f4a-5fce6abce3f9" />

# Blooming
The blooming model is used to simulate charge spilling due to over-saturation of the detector:

<img width="530" height="490" alt="image" src="https://github.com/user-attachments/assets/6f64e9ce-1ae9-4dfc-bc88-40b6a53f9351" />


# Aberrations
Aberrations can be used to simulate higher-harmonics optical effects, even if most of the times blur is the only effect you need:

<img width="716" height="400" alt="image" src="https://github.com/user-attachments/assets/d0d2d7a8-6c3a-4b4e-9f18-f2089b52dd73" />