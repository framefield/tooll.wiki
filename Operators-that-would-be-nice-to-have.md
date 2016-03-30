[[Operators]] come in a wide range. You can create them directly inside TOOLL.io without installing Visual Studio. Operators are written in C# and – for shaders – HLSL. [[Creating Code Operators]] gives good introduction on how to get started.

In this wiki-page we collect Operators that are realistic to implement by contributors, and that would be a great addition to the already existing collection. Before starting implementation, though , we should create new wiki-page for the and quickly sketch out its parameters and the details.

Post-Effects
------------
- [[ScreenSpaceReflection-Operator]] (Advanced)
- [[Bokeh-Operator]] 
- Improved [[DepthOfField-Operator]]

Image Effects
--------------
- Better [[BlendImages-Operator]] (easy) with different blend modes comparable to Photoshop
- Better [[ChromaticAberration-Operator]]

Generate Image effects
---------------------
- [[TurbulanceNoise-Operator]]

Video
-----
- [[LoadHapCodecVideo-Operator]] - This would be soooo cool.
- [[YouTube-Operator]]
- [[VideoStreamInput-Operator]] - e.g. from Web-cams
- [[DrawAnnotation-Operator]]

RenderPipeline
--------------
- [[SpOut-Operator]] - Check out http://spout.zeal.co/

Mesh
-------
Note: we're current rewrite the mesh-pipeline to better support stacked mesh modifiers. Until this has been completed, writing mesh-modifiers is probably not efficient.

- [[BooleanOperation-Operator]]
- [[Bevel-Operator]]
- [[Extrude-Operator]]

Particles
---------
- Improved [[Particles-Operator]] with depth-sorting
