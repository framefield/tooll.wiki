

Examples
=======

Working with Loops
==============

Here are a couple of variations to render 5 cubes
---------------------------
	[Iterate  ]
	[Transform]
	[Cube][ i ]

	[For i    ]
	[Transform]
	[Cube][ i ]

	[___________________  Group  _________________________]
	[transform][transform][transform][transform][transform]
	[___________________  Cube  __________________________]

	[___________________  Group  __________________________]
	[Transform ][Transform][Transform][Transform][Transform]
	[Cube______][Cube_____][Cube_____][Cube_____][Cube_____]

	[SceneRepeat]
	[Cube]

	[PointLight]
	[SceneRepeatFast]
	[Cube]

Disabling (hiding) things
===============
Sometimes it can be important to hide or disable parts of your scenes. In technical terms, this can mean two things: Using a transparent material or not rending (not evaluating) this part of your graph. For obviously reasons, ignoring is faster than rending something with an invisible material. But there might be fringe cases, like transitions, where even this can be useful.

Here are a couple of examples

Animating opacity
-------------------
There are at least 3 ways to do this:

1. When using generator-Operators like [Cube], [Torus] or [Rectangle], you can set its `Color.A` channel. Note that this is setting the vertex-color of the geometry. To change it, all the faces have to be rebuild, which is just fine for small vertex-counts, but might lead to performance issues, if you animate parameters of Torus with a Tessellation of 1000x1000. In such cases the following to options are much faster:
2. Using the [Material]-Operator and setting (or animating) the `Diffuse.A` to zero.
3. Using the [Visibility]-Operator and setting the transparency to zero. This operator is very related to [Material], in that it sets the material-property in the context. But is also two very handy differences: 
  - If `.Opacity` is down to zero, the incoming geometry is no longer being evaluated, and thus saving performance. 
  - With the `.Override` set to `Multiply` you can control the transparency of child groups by a overarching [Visibility]-Operator.

 
