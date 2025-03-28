This page presents the modules used by dot.

# dotGLASS

## microsoft visual studio
- IDE
- used to edit and run dotGLASS

### premake
- command line tool that generates project files using a configuration file
- .exe file uses .lua file to generate .sln and .vcxproj files

### lua
- defines the configuration used by premake to generate microsoft visual studio project files
- scripting
- BLAZE

## git submodules
- dynamically clone another repository into your own
- submodules included by dotGLASS:
    - [OpenGL Mathematics (GLM)](https://github.com/icaven/glm) - C++ mathematics library for graphics software based on the [OpenGL Shading Language (GLSL)](https://www.khronos.org/opengl/wiki/OpenGL_Shading_Language)

## doxygen
- documentation generator for various programming languages
- documents dotGLASS classes, files, and namespaces
- incomplete implementation of call and caller graph (using [dot tool](https://www.graphviz.org/))
- still need to deploy documentation dynamically - could use [Github Actions](https://github.com/features/actions)
