How to create datasets for SIFT.

I do this on iris with scripts that Dave Hoese put together, and it worked nicely in September/October 2016

(1)	You have to find the data from Himawari – the data aren’t available forever.  You can request data older than 3 months, but isn’t it easier to grab it when it’s there.  The data sits here:  /fjord/awg/ait/dc/jma/himawari08/ahi/  -- and then there are plenty of subdirectories, one for each image time, so every 10 minutes.  For example, the 0700 UTC imagery from Oct 12th is:  /fjord/awg/ait/dc/jma/himawari08/ahi/2016/2016_10_12_286/0700

(2)	There’s a script available:  hsd2nc2km_iris.bash .  This is in my directory on iris, i.e., /home/scottl/hsd2nc2km_iris.bash – the data gathering is invoked in this way:
a.	for t in 0000 0100 0200 0300 0400 0500 0600 0700; do sbatch hsd2nc2km_iris.bash "/fjord/awg/ait/dc/jma/himawari08/ahi/2016/2016_09_12_256/${t}/HS_H08_20160912_${t}_B@@_FLDK_R@@_S@@@@.DAT"; done
b.	This will get data at 0000, 0100, 0200, … , 0700 on 12 September 2016.  You could specify an individual band if you want:  B@@ would become B08, for example, for band 8.
c.	Before this runs, you need to specify, in the bash file, the out directory.  These should be on a file system with room – the data created can consume a lot of space.  And there are paths to python, etc., that work now, but these may change with time.

(3)	Another script transforms the netCDF files created above (with hsd2nc2km_iris.bash) .  There’s an input directory – that should be the same as the output directory in the .bash file in (2).   An output file needs to be specified.   Another set of input required is the name of the files that are in that input directory, and that file can be generated this way:   ls -1 /odyssey/scratch/scottl/outdir/ > ~/sift_netcdfs_1.txt ;  /odyssey/scratch/scottl/outdir/ was the clean output directory into which the hsd2nc2km_iris file wrote.    You need to know how many files there are (piping the listing into the unix command wc can do that).

(4)	sbatch --array=1-128 sift2_geotiff_creation.sbatch /home/scottl/sift_netcdfs_1.txt  .  There are 128 file names in the sift_netcdfs_1.txt file.
