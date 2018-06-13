Installation Guide
==================

The following sections describe how to install SIFT and its dependencies using the Anaconda Python Environment. SIFT should work on Windows, Mac, and Linux as long as there are no problems installing the dependencies on those systems. SIFT is written entirely in Python so it should theoretically work on any platform that python is written. However, SIFT relies heavily on GPU (video card) processing via PyOpenGL and vispy which may make installation difficult on some platforms and systems.

Note that SIFT is currently dependent on a specific version of the `vispy` library because of its current rapid state of development. The instructions below will install a version of vispy specifically built to work with SIFT.

Developer information can be found [here](developer-info).

System Requirements
-------------------

- Windows >=7 / Mac OS X >=10.10 / Linux >=CentOS6
- 16GB RAM
- 128GB SSD Free Space (SIFT caches data on-disk)
- GPU with 2GB VRAM & OpenGL 3 support (nVidia, Intel, AMD tested)
- Sample datasets (pre-projected mercator GeoTIFF files) require up to 1TB of storage.

Test systems have included Lenovo W541 (Windows), Retina MacBook Pro, and System76 Linux laptops. You may be able to get by with lower specs, at a performance penalty.


Machine Utilization
-------------------
Here's what to expect from the 0.7 series SIFT:
- 64MB of VRAM used per layer loaded
- 500MB ~ 8.5GB of workspace needed per 2km ~ 0.5km resolution image
- Initial loading of GeoTIFF data into workspace can be slow (we're working on this!)
- More layers = slower re-tiles


Windows Installer
-----------------
Starting with SIFT 0.7.2, a setup.exe installer package with all dependencies is available for Windows 7 and above. It will create a Start menu entry, and a workspace cache directory in your user folder. 

The workspace can be deleted to recover disk space, though it is used by the File > Open from Cache... and File > Open Recent commands to speed up recently-used layer loading considerably.

The setup.exe can be downloaded [here](http://www.ssec.wisc.edu/~davidh/sift/setup.exe).

Development Environment Setup
-----------------------------

Download Anaconda 3 v2.3 or newer for your platform. You don't need admin to install it. If you have not already, clone the SIFT repository and checkout the develop branch:

    git clone git@gitlab.ssec.wisc.edu:SIFT/sift.git
    cd sift
    git checkout -t origin/develop

Additionally you will want to add the `conda-forge` channel to your conda config to download more recent versions of conda packages:

    conda config --add channels conda-forge

Then run the following:

    cd /path/to/sift
    # create a environment named 'sift' and install the 'sift' package from larch
    conda create -c http://larch.ssec.wisc.edu/channels/sift -n sift python=3.6 sift
    source activate sift
    # uninstall the conda version of sift
    conda uninstall sift
    # install sift from the repository
    pip install -e .
    python -m sift -vvv

Additionally for testing the development version of SIFT 1.0, the following should be installed before running `pip install -e .` above:

    conda install -c http://larch.ssec.wisc.edu/channels/sift quamash pyqtgraph colormap pyresample pyspectral trollimage imageio trollsift pyorbital

Note: If you are making changes to Ray Garcia's `goesr` package you will want to also remove `goesr` from the conda environment and install it in development mode similar to sift above.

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

Linux Production Installation
-----------------------------

1. Install Anaconda 2.3 for Python 3.4. Download it [here](https://repo.continuum.io/archive/Anaconda3-2.3.0-Linux-x86_64.sh).

2. Run the following commands once the `conda` command is properly in your PATH:

        conda create -n sift python=3.4 anaconda
        source activate sift
        conda install -c http://larch.ssec.wisc.edu/channels/cspov cspov

3. Run SIFT by calling the following command (must have environment active):

        python -m cspov -vv -w /path/to/workspace

Note that the workspace will grow in size up to 250GB by default. See the `-s` flag to limit this.

Follow the instructions on the [testing](testing) page for information on downloading test data.