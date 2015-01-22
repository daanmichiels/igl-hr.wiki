___
___

> **The information below is outdated, and you won't be able to build on Linux until the new semester is up and running.**

___
___

The first step is to ensure that you have the latest version of your graphics driver. You can check which version of OpenGL is supported on your system by running the following:
`glxinfo | grep "OpenGL"`

##Installing Dependencies

Open a terminal as root and run the following:
`apt-get install clang++ libx11-dev libgl1-mesa-dev cmake libglew-dbg libglew-dev libglfw-dev libglfw2 libxrandr-dev libxi-dev doxygen libxinerama-dev`


##Compiling and Installing Thirdparty Libraries

**glew**
Download source from [http://glew.sourceforge.net/index.html](http://glew.sourceforge.net/index.html). Extract the zip somewhere, and navigate into this folder. Run the following as root:

`make && make install`

Once it's done, copy the contents of the _lib_ folder (that have just been generated) to the folder _/thirdparty/glew/lib_.

**glfw3**
Download the source for glfw3 from [http://www.glfw.org/download.html](http://www.glfw.org/download.html).
Extract the zip somewhere, and navigate into this folder. Run the following as root:

`cmake -G "Unix Makefiles" && make && make install`

Once it's done, copy the include and lib folders to _/thirdparty/glfw/_

**glm**
Download the source or glm from [http://sourceforge.net/projects/ogl-math/files/](http://sourceforge.net/projects/ogl-math/files/)
Extract the zip somewhere, navigateinto this folder. Run the following:
`cmake . && make`

Once it's done, copy the glm folder to _/thirdparty/glm/_

**Oculus Libraries**
Download the oculus sdk source from [https://developer.oculus.com/downloads/](https://developer.oculus.com/downloads/)
Extract the zip somewhere, and navigate into this folder. Run the following:

`make`

Once it's done, copy the contents of LibOvr to _/thirdparty/libovr_

##Building the Project
Navigate to the project folder, and run `make`. The object files are stored in _/obj_, and the makefile will put the executable in _/bin_ 

##Running the Project
From inside the project folder run `./bin/HSOR`
