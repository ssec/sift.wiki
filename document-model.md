# Basics

There are two document types: a primary visualization document, and a user preferences document. 
Entities can be copied between them, or between multiple documents, preferably including copy and paste.

# VizDoc: Visualization document
- has an ordered stack of Layers the user can manipulate
- has zero or more Datasets, which the Layers represent using view-side LayerRep objects
- has zero or more Shapes, which select spatial areas
- has zero or more Probes, which provide analysis of Dataset selected by a Shape
 
# Dataset
- may be actual (backed by an imported data file/s) or virtual
- virtual dataset is likely to be calculated from one or more actuals or virtuals, and cached
- typically represented with a flat file in the Workspace, a transient disk area owned by app

# Layer
- has one or more LayerRep(resentation) objects which make the data visible
- has a visible/invisible toggle
- has an animation order value (0 for not animated, 1+ for part of animation cycle)
- may be Raster (x-y imagery), Vector (e.g. political boundaries), Profile (sparse 3D data)
- may be locked to Geography or to Screen (overlays)
- may be active (user can manipulate directly) or passive (manipulated in tandem with another layer)
- may have enhancement/s which translates the data to the screen: colorbar, sqrt, log, formula
- may have projections which translate coordinates to visualization space


# Shape
- a geographic area (for starters Shapely-compatible wkt/wkb) which the user has selected
- represented for raster Dataset space as a mask against all or part of the Dataset, for Probe purposes

# Probe
- is the configuration of a tool (possibly an external helper process) which provides information about the contents of a Dataset or Datasets being selected by a Shape
- has zero or one ProbeRep which performs the calculations desired and updates the GUI. ExtProbeRep is an external process providing HTML, HTMLProbeRep sends HTML to a probe panel, MatplotlibProbeRep uses Matplotlib in a panel, VispyProbeRep uses Vispy canvas.




