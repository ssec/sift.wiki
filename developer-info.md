Developer Info
==============

- Make yourself a feature branch, or a developer branch to work on. Push to gitlab. 
- Branch naming convention is:
  + develop : integration point (DaveH, RayG) for alpha testing
  + master : merge point for shipping versions 
  + feature-_description-of-feature_ : feature implementation
  + bugfix-_description_of_bug_ : bugfixes for specific problems
  + refactor-_description_of_refactoring_ : refactor branch, no function change
- Use "#__" syntax in commit statements to reference tickets. 
- Ray will do merges to develop / master several times a week. Merge requests could be fun.
- Slack channel is https://ssec-dev.slack.com #vertex until we really need a private channel.
- Don't make architectural changes without at least giving Ray the opportunity to stub it out.
- See the [Testing](testing) page for information on sample data and common test cases.

Windows Virtual Machine
-----------------------

If you do not develop on a Windows machine there is a VMWare Virtual Machine available by connecting to `cifs://beans/Users$/davidh/Data/Machines/` via Finder's Connect to Server or other CIFS supported mounting solution. Once you open the virtual machine in VMWare you should be able to activate and update the cspov package with the following commands:

    activate sift
    conda update -c http://larch.ssec.wisc.edu/channels/cspov cspov

