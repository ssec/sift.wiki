Goal is a modern, easy-to-use, intuitive GUI application that rewards experimentation. 

- Model has Facets representing different (and somewhat orthogonal) ways of manipulating the doc:  ModelAsModeOfAccess, e.g. DocumentAsLayerStack

- Controller is a composition of Behaviors which are individually removable and represent use cases wherever possible: ActivityVerbsDirectObject, e.g. UserDraggingRearrangesLayers


All use cases must be scriptable


# model, workspace, document, view

- Model (document) owns metadata
- Model provides instruction lists e.g. LayerDrawingPlan
- Workspace owns the data
- Workspace determines what part of it goes to the GPU (LayerRepFactory)
- Control has Behaviors which mediate 
- View owns the GPU, and all of the Programs it runs

Adding a file:

