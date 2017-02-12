# Qt
Unless you chose to download the Qt sources, there is no compiling step specific to QT.

# VTK
Compiling VTK requires exposing Qt to its components.
## Mac 
For the command snippet pasted below to work, we are assuming that a VTK folder contains two subdirectories: one containing the downloaded source files, and another one for the yet-to-compile binaries, like so:
`VTK/VTK_source/`

`VTK/VTK_build/`


Obviously, the VTK sources should have been downloaded in the corresponding `VTK_source` directory. Open a terminal window and cd to the `VTK_build` directory, where the VTK binaries will be generated. You can then copy, paste and execute the following command to create the structure of your VTK build. 

`cmake  ../VTK_source/ -G "Unix Makefiles" -DCMAKE_PREFIX_PATH:PATH=/Users/bbercovici/Qt/5.7/clang_64/ -DVTK_USE_QVTK:BOOL=ON -DCMAKE_INSTALL_PREFIX=/usr/local -DVTK_USE_GUISUPPORT:BOOL=ON -DQT_QMAKE_EXECUTABLE:PATH=~/Qt/5.7/clang_64/bin/qmake -DVTK_Group_Qt:BOOL=ON -DVTK_QT_VERSION:STRING=5 -DModule_vtkIOExportOpenGL2:BOOL=ON`

Note that the current Qt version (Qt 5.7) explicitly appears at two locations in the cmake command. You will have to change this version number if a different version of Qt lives on your system.

Nearly all the other build options are as suggested on [the VTK tutorial page](http://www.vtk.org/Wiki/VTK/Configure_and_Build#Qt5..2A).

If the cmake call exits with no error, VTK can then be compiled with

`make -jN`

where 'N' should be the number of cores on your computer (setting N > 1 would put more threads on the compiling job, thus reducing its duration).
Note that compiling VTK can take between 30 minutes and an hour. If the compiler succeeds, you should now be able to use VTK in your programs (downloading a simple VTK example file such as [this one](http://www.vtk.org/Wiki/VTK/Examples/Cxx/GeometricObjects/Sphere) is a good way to ensure that everything is in order.

## Linux
TBD