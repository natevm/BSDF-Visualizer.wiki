PBRT considers +z to be both the normal direction and the "up" direction when defining a spherical coordinate system for BRDFs. (You can think of the BRDF's coordinate system as being the same as that of the tangent space that exists at the relevant point on the geometry being rendered.) 

But by default, we would like our camera to view the BRDF from the side. See the following diagram, where the blue axes represent camera space: 

TODO: put image here

<!---
![Camera coords vs BRDF coordinate system](doc/images/camera_coords_vs_pbrt.PNG)
-->