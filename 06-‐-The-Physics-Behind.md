This section describes the core physical principles behind ABRAM implementation. Users interested in more details can read the complete methodology in:
> Pizzetti, A., Panicucci, P., Capolupo, F., & Topputo, F. (2026). Development and validation of a physically based rendering methodology for celestial bodies. Acta Astronautica. https://doi.org/10.1016/j.actaastro.2026.03.003.

# Methodology
The methodology is based on the integration of radiometry equations across surface sectors (i.e. quadrangles) of a discretized sphere according to the provided Bidirectional Reflectance Distribution Function (BRDF), whose local parameters are interpolated from texture maps. The integration process results in a 3D point cloud of points that is then projected to the image frame and converted to a quantized image through direct gridding.

<img width="700" height="446" alt="flowchart" src="https://github.com/user-attachments/assets/ba387a90-2066-404d-8936-bcdbc08010d3" />

Several BRDFs are implemented and the user can mix them to find the most realistic model depending on the body considered. 

<img width="700" height="446" alt="flowchart" src="https://github.com/user-attachments/assets/5affe851-186d-4cd4-b9d6-60eaf67562ba" />

Texture maps are used to increase the fidelity of the rendering as the exact local albedo, radius and orientation of the quadrangle can be used. Examples of renderings using only albedo (left), albedo + displacement (middle) and albedo + displacement + normal (right) maps are shown in the following: 

![temp](https://github.com/user-attachments/assets/20ef4518-5e67-48cf-a2be-605e1f6d0abc)

# Validation


## Moon from SMART-1
ABRAM has been validated against real space images acquired by the AMIE camera on-board of the SMART-1 mission. Examples of real images (above) versus their rendering (bottom) at the same exposure time are depicted in the following pictures: 

![validation_amie_corr_tiled_horz](https://github.com/user-attachments/assets/5416e9f9-cfd0-48ac-bf6f-f3465ed26f1e)
![validation_amie_ideal_tiled_horz](https://github.com/user-attachments/assets/c73be108-327f-4f7f-94c0-2bc640a23349)

## Moon from ground
ABRAM has been validated against real images of the Moon acquired on-ground by a COTS camera. Examples of comparison with a 50mm lens of real image (left) versus the rendering (right) are:

<img width="400" height="300" alt="imgFLIR_20231222212953_115_zoom" src="https://github.com/user-attachments/assets/f89f5a77-4dc8-452e-b586-38095098222e" />
<img width="400" height="300" alt="imgFLIR_20231222212953_115_ABRAM_zoom" src="https://github.com/user-attachments/assets/7d6f071c-c3e2-4780-a322-f7d0ab20db8f" />

## Vesta from DAWN
ABRAM has been validated against real images of the Vesta asteroid acquired by the FC camera on-board of the Dawn mission. Examples of super-imposition of the rendering (white box) over the real images from the approach are shown in the following video: 

https://github.com/user-attachments/assets/c7f7648c-5f07-40b6-b49a-37b647841402

