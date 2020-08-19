![Parabeac Interpretation Engine Overview](https://kindling-sketch.s3.amazonaws.com/parabeac-interpretation-engine-overview.gif)

The Parabeac Interpretation Engine has 4 phases. Once we've converted the design files into the Parabeac Design Language format, we can start interpreting them and eventually convert to Flutter. First, we run the Visual Generation Service.

## [Visual Generation Service](https://github.com/Parabeac/parabeac-core/wiki/Visual-Generation-Service)
These are mostly built by a one to one relationship from the Paraebac Design Language into Parabeac Intermediate Nodes. For example, a rectangle in the design language will simply convert to an `InheritedContainer`.


## [Layout Generation Service](https://github.com/Parabeac/parabeac-core/wiki/Layout-Generation-Service)
This service is a bit more interesting, as we break down each group of nodes to be laid out by the layout service. The service takes the first 2 nodes compares them & generates a layout, we grab the next node, compare it to the layout & then the leaves if needed to and continuously traverse the rest of the layer into the laid out tree that we construct.

## [Alignment Generation Service](https://github.com/Parabeac/parabeac-core/wiki/Alignment-Generation-Service)
In Flutter, there are only a couple ways to achieve alignment. We recognized the following as the most common:
* Flex-based layouts
* Padding/margin
* Positioning (Stacks)
* Alignment (Container/Single Child/Visual Node)

Depending on the type of layout to add alignment to we have various services to take the nodes in and apply the alignment information needed.

## Flutter Generation
Each Parabeac Intermediate Node has a generator that is responsible for taking the constructed intermediate node & convert it to Flutter.