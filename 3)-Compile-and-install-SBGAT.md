At this time, the dependencies required by **SbgatCore** and **SbgatGui** should all be installed on your system. 

Open a terminal window and `cd` to the folder where you would like the libraries to be downloaded. Once you are there, clone the `SBGAT` directory by running
<pre>
`git clone https://github.com/bbercovici/SBGAT.git`
</pre>

This will effectively download the entirety of the SBGAT GitHub repo and create a `SBGAT/` directory.

## Compiling and installing **SbgatCore**
1. For Mac users, ensure that the path to the OMP-friendly GCC compiler built from the source is properly set. This can be set at the top of the CMakeLists.txt file in `SbgatCore/`:
<pre>
# Path to OMP-Friendly GCC Compiler (Will only be used on Mac OS systems)
set (OMP_FRIENDLY_GCC_PATH /usr/local/Cellar/gcc/6.3.0_1/bin/)
</pre>
2. While in `SbgatCore/`, `cd` to the empty `build` directory  
3. Type
<pre>
cmake ..
make
make install
</pre>
4. The compilation and installation of the library should proceed without error. You can now explore the `Examples` directory at the top level of the `SBGAT` folder and start using **SBGAT**

## Compiling and running **SbgatGUI**
1. For Mac users, ensure that the following paths are properly set:
   * Path to OMP-friendly GCC compiler built from the source  
   * Path to VTK build directory 
   * Whichever path to the Qt5 cmake files that corresponds to your system (Linux or Mac)

These can be set at the top of the `CMakeLists.txt` file of in `SbgatGui/`:
<pre>
# Path to OMP-Friendly GCC Compiler (will only be used on Mac OS systems)
set (OMP_FRIENDLY_GCC_PATH /usr/local/Cellar/gcc/6.3.0_1/bin/)

# Path to VTK build directory
set (VTK_BUILD_DIR ~/VTK/VTK_release_build/)

# Path to Qt5 cmake config file (author's mac configuration)
set (QT_CMAKE_CONFIG_MAC "~/Qt/5.9.1/clang_64/lib/cmake")

# Path to Qt5 cmake config file (author's ubuntu configuration)
set (QT_CMAKE_CONFIG_LINUX "~/Qt5.7.1/5.7/gcc_64/lib/cmake/")

</pre>
2. While in `SbgatGui/`, `cd` to the empty `build` directory  
3. Type
<pre>
cmake ..
make
</pre>
4. The compilation of the program should proceed without error. The launch command simply is 
<pre>
./SbgatGui
</pre>

