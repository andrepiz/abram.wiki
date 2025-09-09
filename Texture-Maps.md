## Albedo
Albedo maps can be downloaded from sources online when the map are made available by the scientific community. A list of good scientific sources to retrieve them are:
- https://astrogeology.usgs.gov/search
- https://data.lroc.im-ldi.com/lroc/view_rdr/WAC_HAPKE

Albedo maps can be monochromatic (same albedo value across the entire spectrum) or hyperspectral (different values for each channel). 

Examples of albedo maps: 

<img width="400" height="200" alt="chromatic_aberration_lateral" src="https://github.com/user-attachments/assets/7c196f38-7f83-46b8-b833-7c20d1b508a4" />
<img width="400" height="200" alt="chromatic_aberration_lateral" src="https://github.com/user-attachments/assets/79988773-d2d3-4fcb-b3c6-9a959ed51c29" />

ABRAM can process albedo maps in different formats (tiff, png, jpg...) and the user can provide some processing parameters to apply to the raw data map if needed. Some of these processing operations may be:
- mean
- domain
- shift
- gamma

## Displacement
Displacement maps are essential to model craters, cliffs, mountains and elevation changes across the surface of the body. A list of good scientific sources to retrieve them are:
- https://astrogeology.usgs.gov/search
These maps are usually provided in tiff format and they refer to changes in radius with respect to a reference sphere or ellipsoid. Make sure to use the same radii values in the ABRAM body model. Each map also comes with a scaling factor associated. Provide in the ABRAM inputs the correct scaling factor to convert to meters the displacement map data value. 

## Normal
Normal maps are rarely found online, and when they are, they are available in very low resolution. Normal maps can be generated from displacement maps using plane fitting or mean normals algorithms. Normal maps of different planets and moons of the solar system have been generated as a byproduct of ABRAM development and are available at the following [link](https://zenodo.org/records/14936972).

## Horizon

## Tiled Maps

## Hyperspectral Maps