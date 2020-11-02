NOTE! (2020/11/02)

** These build instructions have not yet been updated for cmake. Refer to the Windows build for the general cmake procedure. Updated instructions coming soon.**



***

***


## Platform requirements
The open source and NREL release-build platform is CentOS 7 and has been built on Ubuntu 16.04, Fedora 25 and Mint 18.2. The minimum gcc version supported is 4.8.5 and the minimum libc support is 2.17. The gcc and libc versions can be found by:
```
gcc --version   
ldd --version
```

Before you begin, you will need to install `git` and `g++` if they are not already installed. For example:

```
sudo apt-get install git
sudo apt-get install g++
```

## 1. Clone the SolarPILOT and SSC code repositories

1. The source code for the LK, WEX, SSC, SolTrace, and SolarPILOT projects should go in a single parent directory. The ```git clone``` command automatically creates a directory for the repository, so you do not need to create a directory before you clone it. You may first need to install git with `sudo apt install git`. All repositories can be cloned from the NREL GitHub channel *except SSC*, which should be cloned from @mjwagner2 and checked out to ```solarpilot-develop```.

	```
	cd spt_dev
	for repo in lk wex SolTrace SolarPILOT ; do git clone https://github.com/nrel/$repo ; done
	git clone https://github.com/mjwagner2/ssc
	cd ssc
	git checkout solarpilot-develop
	```

	**Note.** You can also download the repositories from GitHub as ```.zip``` files instead of cloning them. If you do that, be sure to extract them into directories named ```lk```, ```wex```, ```ssc```, ```SolTrace```, and ```SolarPILOT``` so that the makefiles can find them.

2. The following packages are required and can be downloaded from ```apt-get```: ```build-essential```, ```libgtk2.0-dev```, ```libgl1-mesa-dev```, ```mesa-common-dev```, ```freeglut3-dev```, and  ```libcurl4-openssl-dev```.
   ```
   sudo apt-get install <PACKAGE NAME>
   ```

## 2. Install wxWidgets-3.1.1

1. Download wxWidgets-3.1.1 (https://www.wxwidgets.org/downloads/) source code for Linux.

2. From a terminal, unzip the file to a permanent folder like `/home/<USERNAME>/wxWidgets-3.1.1`:

    ```
    tar xvfj wxWidgets-3.1.1.tar.bz2
    ```

3. Create a new folder in the wxWidgets folder you created in Step 2 so that each build can be installed to a different folder (remember to change `/path/to` to the actual path):

    ```
    cd /path/to/wxWidgets-3.1.1
    mkdir release-build
    ```

4. Call ```configure``` with the following options (again, remember to change `/path/to` to the path to your wxWidgets-3.1.1 folder):

    ```
    ./configure --prefix=/path/to/wxWidgets-3.1.1 --enable-shared=no --enable-stl=yes --enable-debug=no --with-gtk=2 --with-libjpeg=builtin --with-libpng=builtin --with-regex=builtin --with-libtiff=builtin --with-zlib=builtin --with-expat=builtin --without-libjbig --without-liblzma --without-gtkprint --with-libnotify=no --with-libmspack=no --with-gnomevfs=no --with-opengl=yes --with-sdl=no --with-cxx=11
    ```

5. Once configure is done, call ```make```, and then ```make install``` from within `/path/to/wxWidgets-3.1.1`

6. Look for `wx-config` in `/path/to/wxWidgets-3.1.1/release-build/bin` and make a note of the complete path.

7. Create a `wx-config-3` symbolic link pointing to the path you found in Step 6 so that the makefiles can find the correct wxWidgets version to run:

    ```
    sudo ln -s /path/to/wx-config /usr/bin/wx-config-3
    ```

8. Test the wxWidgets build:

```
wx-config-3 --cflags
```

If the build was successful, you should see: 

```
-I/usr/<USERNAME>/wxWidgets-3.1.1/release-build/lib/wx/include/gtk2-unicode-static-3.1 -I/usr/<USERNAME>/wxWidgets-3.1.1/release-build/include/wx-3.1 -D_FILE_OFFSET_BITS=64 -DwxDEBUG_LEVEL=0 -D__WXGTK__ -pthread
```
## 3. Install GoogleTest
The current linux Makefile assumes that you are cloning googletest into the same directory that contains your lk, wex, ssc, and SAM folders.  This will eventually be replaced with an environment variable.

1. ```git clone https://github.com/google/googletest.git```
2. ``` cd googletest/googletest/make ```
3. ```make```
4. Try running ``` ./sample1_unittest ```, you should get that 6 tests pass.

## 4. Set Environment Variables

Environment variables store values for programs and processes on your computer. The SolarPILOT build script use two environment variables to determine where the files it needs are stored on your computer. Before building the projects, you should set the following environment variables to point to each of the project folders you created in Step 1.

<table>
<tr>
<th>Name</th><th>Value (Folder Path)</th>
</tr>
<tr>
<td>GTEST</td><td>/path/to/googletest/googletest/</td>
</tr><tr>
<td>CORETRACEDIR</td><td>/path/to/SolTrace/coretrace</td> 
</tr></table>

### Set environment variables in your .bashrc
To conveniently set your environment variables to be set every time you open a terminal, set them in your user .bashrc file:

`gedit $HOME/.bashrc` 

And then in the file:

```
export GTEST=/path/to/googletest/googletest
export CORETRACEDIR=/path/to/SolTrace/coretrace
```
Finally, save and close the file and:

`source $HOME/.bashrc`  

## 5. Install LK, WEX, SSC, SolTrace, then SolarPILOT

1. SolarPILOT uses libraries from each of these projects, but not all libraries from all projects. The following steps build the minimum set of libraries required by SolarPILOT. Alternately, the `make` command in each case will build all of the libraries, but may require more time.

    1. For LK and WEX, in that order, go to the `build_linux` folder and call `make`. A fatal error like "wx/string.h no such file or directory" might be caused by an incorrect `wx-config-3` symbolic link or a problem with the wxWidgets build.

    2. Go to `/path/to/ssc/build_linux`. SolarPILOT uses only the `nlopt` and `shared` libraries for nonlinear optimization and weather file processing, respectively. The remaining libraries may be built for access to [SDKTool](https://sam.nrel.gov/sdk) or other core SAM functionality. To build only the required libraries, execute:

        ```
        make -f Makefile-nlopt
        make -f Makefile-shared
        ```
 
    3. Go to `/path/to/SolTrace/coretrace/build_linux` and call `make`. This builds the ray tracing engine that is used by SolarPILOT and, separately, by the SolTrace application. If you would like to subsequently build the [SolTrace app](https://www.nrel.gov/csp/soltrace.html), go to `/path/to/SolTrace/app/build_linux` and call `make'. (You can run the app from the deploy folder at `/path/to/SolTrace/app/deploy/linux_64/soltrace`.

2. For SolarPILOT, go to the `build_linux` folder, and then call `make`.

## 6. Run the application

To run the app, go to the deploy folder at `/path/to/SolarPILOT/deploy/linux/` and run `./solarpilot`.