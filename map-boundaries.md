Map Boundaries
==============

This page describes how coastlines are incorporated in to CSPOV. This is currently in development so this page should change as progress continues.

Dependencies added for this functionality:

 - pyshp
 - GSHHG Shapefiles (see below)

GSHHG Shapefiles
----------------

The [GSHHG](https://www.ngdc.noaa.gov/mgg/shorelines/gshhs.html) (A Global Self-consistent, Hierarchical, High-resolution Geography Database) provides a set of [shapefiles](https://en.wikipedia.org/wiki/Shapefile) that describe various types of map boundaries (coastlines, rivers, lakes, political, etc) and various resolutions. The various levels and resolutions are described [here](http://www.soest.hawaii.edu/pwessel/gshhg/index.html).

Simple MPL Plot
---------------

    import shapefile
    import matplotlib.pyplot as plt

    s = shapefile.Reader("c/GSHHS_c_L1.shp")
    plt.figure()
    for one_shape in s.shapes():
        lons, lats = zip(*one_shape.points)
        plt.plot(lons, lats)
    plt.show()

![simple_shape_plot](https://gitlab.ssec.wisc.edu/rayg/CSPOV/uploads/1f8d715b802352e9d6a88442c1abc624/simple_shape_plot.png)

Natural Earth
-------------

[Natural Earth](http://www.naturalearthdata.com/) needs to be researched as a better solution to GSHHG.
