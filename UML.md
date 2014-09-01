A proposed UML model for the interaction-viewer. Feel free to add comments...

I think it is best considered a model of the diagram (the graphical output) not a model of the data. A Link is the graphical representation of one or many interactions, not an interaction itself. Object types contain attributes for the SVG elements that represent it (these attributes not shown in diagram). The Contoller type is also omitted from the diagram.

![UML](http://www.interactionviewer.org/InteractionViewer.png)


I would like to look at Josh's work on the build process in more detail before continuing to move to this model, his work will help tidy things up. Also some code was moved around (in a sensible way) and it might help avoid problems merging if I incorporate those changes first.  