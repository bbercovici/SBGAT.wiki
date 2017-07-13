
# Qt
If you followed the instructions and downloaded Qt from Qt project website, there is nothing else to do. If you chose to download the Qt source files, then you will have to compile them prior to installing VTK.

# VTK
Compiling VTK requires exposing Qt to its components. At this point, you should have downloaded the VTK sources from the project website. The following paragraphs explains how to obtain the VTK binaries that SBGAT (and other programs using VTK) rely on.
## Mac 
For the command snippet pasted below to work, we are assuming that there is a VTK directory containing two subdirectories (one for the VTK sources and another one for the binaries, empty as of now) like so:

![VTK directory structure. The parent VTK dir can for instance be in ~/](http://i.imgur.com/JNldbOS.png)



Obviously, the VTK sources should have been downloaded in the corresponding `VTK_source` directory. Open a terminal window and cd to the empty `VTK_release_build` directory, where the VTK binaries will be generated. You can then copy, paste and execute the following command to create the structure of your VTK build. 

`cmake  ../VTK_source/ -G "Unix Makefiles" -DCMAKE_PREFIX_PATH:PATH=/Users/bbercovici/Qt/5.9.1/clang_64/ -DVTK_USE_QVTK:BOOL=ON -DCMAKE_INSTALL_PREFIX=/usr/local -DVTK_USE_GUISUPPORT:BOOL=ON -DQT_QMAKE_EXECUTABLE:PATH=~/Qt/5.9.1/clang_64/bin/qmake -DVTK_Group_Qt:BOOL=ON -DVTK_QT_VERSION:STRING=5 -DModule_vtkIOExportOpenGL2:BOOL=ON -DVTK_USE_CXX11_FEATURES:BOOL=ON`

Note that the current Qt version (Qt 5.9.1) explicitly appears at two locations in the cmake command. You will have to change this version number if a different version of Qt lives on your system.

> It is possible to add a debug flag to the cmake command (-DVTK_DEBUG_LEAKS:BOOL=ON) so as to build VTK debug classes.

Nearly all the other build options are as suggested on [the VTK tutorial page](http://www.vtk.org/Wiki/VTK/Configure_and_Build#Qt5..2A).

If the cmake call exits with no error, VTK can then be compiled with

`make -jN`

where 'N' should be the number of cores on your computer (setting N > 1 would put more threads on the compiling job, thus reducing its duration).
Note that compiling VTK can take between 30 minutes and an hour. If the compiler succeeds, you should now be able to use VTK in your programs.

> A good sanity check is to download, compile and run a simple VTK example file such as [this one](http://www.vtk.org/Wiki/VTK/Examples/Cxx/GeometricObjects/Sphere). Not only it is a good way to ensure that everything is in order, but it is a good approach to become familiar with a given VTK module when you are not so sure what the said module does.

## Linux
TBD