SIFT
====

Satellite Information Familiarization Tool (SIFT) was designed by the SSEC to support scientists during forecaster training events. It provides a graphical interface for visualization and basic analysis of geostationary satellite data.

Wiki Table of Contents
----------------------

TODO

CSPOV? huh?
-----------

You may see the term CSPOV around this project. This is because CSPOV was the working title for SIFT.

Purpose
-------

This is a moon-shot standalone rapid prototype for fluidly presenting meteorological imagery - specifically large-scale datasets like AHI/ABI/AMI - in combination with other sources. It should be immediately approachable to the novice, sufficient in accuracy for real analysis exercises, and free for use and modification by the community.

Ultimately, this should make use of the capability of modern multiplatform OpenGL (including WebGL at some point) to provide full-resolution imagery manipulation, animation, as well as scientific combination and enhancement capability in a classroom setting.

What we hope to learn
---------------------

A lot of capability of modern computers resides in the video subsystem. Efforts such as vispy show that a lot of heavy lifting for time-critical or data-intensive rendering can be done using well-standardized OpenGL capabilities across languages, operating systems, and even in the web browser using WebGL now. 

By smartly buffering into OpenGL the right subset tiles of a huge (up to 22000x22000 x16bands x12frames) dataset, we hope to achieve a fluid and resource-efficient user experience for data analysis. 

Later experiments will include using GLSL (shading language) to allow real-time adjustments, enhancements and combinations of bands to be rendered in realtime. 

Once we have a stable and useful system of applications/scripts/plugins, we can consider porting or bridging the engine and tools to other target systems, e.g. Web/mobile/tablet.

Methodology
-----------

The initial prototyping is done in Anaconda Python 3 using PyQt4 and PyOpenGL. This is a stable, science-oriented, modular and modern development environment available for Windows, Mac and Linux.

We will lean on other high-quality open source systems in the geoscience and satellite communities to provide subsystems, plugins or know-how. GDAL for large-scale data warping, PROJ.4 for projection math, Shapely for geographic area representation, grib_api for ground station data, et cetera. Much code will be borrowed from Polar2Grid, CSPP, and so on.

Establishing simple-to-approach extensibility and cooperation with other programs is a priority. Building a monolithic system incapable of shedding past missteps is a sure route to failure. A simple internal data representation ("workspace") should allow others to bring their data into the system in minutes, not days. Authoring plugins should not require deep knowledge of the internals of the visualization application. 

In fact, multiple complementary or alternative applications in multiple languages may have to cooperate in one workspace to get the user what s/he wants. For instance, a probe process written in MATLAB should be able to take shape selection information from the map GUI, and provide an HTML control updated with a D3.js javascript visualization. 

Development Environment Setup
-----------------------------

Download Anaconda 3 v2.3 or newer for your platform. You don't need admin to install it. If you have not already, clone the CSPOV repository and checkout the develop branch. Then run the following:

    conda create -n sift python=3.4 anaconda
    source activate sift
    conda install netCDF4=1.1.9 h5py=2.5.0 pyopengl=3.1.1a1 gdal=2.0.0 pyproj=1.9.4 numpy=1.9.3
    conda install -c http://larch.ssec.wisc.edu/channels/cspov pyshp vispy
    cd /path/to/CSPOV/py
    python setup.py develop
    cd ~
    python -m cspov --glob-pattern /path/to/files/????/HS*B02*.tif

Note that the version of vispy on larch is from commit `65edc3245aaf1e2e55d60d9c3c4abb68564b5972`.

Developer info is [here](developer-info)

Windows Development Setup
-------------------------

1. Download and install Anaconda3 64-bit for Windows
2. Download and install git 64-bit for Windows
3. Open "Git CMD", "mkdir Repos", "cd Repos", "mkdir Git", "cd Git"
4. Follow development environment instructions above except use "Git CMD" to download the vispy source (anaconda pip doesn't support git prefix). Then install vispy from anaconda terminal by changing directories and running "python setup.py install". Also instead of gdal 2.0 do "conda install gdal=1.11.2".
5. Run "git clone https://gitlab.ssec.wisc.edu/rayg/CSPOV.git"
6. Run "git checkout -b develop origin/develop"
7. Use "Git Bash" to SSH in to ash and port forward test data from /delta to /c/Users/guamadmin/test_data
8. In the anaconda terminal change to the CSPOV git checkout, then to the "py" directory, and run "python setup.py develop".
9. Run "python -m cspov -vvv --glob-pattern C:\Users\guamadmin\test_data\0??0\HS*B02*merc.tif".

Windows 7 64-bit Production Setup
---------------------------------

1. Build a USB drive installer and run it by following the instructions in the repository `install_scripts/win-64/README`. (David Hoese has an already built drive)

or:

1. Download and install Anaconda 64-bit for Windows with Python 3.4

    a. Register Python 3.4 as the system python

2. Open Anaconda Command Prompt and create an Anaconda subenvironment and activate it:

    conda create -n sift python=3.4 anaconda
    activate sift

3. Install SIFT and its dependencies:

    conda install -c http://larch.ssec.wisc.edu/channels/cspov cspov

4. Run from any command prompt:

    activate sift
    python -m cspov -w C:\Users\<user>\sift_workspace -s 64
    
    This runs SIFT using a maximum cache size of 64 Gigabytes. The default is 256GB. 

5. Update from any command prompt:

    activate sift
    conda update -c http://larch.ssec.wisc.edu/channels/cspov cspov

Mac Production Installation
---------------------------

1. Install Anaconda for 64-bit Mac with Python 3.4 (Google "Download Anaconda" to find download and installation instructions). Make sure that after installation you can do "which python" in the terminal and it returns the Anaconda path. This may require temporary or permanent PATH manipulation.

2. Run the following to install CSPOV and its dependencies (mid-CSPOV/SIFT rename):

        conda create -n sift python=3.4 anaconda
        source activate sift
        conda install -c http://larch.ssec.wisc.edu/channels/cspov cspov

3. Run the program by running:

        python -m cspov -w $HOME/sift_workspace -s 64

    This runs SIFT using a maximum cache size of 64 Gigabytes. The default is 256GB. Minimum size is 8GB.

There are other command line options for loading geotiffs automatically or changing other defaults, use `-h` to see them. NOTE: You must run `source activate sift` every time before running `python -m cspov`.