# Installation

---
### The image generated is completely black

# User Interface
---

### The image generated is completely black


# Runtime
---

### The image generated is completely black
The object is not in the field of view or not enough light is detected by the camera. If a warning message appears during runtime on the command window stating "There are no illuminated points on the target. A black image will be rendered." the cause is the first one. Set the camera offpointing angles to zero with `rend.scene.rpy_CAMI2CAM = zeros(3,1);`. If the problem is the second one, first check if the object emits a signal by visualizing its electron count rate matrix with `figure(), imagesc(rend.ecr)`. If something is visible, it means the camera parameters must be corrected. Either increase the exposure time or the analog-to-digital gain. 


---

### The image generated is completely saturated
This is likely a problem of inconsistency between the full well capacity of the detector, the analog-to-digital gain of the camera and the saving depth of the image. For a full well capacity of X electrons, if the saving depth is of N bits, the ideal analog-to-digital gain is (2^N - 1)/X.

---
### The image is defocused

--
### The image is pixelated
There may be a problem with the low resolution of the texture map(s) you are providing. especially if you are pointing nadir. Check that the texture maps have the same resolution. Check that the ground sampling distance of the camera is at least the double of the map resolution in meters per pixel. For example, to check the displacement map resolution: `rend.gsd > 2 * rend.body.maps.displacement.res_lonlat * rend.body.Rbody`. 

---
### The shadows are discontinued on the surface
Increase the occlusion rays number in `rend.setting.sampling.occlusion_rays`.

---
### The shadows are too crisp
Consider using soft shadows by setting a number between 0 (no diffuse reflection) and 1 (complete diffuse reflection) in `rend.setting.integration.soft_shadows`. Consider switching off shadows caused by occlusions by setting `rend.setting.sampling.ignore_occluded` to false (note that shadows due to normals will still be preserved). 
