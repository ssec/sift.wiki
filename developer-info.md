Developer Process
=================

- Fork ssec/sift project on github. Point your working copy at that clone.
  + Suggest using 'upstream' remote to ssec/sift, 'origin' to yourgithubuser/sift. 
- Identify or create an issue describing the work to be done.
- Create a "feature-XXXXXXXX", "bugfix-XXXXXXXX", "refactor-XXXXXXXX", or "experiment-XXXXXXXX" branch you'll work on. Branch names should indicate in two to four words the nature of the changes in the branch.
- Write/amend/remove code!
- Don't make architectural changes without at least giving djhoese and rayg-ssec the opportunity to stub it out or otherwise provide preliminary review.
- Test your changes locally.
- Check in your changes and push them to your fork.
  + Preferably using "#__" syntax in your commit messages.
  + Observe OSS best-practices in your git commit messages, with an active summary line followed by details.
- Submit a pull request (PR), identifying djhoese and/or rayg-ssec as reviewers.
- Update your changes in response to feedback, including any PEP8 recommendations from stickler CI.
- Communicate with other devs through Github PR interface, and Gitter.im as needed.
- See the [Testing](testing) page for information on sample data and common test cases.

Windows Virtual Machine
-----------------------

If you do not develop on a Windows machine there is a VMWare Virtual Machine available by connecting to `cifs://beans/Users$/davidh/Data/Machines/` via Finder's Connect to Server or other CIFS supported mounting solution. Once you open the virtual machine in VMWare you should be able to activate and update the sift package with the following commands:

    activate sift
    conda update -c http://larch.ssec.wisc.edu/channels/sift sift