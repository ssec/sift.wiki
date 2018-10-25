Installation Overview
=====================

Before creating a conda package for SIFT you must install SIFT in a development environment on the system you plan to build the conda package for. The conda package must be built separately on each platform (OSX, Linux, Windows). In the future this may not be needed as conda adds better handling of dependencies to the "noarch" package style. See the [Installation instructions](installation-guide) for creating a development environment. The rest of this document will describe how to:

1. Create a [custom conda channel](http://conda.pydata.org/docs/custom-channels.html)
2. Create a [Conda Package](http://conda.pydata.org/docs/building/recipe.html)
3. Upload our package to the channel
4. Install the package by pointing conda to the custom channel

Create a Custom Channel
-----------------------

SIFT is currently hosted from a custom conda channel. This channel already exists as `http://larch.ssec.wisc.edu/channels/sift` and can be specified in conda commands with the `-c` flag. This step can be skipped unless something must be changed.

The link above was used to create a custom channel on the SSEC server `larch.ssec.wisc.edu`. This URL can be accessed on larch at the path `/var/apache/larch/htdocs/channels`. Note that the conda channels have subdirectories for the platform the package was built for (win-64, osx-64, linux-64, noarch, etc). This platform directory is automatically added by conda when running commands.

The SIFT team also puts any dependencies that are not available on public channels in to this custom conda channel.
When packages are added or updated on the channels the command `conda index /path/to/channel/win-64` should be run for each platform directory that was updated. The server "larch" does not have a system-level conda environment, but one was added under David Hoese's account (davidh). The command has also been wrapped in a script and can be run on larch by doing `~davidh/bin/update_sift_index.sh`. This will execute the index command for all platforms.

Create a Conda Package
----------------------

Recipes required to build the conda package are in `conda-recipe/` of the main repository. The most important file is the `meta.yaml` file which tells conda how to build the application and what other metadata to include. Note that there are recipes for `vispy` and `sift` and any other dependencies that may be needed by SIFT. The `vispy` package and any other dependencies that are needed by SIFT should only need to be built when a new version of those packages is needed.

Before building packages you must have "conda-build" installed in your conda root environment (it can *only* be installed in the root environment) and make sure conda is up to date:

    conda install -n base conda-build
    conda update -n base conda

You will also want to have PyInstaller installed with the most recent version:

    pip install git+https://github.com/pyinstaller/pyinstaller.git@develop

PyInstaller is configured for SIFT in the `sift.spec` file in the repository.

The version of SIFT should be updated with (specify -h to see available options):

    python setup.py bump -h

After the changes done by this command have been committed and pushed you can build the conda package. Make sure to run "git pull" on any other platforms to make sure you have these changes. All of the build steps for SIFT have been scripted and are available in the repository as `build_release.py`. On most machines you can run the following with your "sift" environment active:

    python build_release.py --no-conda-upload --no-installer-upload

This will build the conda package and place it in `dist/{platform}` and create the installer file in `dist/`. If the flags above are not specified then the script will try to SCP the installer to the "bumi" server and the conda package to the "larch" server. The destinations for these can be customized with environment variables (see the script source code for details). Remember to run the `~davidh/bin/update_sift_index.sh` on larch to re-index the conda channel.

Special Note about Windows
--------------------------

Creating the installer on Windows requires the Inno Setup tool. It can be installed from: http://www.jrsoftware.org/isdl.php

The `build_release.py` script will call Inno Setup to create the Windows Wizard. The resulting .exe will be put in `sift/sift_inno_setup_output`. This installer .exe is configured in the `sift.iss` file in the repository.