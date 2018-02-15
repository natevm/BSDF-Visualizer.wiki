PBRT considers +z ( a.k.a. the unit vector _k_ ) to be both the normal direction and the "up" direction when defining a spherical coordinate system for BRDFs. (You can think of the BRDF's coordinate system as being the same as that of the tangent space that exists at the relevant point on the geometry being rendered.) 

:warning: _**This is a left-handed coordinate system**_ :warning:, while OpenGL uses a [right-handed coordinate system for world space and model space](https://stackoverflow.com/a/12336360). 

By default, we would like our camera to view the BRDF from the side. See the following diagram, where the blue axes represent camera space: 

![images/camera_coords_vs_pbrt.PNG](images/camera_coords_vs_pbrt.PNG)

(The above image comes from [the PBRT textbook](http://www.pbrt.org/), 3rd edition, chapter 5.5.2, figure 5.14.)

In the above coordinate system, the following are true:
```
x = sin(θ)cos(ϕ)
y = sin(θ)sin(ϕ)
z = cos(θ)
```
Furthermore, observe:
* _i_ in world space is _i_ in camera space. 
* _j_ in world space is _k_ in camera space. 
* _k_ in world space is _j_ in camera space.

Therefore our starting view matrix (a.k.a. world-to-camera matrix) will look like this: 
<!---
\[\left(
  \begin{array}{ccc|c}
    |         & |         & |         & \\
    \hat{i} & \hat{k} & \hat{j} & -\mathbf{t}\\
    |         & |         & |         & \\
    \hline
              & 0         &           & 1
  \end{array}
\right) 
--->
![images/default_view_mat.png](images/default_view_mat.png)

Where **t** is the translation of the camera. 

Here is a numerical representation of our matrix:
<!---
\left(
  \begin{array}{ccc|c}
    1         & 0         & 0         & -t_x \\
    0         & 0         & 1         & -t_y \\
    0         & 1         & 0         & -t_z \\
    \hline
              & 0         &           & 1
  \end{array}
\right)
-->

![images/default_view_mat_numeric.png](images/default_view_mat_numeric.png)

Using the [glMatrix library](http://glmatrix.net/), this is represented as the following in code:

```javascript
[1,    0,    0,    0,
 0,    0,    1,    0,
 0,    1,    0,    0,
 -t_x, -t_y, -t_z, 1]
```

Note that the matrix is "transposed" due to the column-major representation of matrices in WebGL. 
