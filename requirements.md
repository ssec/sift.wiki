# Jordan Gerth's customer requirements

- Load full disk and sectorized images and products from a local
  file system in at least one of the CSPP-Geo output formats for
  Himawari and GOES-R.
- Remap imagery and products from a native projection to a
  user-defined Polar Stereographic, Lambert Conformal, and Mercator
  domain.  This domain may be smaller or larger than the available data.
- Switch between bands for a single time using the up and down
  arrow keys.  The left and right arrow keys should allow the user to
  manually control the loop.
- Loop at least twelve images, and allow the user to define the
  number of images they wish to have in the loop, and load a loop with
  that number of images in ten seconds
- Progressively disclose imagery at a higher resolution (up to the
  instrument specification) following user zooming and panning.
- Provide sample values for the nearest pixel to the cursor if the
  user wishes to interrogate an image or product.
- Allow for the addition and removal of political and geographical
  boundaries.
- Layer one or more numerical weather prediction model analysis
  fields on top of an image or an image loop as a labeled contour plot.
- For a single image, produce a scatterplot for two bands, or one
  band and the layered model field, either for all collocated pixels in
  the frame, or a user-defined region of collocated pixels.
- For the loop of a band, produce a time series graph for a
  user-selectable point that should be comparable with time series for
  other bands.
- Composite three bands or band differences into a Red-Green-Blue
  (RGB) image.
- Run on Windows 8 or Mac OS X.



# RayG's commentary on mission
- FAST: interact with 22000x22000xRGBx12stepx16band imagery transparently for scrolling, zooming, projection, animation
- BEAUTIFUL: Adjustable color ranges, truecolor, user-defined filters, attractive and modern UI
- INTUITIVE: Users should be able to interact with the software with minimal learning curve
- SCIENTIFIC: Probes and cursors and scatter plots should be easy; printable image exports
- EXTENSIBLE: Solid and modular, run in pieces or compose big functionality, scripting capability
- OPEN: Additional data formats can be added by users without changing code, in an afternoon, in a language of their choosing. 
- PORTABLE: Must run on Mac, Windows8, optionally Linux (Mint/Ubuntu/CentOS) systems that are at least 3 years old. Extra credit for iOS/Android.
- EFFICIENT: Must run on systems having 4G of RAM and a low-end GPU while still being responsive
- CONNECTED: Data can come from the network using helpers; Users should be able to exchange what they've created easily, including community support via a wiki

