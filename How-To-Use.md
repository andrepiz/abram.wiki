# General Architecture


# User Interface

a single configuration file in YAML format is enough to generate a rendering. Provide the filepath of the yml file to the _abram.render_ constructor method in MATLAB:

`rend = abram.render('YOUR_FILE.YML')`

And a first image will be rendered. 
To generate new renderings, you can first modify the render properties with the desired parameters (for instance, new pose or new camera properties), then call: 

`rend = rend.rendering()`

In this way most of the pre-processing activities will be skipped to lower computational time. Examples of a multi-rendering call are provided in the script _call_multi()_.

> blabla

# Tutorial Scripts

The repository also includes some tutorials to help users become familiar with the toolbox:
- moon_trajectory: generate a dataset of Moon images along a trajectory defined in ECI or IAU Body-fixed frame
- hyperspectral_texture: how to embed an high-resolution hyperspectral albedo texture tile in the rendering workflow