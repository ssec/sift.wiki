Consider this DEPRECATED as it doesn't represent the actual state of the application. It may be more relevant for version 1.5 or 2.0 of the application, in order to clean up the code.

 

Goal is a modern, easy-to-use, intuitive GUI application that rewards experimentation. 

- Model has Facets representing different (and somewhat orthogonal) ways of manipulating the doc:  ModelAsModeOfAccess, e.g. DocumentAsLayerStack

- Controller is a composition of Behaviors which are individually removable and represent use cases wherever possible: ActivityVerbsDirectObject, e.g. UserDraggingRearrangesLayers


All use cases must be scriptable


# model has workspace, view has GPU, behaviors control use cases between them

- Model (VisDoc) owns metadata and user-created content like enhancement settings
- Model provides instruction lists e.g. LayerDrawingPlan as delegate to View
- Workspace caches the bulk data and can offer different sections of it on demand
- Control has Behaviors which mediate between UI and Model
- View owns the GPU, and all of the Programs it runs
- View has a LayerRepFactory which takes data from workspace with instructions from document to create LayerRep 

Adding a file:
- UserAddsFileToDoc behavior is activated and presents a dialog
- Dialog offers preview information enough for user to decide what to load
- UAFTD adds file and layer specification to VizDoc
- VizDoc tells Workspace to ingest the file and return a coarse image
- Workspace returns when a coarse representation is available, and queues background loading of image pyramid (which will then cause a signal back to the document)
- VizDoc has 
