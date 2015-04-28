To create your own levels, you will need to add a .lev file in the resources/Levels directory. 
The next step is to edit the load_initial_level function in levelmanager.cpp to look for your level instead of looking for Level1.  

The syntax for creating levels is quite simple, all you need to do is use your favorite text editor to create a file as follows:  

First, you start with a level name, which **must** be on the first line of the file. The level name must also be surrounded by the pound symbol (#). Here is an example, the number of pounds is dependent on personal preference.  

    ## Level 1 ##  

After specifying the level, we are able to choose what models we want loaded into the level. The level loader allows us to use two types of files, .hr and .obj. To get a .hr file, we run the python object converter, which will save our file as a .hr.  

.hr files are highly preferred, because they allow you to import normals and colors with the model. To import a .hr file, we would put the name of the model (in the resources directory!) followed by a transformation matrix which specifies where the model should be positioned. The entries on the rows of the transformation matrix should be separated by spaces. The rows themselves should be separated by a newline. Here is an example of loading a .hr file to the origin:  


    colorful.hr
    1.000000 0.000000 0.000000 0.000000
    0.000000 1.000000 0.000000 0.000000
    0.000000 0.000000 1.000000 0.000000
    0.000000 0.000000 0.000000 1.000000
  

.obj files are generally not recommended, as you will not be able to specify the color of the model, and the normals will not be included with the model. Still, we have the functionality to add a .obj. The only thing that is different from loading a .hr is that you have the option to specify a scale. The syntax for the transformation matrix is the same as for .hr files (described above). Here is an example of loading a .obj to the origin:  

    pi.obj
    Scale: 0.05
    1.000000 0.000000 0.000000 0.000000
    0.000000 1.000000 0.000000 0.000000
    0.000000 0.000000 1.000000 0.000000
    0.000000 0.000000 0.000000 1.000000
  

You are also able to use comments in the level, which are specified by putting a pound sign in front of that line of code. These will generally be ignored when loading the level, but can be useful for explanations.   

The completed .lev file from the example would look like this:  

    ## Level 1 ##
    
    # Demonstrate loading a .hr file
    colorful.hr
    1.000000 0.000000 0.000000 0.000000
    0.000000 1.000000 0.000000 0.000000
    0.000000 0.000000 1.000000 0.000000
    0.000000 0.000000 0.000000 1.000000
    
    # Demonstrate loading .obj
    pi.obj
    Scale: 0.05
    1.000000 0.000000 0.000000 0.000000
    0.000000 1.000000 0.000000 0.000000
    0.000000 0.000000 1.000000 0.000000
    0.000000 0.000000 0.000000 1.000000
