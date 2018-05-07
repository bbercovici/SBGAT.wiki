
## Installation: 

### Mac users

[Homebrew](https://brew.sh/) can be used to install SBGAT's components and dependencies. Homebrew install options differ whether you want to use *SbgatGui* or just the core classes of *SbgatCore*. This is justified by *SbgatCore*'s dependency on *VTK*, as *VTK* needs to know whether it must be linked against *Qt* at build time.

#### With SbgatGui

    brew tap bbercovici/self
    brew update
    brew install sbgat-core --with-qt
    brew install sbgat-gui

The *SbgatGui* executable will be simlinked to `/usr/local/bin` .

#### Without SbgatGui

    brew tap bbercovici/self
    brew update
    brew install sbgat-core

If you change your mind and decide you want the *SbgatGui* component, run:

    brew uninstall sbgat-core
    brew uninstall vtk
    
before reinstalling.


### Linux & Mac users

[Refer to the detailed installation instructions](https://github.com/bbercovici/SBGAT/wiki/2:-Compile-and-install-SBGAT-dependencies).

## Getting updates

### Mac users

Assuming that *SbgatCore* was installed with Homebrew:

    brew update
    brew upgrade sbgat-core

If installed, after updating Homebrew, *SbgatGui* can be also upgraded:

    brew upgrade sbgat-gui


### Linux & Mac users

Check each of SBGAT's dependencies repository and SBGAT's repository itself for updates. Assuming that the current directory is the original Git local repository for the component you wish to update, run :

    git pull
    cd build
    cmake ..
    make
    make install

to apply the update (if any).





At this time, the dependencies required by *SbgatCore* and *SbgatGui* should all be installed on your system. 

Open a terminal window and `cd` to the folder where you would like the libraries to be downloaded. Once you are there, clone the `SBGAT` directory by running
<pre>
git clone https://github.com/bbercovici/SBGAT.git
</pre>

This will effectively download the entirety of the SBGAT GitHub repo and create a `SBGAT/` directory.

## Compiling and installing **SbgatCore**
1. For Mac users, make sure that the path to the OMP-friendly GCC compiler built from the source is properly set. This can be set at the top of the CMakeLists.txt file in `SbgatCore/`:
<pre>
# Path to OMP-Friendly GCC Compiler (Will only be used on Mac OS systems)
set (OMP_FRIENDLY_GCC_PATH /usr/local/Cellar/gcc/7.2.0/bin/)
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
   * Whichever path to the Qt5 cmake files that corresponds to your system (Linux or Mac)

These can be set at the top of the `CMakeLists.txt` file of in `SbgatGui/`:
<pre>
# Path to OMP-Friendly GCC Compiler (will only be used on Mac OS systems)
set (OMP_FRIENDLY_GCC_PATH /usr/local/Cellar/gcc/6.3.0_1/bin/)

# Path to Qt5 cmake config file (author's mac configuration)
set (QT_CMAKE_CONFIG_MAC "~/Qt/5.10.0/clang_64/lib/cmake")

# Path to Qt5 cmake config file (author's ubuntu configuration)
set (QT_CMAKE_CONFIG_LINUX "~/Qt5.7.1/5.7/gcc_64/lib/cmake/")

</pre>
2. While in `SbgatGui/`, `cd` to the empty `build` directory  
3. Run
<pre>
cmake ..
make
</pre>
4. To launch SbgatGui, run
<pre>
./SbgatGui
</pre>

