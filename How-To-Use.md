# General Architecture
The tool architecture is object-oriented and is based on a render object that is used as rendering agent and main container of data for each rendering session. The user interfaces with the rendering agent by modifying its properties and calling the rendering method to generate a new rendering.

# Configuration Files
A single YML file is used as main configuration file. The YML file is read by the rendering agent at runtime, which carry out all the required loading and pre-processing activities. The YML file contains information on the scene, the geometry, the user settings, and the pointers to external data such as texture maps. 

# User Interface
Provide the filepath to the yml file to the _abram.render_ constructor method to initialize the rendering agent rend and generate the first image:

`rend = abram.render('YOUR_FILE.YML')`

To generate new renderings, the rend properties can be modified with the desired parameters (for instance, new pose or new camera properties), then the rendering method is called to generate a new rendering: 

`rend = rend.rendering()`

By using the rendering agent object, most of the pre-processing activities can be skipped and this enables lower computational times. 

# Texture Maps

# Tutorial Scripts
## Ex
The repository also includes some tutorials to help users become familiar with the toolbox:
- moon_trajectory: generate a dataset of Moon images along a trajectory defined in ECI or IAU Body-fixed frame
- hyperspectral_texture: how to embed an high-resolution hyperspectral albedo texture tile in the rendering workflow