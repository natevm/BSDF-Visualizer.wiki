## [WebGL2 from WebGL 1](https://webgl2fundamentals.org/webgl/lessons/webgl1-to-webgl2.html) 
 * :warning: `#version 300 es` _**has to be the first line of your shader. NO COMMENTS! NO BLANK LINES! NO NEWLINE!**_
 * :warning: _**DO NOT put a newline between the <script> HTML tag and**_  `#version 300 es`


## [Animation](https://webgl2fundamentals.org/webgl/lessons/webgl-animation.html)

* Make your animation framerate independent.

* :warning: **DO NOT USE** setInterval, setTimeout. Instead use requestAnimationFrame.

## [Drawing Multiple Things](https://webgl2fundamentals.org/webgl/lessons/webgl-drawing-multiple-things.html)

* Tells you the overall structure of a WebGL app (this also happens to be the structure of a traditional OpenGL app). Which is that most of the code sets up state (it takes many things to do one thing), and that the main render loop looks something like like:

    1. gl.useProgram

    2. gl.bindVertexArray

    3. gl.uniformXXX

    4. gl.activeTexture

    5. gl.drawArrays or gl.drawElements

## [What’s New](https://webgl2fundamentals.org/webgl/lessons/webgl2-whats-new.html) 

* Vertex Array Objects are now **always available** seem important. I’m guessing that I should use them.

    * What is a VAO again?

    * *A Vertex Array Object (VAO) is an object which contains one or more Vertex Buffer Objects and is designed to store the information for a complete rendered object. In our example this is a diamond consisting of four vertices as well as a color for each vertex.*

    * So it contains several buffer objects that tell you about vertex positions, colors, texcoords, indices, normals, etc.

    * [Tutorial on vertex array object.](https://webgl2fundamentals.org/webgl/lessons/webgl1-to-webgl2.html) Scroll down to the "Vertex Array Object" section.

## [Fundamentals](https://webgl2fundamentals.org/webgl/lessons/webgl-fundamentals.html)

* The default values for an attribute are (0, 0, 0, 1). If you don’t set values in the attribute, they will assume the default value. This tutorial just sets the x and y values, and the z and w values assume (0, 1). Saves memory in the buffer?

## [Boilerplate](https://webgl2fundamentals.org/webgl/lessons/webgl-boilerplate.html)

* Shows you how to define your shaders as non-JS scripts.

* This shows you how to do sliders: [https://webgl2fundamentals.org/webgl/resources/webgl-lessons-ui.js](https://webgl2fundamentals.org/webgl/resources/webgl-lessons-ui.js)

