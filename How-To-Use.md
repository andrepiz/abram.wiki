# General Architecture
The tool architecture is object-oriented and is based on a render object that is used as rendering agent and main container and manipulator of data for each rendering session. The input data is provided by the user with YML files. The user interfaces with the rendering agent by modifying its properties and calling the rendering method to generate a new rendering every time a property is modified.

To initialize the rendering agent, the render() method is called:

`rend = abram.render()`

The same method can also be called with the filepath of an input configuration file to generate the first rendering:

`rend = abram.render('YOUR_FILE.YML')`

To generate new renderings, the rend properties can be modified with the desired parameters (for instance, new pose or new camera properties), then the rendering method is called to generate a new rendering: 

`rend = rend.rendering()`

By using the rend object, most of the pre-processing activities can be skipped to reduce the computational times. 

# YML Configuration File
A single YML file is used as main configuration file. The YML file is read by the rendering agent at runtime, which carry out all the required loading and pre-processing activities. The YML file contains information on the scene, the geometry, the user settings, and the pointers to external data such as texture maps. 

## star

- **temperature**: Star's temperature in Kelvin (K).
    - Example: `5782.0`
- **radius**: Star's radius in meters (m).
    - Example: `6.95E8`

***

## body

- **radius**: Radius of the celestial body in meters (m).
    - Example: `1737400.0`
- **albedo**: The reflectance coefficient of the body, dimensionless.
    - Example: `0.12`
- **albedo_type**: Type of albedo used in computation.
    - Options: `'bond'`, `'geometric'`, `'normal'`
- **maps**: Collection of surface maps.
    - **albedo**: Albedo map with filename, depth (bit depth), and mean albedo.
        - Example: `{filename: moon/lroc_cgi/lroc_color_poles_2k.tif, depth: 8.0, mean: 0.12}`
    - **displacement**: Displacement map specifying filename, depth, and scale factor.
        - Example: `{filename: moon/ldem_4.tif, depth: 1, scale: 1000.0}`
    - **normal**: Normal map with filename, depth, and frame of reference.
        - Example: `{filename: moon/Moon_LRO_LOLA_NBM_Global_4ppd_pizzetti2025.tif, depth: 32.0, frame: body}`
    - **horizon**: Horizon map specifying filename and depth.
        - Example: `{filename: moon/Moon_LRO_LOLA_HM_Global_4ppd_pizzetti2025.tif, depth: 1}`
- **radiometry**: Defines the reflection model of the body's surface. Choose one among:
    - `lambert`: Lambertian reflection.
    - `oren`: Oren-Nayar reflection for rough surfaces; requires roughness parameter.
    - `specular`: Specular reflection for shiny surfaces; requires shininess.
    - `phong`: Phong reflection model blending Lambert and Specular; requires shininess, weight_lambert, and weight_specular.
    - `hapke`: Hapke reflection model suited for the Moon surface; requires parameters array `[b_HG, c_HG, B0_CBOE, h_CBOE, B0_SHOE, h_SHOE, roughness, filling_factor]`.

***

## camera

- **exposure_time**: Exposure duration in seconds.
- **focal_length**: Lens focal length in meters.
- **f_number**: F-stop number, dimensionless.
- **pixel_width**: Pixel size in meters.
- **resolution**: Array of two values representing horizontal and vertical resolution in pixels.
- **full_well_capacity**: Maximum charge capacity per pixel in electrons (e-).
- **gain_analog2digital**: Analog to digital conversion gain (DN/e-).
- **amplification**: Digital amplification in decibels (dB).
- **offset**: Image offset in digital number (DN).
- **quantum_efficiency**: Detector quantum efficiency characterized by:
    - `lambda_min`: array of wavelength band lower limits (meters).
    - `lambda_max`: array of wavelength band upper limits (meters).
    - `values`: efficiency values for each band (dimensionless).
    - `sampling`: `'piecewise'` or `'midpoint'` method for sampling.
- **transmittance**: Optical transmittance of the detector characterized by similar arrays and sampling methods as quantum_efficiency.
- **noise**: Noise characteristics:
    - **shot**: Shot noise flag and seed.
    - **prnu**: Photo-Response Non-Uniformity with flag, sigma (std. deviation), and seed.
    - **dark**: Dark current noise with flag, sigma, mean, and seed.
    - **readout**: Readout noise with flag, sigma, and seed.

***

## scene

- **distance_body2star**: Distance between body and star in meters.
- **distance_body2cam**: Distance between body and camera in meters.
- **phase_angle**: Phase angle in radians.
- **rollpitchyaw_cami2cam**: Attitude angles (roll, pitch, yaw) of Camera frame relative to Camera Ideal frame in radians; list format.
- **rollpitchyaw_csf2iau**: Attitude angles of Camera-target-Sun frame relative to International Astronomical Union frame in radians; list format.

***

## setting

- **general**
    - `parallelization`: Boolean flag for multithreading; `false` for single-thread.
    - Optionally specify workers: `{parallelization: true, workers: auto}`
- **discretization**
    - `method`: `'fixed'` or `'adaptive'`
    - `number_points` (if fixed): number of points.
    - `accuracy` (if adaptive): `'high'`, `'medium'`, `'low'` or numeric points per pixel.
- **sampling**
    - `method`: `'uniform'` or `'projecteduniform'`
- **integration**
    - `method`: `'integral'`, `'trapz'` (with `number_points`), or `'constant'`
- **gridding**
    - `method`: `'sum'` or `'weightedsum'`
    - If `weightedsum`, specify `algorithm`: `'area'`, `'diff'`, `'invsquared'`, or `'gaussian'`
- **reconstruction**
    - `granularity`: numeric or `'auto'`
    - `filter`: `'nearest'`, `'bilinear'`, `'bicubic'`, `'lanczos2'`, `'lanczos3'`, `'gaussian'`, `'osculatory'`
    - `antialiasing`: boolean flag for anti-aliasing
- **processing**
    - Flags for image post-processing effects: `distortion`, `diffraction`, `blooming`, `noise` (true/false)
- **saving**
    - `filename`: Output filename without extension.
    - `format`: File format such as `png`, `jpg`, etc.
    - `depth`: Bit depth for the saved image (e.g., 8, 16).


# Texture Maps

# Tutorial Scripts
## Ex
The repository also includes some tutorials to help users become familiar with the toolbox:
- moon_trajectory: generate a dataset of Moon images along a trajectory defined in ECI or IAU Body-fixed frame
- hyperspectral_texture: how to embed an high-resolution hyperspectral albedo texture tile in the rendering workflow