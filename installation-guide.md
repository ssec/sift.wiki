Installation Guide
==================

The following sections describe how to install SIFT and its dependencies using the Anaconda Python Environment. SIFT should work on Windows, Mac, and Linux as long as there are no problems installing the dependencies on those systems. SIFT is written entirely in Python so it should theoretically work on any platform that python can work on. However, SIFT relies heavily on GPU (video card) processing via PyOpenGL and vispy which may make installation difficult on some platforms and systems.

SIFT currently depends on a version of the vispy library that has not been officially released yet. This version will be released as 0.6.0, but is currently only available on vispy's github repository. The instructions below will install a version of vispy compatible with SIFT.

Developer information can be found [here](developer-info).

System Requirements
-------------------

- Windows >=7 / Mac OS X >=10.10 / Linux >=CentOS7
- 16GB RAM
- 128GB SSD Free Space (SIFT caches data on-disk)
- GPU with 2GB VRAM & OpenGL 3 support (nVidia, Intel, AMD tested)
- Sample datasets may require up to 1TB of storage.

Test systems have included Lenovo W541 (Windows), Retina MacBook Pro, and System76 Linux laptops. You may be able to get by with lower specs, at a performance penalty.


Machine Utilization
-------------------

Here's what to expect from the 1.0 series SIFT:
- 64MB of VRAM used per layer loaded
- 128MB ~ 2GB of workspace needed per 2km ~ 0.5km resolution image
- Initial loading of data will be slower than future loads
- More layers = slower performance

Windows Installer
-----------------

SIFT is available as an executable installer for Windows 7 and above with all dependencies provided. It will create a Start menu entry, and a workspace cache directory in your user folder. 

The workspace can be deleted to recover disk space, though it is used by the File > Open from Cache... and File > Open Recent commands to speed up recently-used layer loading considerably.

The installer (.exe) can be downloaded from our FTP server [here](ftp.ssec.wisc.edu/pub/sift/dist).

Linux Installer
---------------

SIFT is available as an all-in-one tarball (.tar.gz) for CentOS 7+ systems. It can be downloaded from out FTP server [here](ftp.ssec.wisc.edu/pub/sift/dist). Once downloaded the files must be extracted:

    tar -xzf SIFT_1.0.0.tar.gz

This will create a `SIFT` directory. SIFT can then be run by doing:

    SIFT/SIFT

Adding a `-h` will show the available command line options, but the defaults should work in most cases.

If SIFT will not start please ensure that the `LD_LIBRARY_PATH` environment variable is not set.

Mac/OSX Installer
-----------------

SIFT is available as an all-in-one `.dmg` application. It can be downloaded from out FTP server [here](ftp.ssec.wisc.edu/pub/sift/dist). Once downloaded, double clicking on the `.dmg` file should extract the files and present a window with the `.app` application. Drag this your `Applications` folder. Due to Apple application signing restrictions, SIFT must first be run by right clicking on the application icon and choose "Open". After the first time, SIFT can be double clicked like any normal application or added to your Dock.

Installing with Conda
---------------------

SIFT is also made available as a conda package. This first requires installing a conda distribution (Anaconda or miniconda). To do this, first download Anaconda for Python 3 for your platform from [Anaconda's website](https://www.anaconda.com/download/). You don't need admin to install it. After installing Anaconda, create a conda sub-environment specifically for sift and add the conda-forge channel to download the most recent versions of SIFT's dependencies:

    conda config --add channels conda-forge
    # create a environment named 'sift' and install the 'sift' package from larch
    conda create -c http://larch.ssec.wisc.edu/channels/sift -n sift python=3.6 sift
    # activate your new environment ("activate sift" on Windows)
    source activate sift

To run SIFT:

    python -m sift -vvv

Note `-h` can be used to see additional command line options, but the defaults should work in most cases. The `-vvv` above enables DEBUG logging. To reduce the amount of logged output specify less `v` characters or remove the `-vvv` flag entirely.

Development Environment Setup
-----------------------------

To install SIFT in a way that makes collaboration and development easier start by following the conda installation instructions above. This should give you a working environment where you could run the latest release of SIFT. Since you want the development version of SIFT and to see the results of your code changes you'll want to install SIFT from the git repository. First, we need to uninstall the "sift" package we just installed:

    conda uninstall -y sift

If you have not already, clone the SIFT repository and checkout the develop branch:

    git clone git@github.com:ssec/sift.git
    cd sift
    git checkout -t origin/develop

Then run the following to install SIFT in a "development mode" so code changes immediately take effect when running SIFT:

    pip install -e .

Lastly, to run sift run:

    python -m sift -vvv

Note that any new dependencies needed by the development/unstable version of SIFT were likely not installed in the previous steps. Any missing packages can be installed while the conda "sift" environment is active by doing:

    conda install -c http://larch.ssec.wisc.edu/channels/sift <package names>

If you would like to stop using the "sift" conda environment you can run the command below. However, the "sift" environment must be activated each time you want to run SIFT in the future.

    # "deactivate" on Windows
    source deactivate

Note: If you are making changes to Ray Garcia's `goesr` package you will want to also remove `goesr` from the conda environment and install it in development mode similar to sift above.

Development Environment from Scratch [2019-03-12]
-------------------------------------------------

The preferred way to establish a development environment under conda is to install sift itself, which will bring in its dependencies automatically. During some phases of development a conda image may not be available that accurately represents the dependencies, e.g. during the shift from PyQt4+Python3.5 to PyQt5+Python3.7. A recipe for creating an environment from scratch, prior to adding development-mode sift source:

    conda create -n sift37 python=3.7 anaconda
    conda activate sift37
    conda install -c conda-forge PyOpenGL shapely sqlalchemy pyqtgraph pygrib imageio numba pyshp matplotlib pyqt satpy
    conda install -c http://larch.ssec.wisc.edu/channels/sift vispy goesr quamash


Windows 64-bit Training Laptop Setup
------------------------------------

See `install_scripts/win-64/README` in the main repository for building and running a USB drive-based installer for SIFT. These instructions will install the necessary applications to install SIFT and download sample data.