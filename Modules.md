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
- cloning - need to follow one of two flows:  
    1.  1. git clone ~
        2. git submodule init
        3. git submodule update
    2.  1. git clone ~ --recursive-submodules

## doxygen
- added class, file, and namespace command - still need to port generated contents to page and subpage commands
- graphs - html output
- markdown support
