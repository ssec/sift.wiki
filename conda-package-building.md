Installation Overview
=====================

The recommended installation method is using Anaconda for Python 3.4. CSPOV can then be installed and updated like other Anaconda packages. However, there is a little extra work to get conda to recognize the project compared to the usual `setup.py` method. We need to:

    1. Create a [custom conda channel](http://conda.pydata.org/docs/custom-channels.html)
    2. Create a [Conda Package](http://conda.pydata.org/docs/building/recipe.html)
    3. Upload our package to the channel
    4. Install the package by pointing conda to the custom channel

Create a Custom Channel
-----------------------

The link above was used to create a custom channel on the SSEC server `larch.ssec.wisc.edu`. The URL that can be specified with conda commands via the `-c` flag is `http://larch.ssec.wisc.edu/channels/cspov`. This URL can be accessed on larch at the path `/var/apache/larch/htdocs/channels`. Note that the conda channels have subdirectories for the platform the package was built for (win-64, osx-64, etc). This platform directory is automatically added by conda when running commands.

Due to the limited testing time of CSPOV some packages have been added to the custom channel with a specific version. These packages would normally be gathered from other more public channels. Most importantly are `pyshp` (available through sci-tools channel) and `vispy`. The `pyshp` package was simply copied from `https://conda.anaconda.org/scitools/win-64` (and /osx-64). The `vispy` package was created at the same time as the CSPOV package using a custom conda recipe (see section below).

When packages are added or updated on the channels the command `conda index /path/to/channel/win-64` should be run for each platform directory that was updated. Since larch does not have a conda environment you can either use sshfs to link to the directory or download the entire channel with rsync and run the index command locally and re-upload the `repodata.json` and `repodata.json.bz2` files. *All* packages must be present in the channel directory when running the index command otherwise conda will not be able to find the packages that existed before.

Create a Conda Package
----------------------

Recipes required to build the conda package are in `conda-recipe/` of the main repository. The most important file is the `meta.yaml` file which tells conda how to build the application and what other metadata to include. Note that there are recipes for `vispy` and `cspov`. The `vispy` recipe uses the github source at a specific commit to produce a package while the `cspov` recipe uses the local CSPOV repository code relative to the recipes. The `vispy` package should only need to be built when a new version of vispy is needed. Developer's should also note the build and install dependencies of the package. In most cases they are the same except that Windows seem to require Cython even for pure python packages.

The `meta.yaml` file should be updated every time a new build is made. Most importantly the `version` should be updated, any dependencies, and if the build is for the same version the `number` value should be updated in the build section and should be reset to 0 on new versions.

Before building packages you must have "conda-build" installed in your conda root environment (it can *only* be installed in the root environment):

    conda install conda-build

To build the CSPOV package run:

    conda conda-build -c http://larch.ssec.wisc.edu/channels/cspov conda-recipe/cspov

The `-c ...` is required for building CSPOV so that it can find the required libraries like `pyshp`. If this command is successful the path to the `.tar.bz2` file it creates will be listed near the bottom. The path is usually something like `C:\Anaconda3\conda-bld\win-64\cspov-...tar.bz2`. This file can then be uploaded to the appropriate platform directory on the larch channel. Make sure to update the index (described in the earlier section). The build should be repeated on any platform that requires it (64-bit Windows and 64-bit OSX).

Note for Windows the easiest thing to do is to use two instances of the "Git Bash" program. The first to set up a port forward (background ssh could probably be done in one terminal):

    ssh -L 7122:larch:22 <user>@ash.ssec.wisc.edu

Then the second to upload the file:

    scp -P 7122 cspov-...tar.bz2 <user>@localhost:/var/apache/larch/htdocs/channels/win-64/

Note you'll still have to update the index in some other way (not sure if there is an easy way to do it directly from Windows).

Installing the Conda Package
----------------------------

The conda package can then be installed on any platform that you've created packages for. To install it run:

    conda install -c http://larch.ssec.wisc.edu/channels/cspov cspov

To update the package later:

    conda update -c http://larch.ssec.wisc.edu/channels/cspov cspov

Other useful flags are `-y` to answer yes to all questions and `-f` to force the reinstall/update even if the package is already installed. The `-f` flag will not update/install dependencies.

Temporary Windows Desktop Scripts
---------------------------------

Hopefully I can find a more automatic way of doing this but for now to make Windows updating and installation easier you need to manually create two scripts (technically shortcuts that run a command). To create a script that runs and already installed CSPOV:

1. Right click on the desktop, go to "New", and choose "Shortcut".
2. For location type:

        cmd.exe "/c activate cspov && python -m cspov && pause && deactivate"

3. Click Next and name the shortcut "Run CSPOV" and click Finish.
4. Double click the icon to run it.

To create a script that updates CSPOV (must be installed already) follow the above steps but for location put:

    cmd.exe "/c activate cspov && conda update -y -f -c http://larch.ssec.wisc.edu/channels/cspov cspov && pause && deactivate"

This update script should then be named `Update CSPOV`.