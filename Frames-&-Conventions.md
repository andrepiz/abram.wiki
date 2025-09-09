## Conventions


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

