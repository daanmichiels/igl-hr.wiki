The project incorporates several third-party libraries.

## glfw and glew

The project uses glew version 1.11.0 and glfw version 3.0.4.

The libraries glfw and glew have their own subdirectory under _/thirdparty_, each of which contains the following subdirectories:
* _include_;
* _lib_.

The _include_ directory contains the header files of the library.
The _lib_ directory should have the prebuilt binary version of the library in it. These binaries are not tracked by git, and are platform-specific. If you want to build the project, you'll have to build or otherwise obtain binaries for your platform (for the correct operating system and compiler).

## glm

This library is tracked as a submodule of the project. It's a header-only library, so no prebuilt binaries required. It can be found at _/thirdparty/glm_.

