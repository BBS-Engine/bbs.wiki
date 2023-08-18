## Shader pipeline

TODO: ...

## Shader uniforms

Following uniforms are available in composite shaders beside textures from **gbuffer** pass:

|Name|Description|
|-|-|
|`uniform vec3 u_zenith`|Top color of the skybox gradient.|
|`uniform vec3 u_horizon`|Middle color of the skybox gradient.|
|`uniform vec3 u_bottom`|Bottom color of the skybox gradient.|
|`uniform vec3 u_shading`|Shading direction.|
|`uniform int u_fog`|Fog max distance.|
|`uniform sampler2D u_lightmap`|Texture of the lightmap.|
|`uniform vec3 u_camera`|Current camera position.|
|`uniform mat4 u_projection`|Current camera projection.|
|`uniform mat4 u_view`|Current camera view.|
|`uniform mat4 u_projection_inv`|Inverse matrix of `u_projection`.|
|`uniform mat4 u_view_inv`|Inverse matrix of `u_view`.|
|`uniform int u_frames`|Frame counter.|
|`uniform float u_far`|Camera's near plane.|
|`uniform float u_near`|Camera's near plane.|
|`uniform vec2 u_screen_size`|Framebuffer's resolution (`.x` is width, `.y` is height).|
|`uniform vec3 u_prev_camera`|Previous frame's `u_camera`.|
|`uniform mat4 u_prev_projection`|Previous frame's `u_projection`.|
|`uniform mat4 u_prev_view`|Previous frame's `u_view`.|