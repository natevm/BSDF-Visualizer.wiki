## Libs
* Babylon JS
  * Image based lighting: https://www.babylonjs.com/demos/pbr/
  * Material preview pane: http://johann.langhofer.net/PBRComposer/
* The require.js _text_ plugin, which, according to [WebGL Insights](http://webglinsights.com/), "makes it easy to load a GLSL file into a JavaScript string in order to pass it to the WebGL API"
  * Might be handy for our GLSL preprocessor / inlining. 
  * Might be handy for having GLSL in a separate file (editor can do proper commenting, syntax highlighting) 
  * If we don't use require.js, is there an equivalent to this somewhere else? 

## Tools
* Spector.js - WebGL debugger, browser extension: https://spector.babylonjs.com/
* Firefox has a shader editor but as of Feb 2018 it does not yet support WebGL 2

## Languages
 * TypeScript (makes JavaScript suck less by, among other things, 