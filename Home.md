<img width="400" height="400" alt="logoABRAMcropped" src="https://github.com/user-attachments/assets/bd4daa9f-5964-4e02-a211-2859a2f019aa" />

# Overview

ABRAM is A physically-Based Rendering Application in Matlab for celestial objects such as planets, moons, and small bodies such as asteroids or space debris. ABRAM can be used for the generation of image datasets, for camera design and radiometry-related analysis, and for the usage of hardware-in-the-loop optical facilities. ABRAM has been geometrically and radiometrically validated against analytical models and ground truth images taken from ground and from space.

Some of its core functionalities are: 
* High-Quality Image (uint8, uint16, double) and depth map generation
* Multi-Spectral Renderings (monochromatic, panchromatic, RGB, etc...)
* Customizable Shaders (lambert, lommel-seeliger, area, specular, phong, hapke, etc...)
* High-Resolution Global or Tiled Texture Maps (albedo, displacement, normal, horizon)
* CPU-based with double-floating point precision
* 1-10 Hz rendering frame rates with the current MATLAB implementation

# Installation

Clone the repository and the linked submodules by running the following git commands:

`git clone https://github.com/andrepiz/abram`

`git submodule init`

`git submodule update`

Then, simply run the script _call()_ to generate your first rendering. If everything goes smooth, you should see an image of the Moon appear on the main installation folder. Otherwise, please refer to the [DEBUG](https://github.com/andrepiz/abram/wiki/DEBUG) section.

The [tutorial](https://github.com/andrepiz/abram/wiki/Tutorials) section is your starting point for learning how to use ABRAM in your workflow. 

# Dependencies
ABRAM has been developed and tested in MATLAB r2023b with the following packages installed:
- Image Processing Toolbox (required)
- Parallel Computing Toolbox (required only for multi-thread rendering)
- Statistics and Machine Learning Toolbox (required only for image noises)
  
# Rendering Examples
<p align="center">
  <img src="https://github.com/user-attachments/assets/9211622b-cfd4-4cae-a7a2-45427ed514c9" height="200" />
  <img src="https://github.com/user-attachments/assets/2331dccb-6b9b-4926-b54e-6c5d374c27fd" height="200" />
  <img src="https://github.com/user-attachments/assets/ab6fb2e6-84e3-4a5c-840e-25acaf31de39" height="200" />
  <img src="https://github.com/user-attachments/assets/2a4ac9df-9f75-4a3e-8aef-da8115591182" height="200" />
  <img src="https://github.com/user-attachments/assets/f3c50857-0731-4be8-b6cb-da49013f4e77" height="200" />
  <img src="https://github.com/user-attachments/assets/8e018275-5a4e-4f78-9a4c-ed0757ec9e67" height="200" />
  <img src="https://github.com/user-attachments/assets/3b9f1943-3c72-48f7-ae86-5f648fab29eb" height="200" />
  <img src="https://github.com/user-attachments/assets/5eba8dd5-4351-4833-9181-57678352ba61" height="200" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/22ebb7a9-32e4-49f9-992c-5c37f973b47a" height="400" />
  <img src="https://github.com/user-attachments/assets/8b6ca482-f38b-41ca-b07d-0f9907651cc0" height="400" />
</p>

# Repository Structure
* **+abram**. ABRAM Class tree.
  * +body. It contains core functionalities to perform discretization and sampling of the body.
  * +brdf. It contains the implementation of the BRDF functions.
  * +render. It contains core functionalities to perform integration and gridding of the point cloud.

* **code**. Functions and external libraries used by ABRAM.
  * functions. ABRAM-specific functions that may be called at runtime.
  * lib. External libraries used by ABRAM, such as [cvt](https://github.com/andrepiz/cvt/activity) or [yamlMatlab](https://github.com/ewiger/yamlmatlab).

* **postpro**. Post-processing scripts to ease the visualization of results.

* **inputs**. Texture maps and large input data files used to enhance the rendering.
  * maps/albedo. It stores the albedo texture maps of the different bodies.
  * maps/displacement. It stores the displacement texture maps of the different bodies.
  * maps/normal. It stores the normal texture maps of the different bodies.
  * maps/horizon. It stores the horizon texture maps of the different bodies.
  * maps/radiance. It stores the radiance texture maps of the different bodies.

* **test**. Tutorial, examples, and validation scripts.
  * application
  * tutorial
  * validation

# Data Availability
The maps are not stored on the repository, but they can be downloaded from different sources such as:
* [Astropedia](https://astrogeology.usgs.gov/search?target=&system=&p=1&accscope=&searchBar=)
* [Moon SLDEM2015](https://pgda.gsfc.nasa.gov/products/54)
* [NASA CGI Moon Kit](https://svs.gsfc.nasa.gov/4720)
* [LROC Moon Albedo Mosaic](https://data.lroc.im-ldi.com/lroc/view_rdr/WAC_HAPKE)

The maps used in the tutorial are also made available in a dedicated [Google Drive database](https://drive.google.com/drive/folders/1GPbMKoNG7YtSdgizZ4XQrh6nFkvtQ7YN?usp=drive_link) and in a [Zenodo dataset](https://zenodo.org/records/14936972)