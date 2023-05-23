# Installation Guide

**DEPRECATED**: See https://sift.readthedocs.io/en/latest/index.html

The following sections describe how to install SIFT and its dependencies using the Anaconda Python Environment. SIFT  works on Windows, Mac, and Linux, but depends on many complex libraries and relies heavily on GPU (video card) processing via PyOpenGL and vispy which may make installation difficult on some platforms and systems.

SIFT is distributed as an all-in-one application or bundle installation. It can also be installed as a python library called "uwsift". See the below sections for instructions on how to install SIFT.

## System Requirements

- Windows >=7 / Mac OS X >=10.10 / Linux >=CentOS7
- 16GB RAM
- 128GB SSD Free Space (SIFT caches data on-disk)
- GPU with 2GB VRAM & OpenGL 3 support (nVidia, Intel, AMD tested)
- Sample datasets may require up to 1TB of storage.

Test systems have included Lenovo W541 (Windows), Retina MacBook Pro, and System76 Linux laptops. You may be able to get by with lower specs, at a performance penalty.


## Machine Utilization

Here's what to expect from the 1.0 series SIFT:

- 64MB of VRAM used per layer loaded
- 128MB ~ 2GB of workspace needed per 2km ~ 0.5km resolution image
- Initial loading of data will be slower than future loads
- More layers = slower performance

## Application and Bundle Installation

### Windows Bundle

SIFT is distributed as a compressed `.zip` archive with all dependencies provided internally. The bundle (.zip) can be downloaded from our FTP server [here](ftp://ftp.ssec.wisc.edu/pub/sift/dist). Once downloaded and the zip file extracted, the file `SIFT.bat` can be double clicked to start SIFT.

By default SIFT caches files in a "workspace" located
at the user's
`/Users/<User>/AppData/Local/CIMSS-SSEC/SIFT/Cache/workspace` directory.
Configuration files for the application are stored in the user's
`/Users/<User>/AppData/Roaming/CIMSS-SSEC/SIFT/settings` directory.

Note that prior to version 1.1.2 SIFT was released with a Windows Installer Wizard to ease installation. This wizard has been removed due to complications maintaining it.

### Linux Bundle

SIFT is available as an all-in-one tarball (.tar.gz) for CentOS 7+ systems. It can be downloaded from our FTP server [here](ftp://ftp.ssec.wisc.edu/pub/sift/dist). Once downloaded the files must be extracted:

    tar -xzf SIFT_1.1.2.tar.gz

This will create a `SIFT` directory. SIFT can then be run by doing:

    SIFT/SIFT.sh

Adding a `-h` will show the available command line options, but the defaults should work in most cases.

If SIFT will not start please ensure that the `LD_LIBRARY_PATH` environment variable is not set.

SIFT will cache files in a `~/.cache/SIFT` directory and configuration
files in a `~/.config/SIFT` directory.

Note: In earlier versions of SIFT the main script was called "SIFT" and not "SIFT.sh".

### Mac/OSX Bundle

SIFT is available as an all-in-one `.tar.gz` bundle. It can be downloaded from out FTP server [here](ftp://ftp.ssec.wisc.edu/pub/sift/dist). Once downloaded, double clicking on the `.tar.gz` file in Finder should extract the files and create a new folder named "SIFT_X.Y.Z" where "X.Y.Z" is the version of SIFT that was downloaded. Double click this new folder to open it and then double click "SIFT.command" to start SIFT.

SIFT will cache files in a `~/Library/Caches/SIFT` directory and configuration
files in a `~/Library/Application Support/SIFT` directory.

Note: In earlier versions SIFT was released as a ".dmg" archive that could be installed in Applications. Due to difficulties maintaining this is no longer offered, but is being worked on.

## Python Package Installation

SIFT can be installed and run in a python environment with the same
functionality as the application and bundle installations. SIFT can be installed
with pip (PyPI) and with conda via the conda-forge channel. The SIFT team
recommends using the conda installation method due to some of the more
complex dependencies that SIFT has.

### Installing with Conda

SIFT is also made available as a conda package. This first requires installing a conda distribution (Anaconda or miniconda). To do this, first download Anaconda for Python 3 for your platform from [Anaconda's website](https://www.anaconda.com/download/). You don't need admin privileges to install it. After installing Anaconda, create a conda environment specifically for SIFT:

Starting with version 1.1, SIFT can be installed from the conda-forge conda
channel. It is recommended that a separate conda environment be made
specifically for working with SIFT. SIFT can be installed during environment
creation by doing:

```bash
conda create -n sift_env -c conda-forge --strict-channel-priority python=3.7 uwsift
```
    
Where `sift_env` is whatever you want to name your environment. You can then
activate your environment by running:

```bash
conda activate sift_env
```

See the "Running from the python package" section below to learn how to run
SIFT.

Alternatively, if you'd like to install SIFT in an existing conda environment, first activate
your conda environment and then run:

```bash
conda install -c conda-forge uwsift
```

### Installing with pip

Starting with version 1.1, SIFT can be installed with `pip` in a normal python
environment. To install it run:

```bash
pip install uwsift
```

### Running from the python package

To run the normal SIFT GUI run the following from the command line:

```bash
python -m uwsift
```

Note that if running from a conda environment, the environment *must* be activated before running the above command.

Append the `-h` flag to the above call to see the available command line
options. The python library will cache data and store application settings
in the same locations that the application installations do (see above).

## Developer Installation

If you'd like to contribute to SIFT or work with the current in-development version
you can install SIFT from its source code. See the [Contributing page](https://github.com/ssec/sift/wiki/Contributing)
for more information.

## Windows 64-bit Training Laptop Setup

See `install_scripts/win-64/README` in the main repository for building and running a USB drive-based installer for SIFT. These instructions will install the necessary applications to install SIFT and download sample data.