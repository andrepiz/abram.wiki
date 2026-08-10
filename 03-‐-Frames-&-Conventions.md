## Conventions
* The image of a camera is defined as what an observer would see if co-located with the camera (i.e., no flipped/mirrored axes, no axes rotations), and it corresponds to the image projected onto the “virtual image plane” [1]. The origin of image axes is defined such that the centre of the first pixel (top left pixel in the image) has coordinates (U = 1, V = 1).

* The principal point is at coordinates U = (res_x + 1)/2 and V = (res_y + 1)/2 [1]. An object of 1-pixel size located along the boresight of a camera will be projected to this point and will illuminate homogenously the 4 surrounding pixels, namely the rows from res_y/2 to res_y/2 + 1 and the columns from res_x/2 to res_x/2 + 1.

<img width="398" height="300" alt="image" src="https://github.com/user-attachments/assets/5428845a-1a95-4ca4-b50f-7f27218d7a75" />
<img width="376" height="300" alt="image" src="https://github.com/user-attachments/assets/69f746bb-d3ed-40b9-a864-bf1afde5af5f" />

* Quaternions follows the scalar-first rule [1].

* Texture maps are only supported in equirectangular projection with the (0,0) longitude and latitude point at the pixel center of the maps. Longitudes increase from left to right and latitudes decrease from up to bottom. 

<img width="382" height="423" alt="image" src="https://github.com/user-attachments/assets/b40bccb3-581c-45ce-9f69-78567631b75d" />


_[1] IMAGES DATASETS METADATA STANDARD. European Space Agency. v1.0. 09/11/2023._

## Frames
The following frames are used in ABRAM:

- **Body-Fixed Frame (IAU or B)**. This frame has the origin at the center of the target body. The X axis passes through the equator, whereas the Z axis points to the north pole and the Y axis completes the frame. This frame is where texture maps of the bodies are defined: the point at zero longitude and latitude coordinates is the intersection of X with the equator. 
- **Local Frame (O)**. This is a local frame placed on a generic point of the body surface, whose Z axis is aligned with the local normal, X points the local south direction and Y completes the frame.
- **Camera-Sun Frame (CSF)**. This frame is centered on the target body, with the X axis aligned with the Sun direction and the Z axis perpendicular to the plane identified by the Sun and camera directions. The Y axis completes the right-handed frame. 
- **Camera Frame (CAM)**. The origin of this frame is at the camera location. The Z axis is aligned with the camera boresight, while X and Y axes define the horizontal and vertical coordinates pointing respectively to the right and downward with respect to the pixel array.
- **Ideal Camera Frame (CAMI)**. This is the ideal orientation of the camera, with the boresight pointing nadir (aligned with the vector linking camera position with body center) and with the Y axis pointing parallel (and opposite) to the CSF' Z axis.

![frames_pages-to-jpg-0001](https://github.com/user-attachments/assets/40b41089-ab0e-43b2-8887-18beb43fdec0)

The body orientation is input by the user as a vector of Euler angles (roll, pitch, yaw) expressing the rotation of the CSF frame with respect to the body-fixed IAU frame, i.e. `rpy_CSF2IAU`. The camera orientation is input by the user as a vector of Euler angles (roll, pitch, yaw) expressing the off-pointing of the ideal orientation (CAMI) with respect to the real one (CAM), i.e. `rpy_CAMI2CAM`.

The utility function `iau2abram` can be used to retrieve the set of ABRAM inputs from the location of the Sun and the pose of the camera expressed in the standard body-centered IAU frame: 

     [phase_angle, d_body2cam, d_body2star, rpy_CSF2IAU, rpy_CAMI2CAM] = iau2abram(pos_body2star_IAU, pos_body2cam_IAU, q_IAU2CAM, flag_debug)
 
Use `flag_debug` to visualize the frames and check for errors.

## Hapke Formulation

In the current implementation, ABRAM uses the latest Hapke 2008 model with 9 free parameters. You can obtain old Hapke models by switching off some effects, modifying the parameters accordingly.

- `w` [0 1]: Single-Scattering Albedo (SSA) at grain level.
- `b_HG, c_CG` [0 1]: parameters of the Henyey-Greenstein function. Input both for double-lobed single particle phase function, or set c_CG to 1 for single-term phase function. Set anisotropy parameter b_HG = 0 for isotropic scattering or b_HG = 1 for directional scattering.
- `B0_CBOE, h_CBOE`: amplitude and angular width of the coherent-backscattering opposition effect. Set B0_CBOE equal to 0 to not include this effect.
- `B0_SHOE, h_SHOE`: amplitude and angular width of the shadow-hiding opposition effect. Set B0_SHOE equal to 0 to not include this effect.
- `effective_roughness` [0, pi/2]: macroscopic roughness angle, i.e. the mean slope angle averaged on all scales
- `filling_factor` [0 1]: related to porosity, set to 0 to not include this effect.

After creating an ABRAM rend object, for a body with no albedo map, set the single-scattering albedo `w` in the field:

`rend.body.albedo = w`

And set the other 8 parameters in the field:

`rend.body.radiometry.parameters = [b_HG, c_HG, B0_CBOE, h_CBOE, B0_SHOE, h_SHOE, effective_roughness, filling_factor]`

For a body with albedo map, the value in rend.body.albedo is ignored and `w` is read from the albedo map itself. 

Finally, there is an experimental functionality that enables you to set the correct Hapke parameters depending on your camera spectrum, by imposing `rend.body.type = 'moon'`.

% References: 
%   [Hapke1981, Hapke1984, Hapke1986, Hapke2001, Hapke2008]. Theory of Reflectance and Emittance Spectroscopy.
%   [Sato2014]. Resolved Hapke parameter maps of the Moon.