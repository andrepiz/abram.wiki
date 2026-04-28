The repository includes some tutorials to help users become familiar with the toolbox.
# Simulate flight images

- [call_artemis_flyby.m](https://github.com/andrepiz/abram/blob/main/test/tutorial/artemis_flyby/call_artemis_flyby.m). Replicate an image from the Artemis I mission (2022). 

<img width="324" height="256" alt="art001e000403" src="https://github.com/user-attachments/assets/7f87fc8a-ee18-4846-aedf-a09c6df5e723" />
<img width="324" height="256" alt="art001e000403_ABRAM" src="https://github.com/user-attachments/assets/b0db5ea9-7664-4c6c-b898-afacc4e33e7c" />

- [call_phobos.m](https://github.com/andrepiz/abram/blob/main/test/tutorial/phobos/call_phobos.m). Replicate a composite of the Phobos moon obtained from Viking images.

<img width="294" height="329" alt="Phobos-viking1" src="https://github.com/user-attachments/assets/7d6cd446-d273-4356-b998-4750b03001f0" /><img width="294" height="329" alt="phobos_v1" src="https://github.com/user-attachments/assets/daad7fd4-f3bb-4c2b-a974-38d2f01a52d5" />

# Generating datasets

- [call_moon_trajectory_eci.m](https://github.com/andrepiz/abram/blob/main/test/tutorial/moon_trajectory/call_moon_trajectory_eci.m): generate a dataset of Moon images along a trajectory defined in ECI.
- [call_moon_trajectory_iau.m](https://github.com/andrepiz/abram/blob/main/test/tutorial/moon_trajectory/call_moon_trajectory_iau.m): generate a dataset of Moon images along a trajectory defined in IAU Moon body-fixed. 
- [call_bennu.m](https://github.com/andrepiz/abram/blob/main/test/tutorial/bennu/call_bennu.m). Generate a dataset of the asteroid Bennu while it rotates. 

<img width="400" height="400" src="https://github.com/user-attachments/assets/f4071f73-8cf1-42f7-b4b1-048820f82f99"/>

- [call_moon_landing.m](https://github.com/andrepiz/abram/blob/main/test/tutorial/moon_landing/call_moon_landing.m): generate a landing sequence on a region of the Moon:

<img width="711" height="400" src="https://github.com/user-attachments/assets/048b90ce-df4c-4b80-ad86-f6385799e4d0"/>


# Apply camera noises
- [call_noise.m](https://github.com/andrepiz/abram/blob/main/test/tutorial/noise/call_noise.m): apply different noises to an image of the Moon.

<img width="300" height="300" alt="noise0000004" src="https://github.com/user-attachments/assets/4da2c21c-59d2-4991-86ae-84d7eb78f016" />
<img width="300" height="300" alt="noise0000003" src="https://github.com/user-attachments/assets/a1f7883f-60e4-42db-8980-4a81ac213e21" />


# Apply chromatic aberrations

- [call_chromatic_aberration.m](https://github.com/andrepiz/abram/blob/main/test/tutorial/chromatic_aberration/call_chromatic_aberration.m). Analyze the camera chromatic aberrations and assess their effect on the image quality.

<img width="200" height="200" alt="chromatic_aberration_lateral" src="https://github.com/user-attachments/assets/81e5fc27-3a14-4872-a4a9-a37366c4cf37" />
<img width="200" height="200" alt="chromatic_aberration_lateral_v1" src="https://github.com/user-attachments/assets/a59f4e77-fb29-4217-aee9-3ff04814174a" />
<img width="200" height="200" alt="chromatic_aberration_longitudinal" src="https://github.com/user-attachments/assets/722c8410-4553-465f-adf7-2fbe67b5608c" />
<img width="200" height="200" alt="chromatic_aberration_longitudinal_far" src="https://github.com/user-attachments/assets/bdc18530-9e7b-4ca7-95dc-4d666511b861" />

# Hyperspectral albedo maps
- [call_hyperspectral_texture.m](https://github.com/andrepiz/abram/blob/main/test/tutorial/hyperspectral_texture/call_hyperspectral_texture.m): embed an high-resolution hyperspectral albedo texture tile in the rendering workflow.

<img width="300" height="300" alt="moon_tile_lroc_color_poles_monochromatic" src="https://github.com/user-attachments/assets/fce3396e-677e-41df-95b7-edf74a6056f3" />