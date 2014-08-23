The organization of objects on the screen is as follows:
* Scene
* object
* mesh

The object and mesh struct are pretty light-weight.
The rendering code is in the Scene class, mostly because this simplifies the handling of the modelview matrix as a uniform parameter to the shaders.

## Scene

The highest level in the hierarchy. A scene has a camera and a collection of objects.
The Scene class does the rendering of the lower-level items (object, mesh).

## object

The main unit of organization. An object has
* a name (mostly for debugging purposes),
* geometry (a list of meshes that make up the object),
* a position and orientation (stored as a 4x4 transformation matrix),
* a list of children.

The transformation of an object will propagate to its children during rendering.
For example, if you have an object A representing a human head and an object B representing a pair of glasses, one would make B a child of A (after positioning correctly using B's transformation). Whenever the head moves, the glasses will move with it.

## mesh

Simple collection of geometry, stored in GPU using a vertex array object (VAO).
It is essentially just a handle to a VAO, but it has a couple of extra attributes that are needed to be able to draw it with OpenGL (arguments to glDrawArrays). It cannot be transformed.