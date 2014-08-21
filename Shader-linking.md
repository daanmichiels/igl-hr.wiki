The shader source code is contained in the folder _/src/shaders_. Every shader has its own file, with file extension _.glsl_.

The shader source code is made into an object file using `ld`. The symbol names are then changed using `objcopy` to be nicer, and they are declared as external symbols in _shaders.cpp_.

Note that name mangling must be taken into account when declaring these external symbols in _shaders.cpp_. One can use `objdump` to list the symbol names in a given object file.