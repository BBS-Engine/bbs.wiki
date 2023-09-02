## Shader pipeline

There is nothing to see yet... this document is for future generation of BBS.

## Shader uniforms

Following uniforms are available in composite shaders beside textures from **gbuffer** pass:

```glsl
// Top color of the skybox gradient
uniform vec3 u_zenith;
// Middle color of the skybox gradient
uniform vec3 u_horizon;
// Bottom color of the skybox gradient
uniform vec3 u_bottom;
// Shading direction
uniform vec3 u_shading;
// Fog max distance
uniform int u_fog; 

// Texture of the lightmap
uniform sampler2D u_lightmap; 
// Current camera position
uniform vec3 u_camera; 
// Current camera projection
uniform mat4 u_projection; 
// Current camera view
uniform mat4 u_view; 
// Inverse matrix of `u_projection`
uniform mat4 u_projection_inv; 
// Inverse matrix of `u_view`
uniform mat4 u_view_inv; 
// Frame counter
uniform int u_frames; 
// Camera's near plane
uniform float u_far; 
// Camera's near plane
uniform float u_near; 
// Framebuffer's resolution (.x is width, .y is height)
uniform vec2 u_screen_size; 
// Previous frame's u_camera
uniform vec3 u_prev_camera; 
// Previous frame's u_projection
uniform mat4 u_prev_projection; 
// Previous frame's `u_view`
uniform mat4 u_prev_view;

// Shadow projection
uniform mat4 u_shadow_projection;
// Shadow view (near and far should be same as u_near and u_far for now)
uniform mat4 u_shadow_view;
// Shadow resolution (the texture is square)
uniform float u_shadow_resolution;
// Shadow map sampler
uniform sampler2D u_shadowmap;
```