Represents a camera in the scene.
It provides projection and view matrices.

## use
This should be replaced. We do not want the camera to bind matrices to the OpenGL state. We should have the camera calculate them and return them. This is cleaner, and will allow to set a premultiplied modelview matrix.