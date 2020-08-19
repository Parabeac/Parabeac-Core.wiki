![Parabeac Alignment Generation Service Animation](https://kindling-sketch.s3.amazonaws.com/parabeac-alignment-generation-service2.gif)

In Flutter, there are only a couple of ways to achieve alignment. We recognized the following as the most common:

* Flex-based layouts
* Padding/margin
* Positioning (Stacks)
* Alignment (Container/Single Child/Visual Node)

Depending on the type of layout to add alignment to we have various services to take the nodes in and apply the alignment information needed.


# Algorithms/Definitions
Before digging into how each node applies alignment, we'll break the general algorithms/definitions below.

### Parallel Alignment
Parallel alignment aligns a layout’s children along the main axis of a layout. So if a layout’s main axis is vertical, we want to apply alignment vertically. There are multiple ways of accomplishing this, our default way of supporting this is through flex-based layouts.

### Perpendicular Alignment
This is the inverse of parallel alignment, if you have a vertical layout, this will apply the alignment horizontally. There are also many ways to do this, but our default way is to use `Padding`.

### Flex-based Layouts
Flex-based layouts is a one-dimensional layout model. Currently, we only support a flex-based layout with the mode `start`. If you don’t know what a flex-based layout, you can learn about it through the Flutter documentation.

### Two-dimensional Alignment (Align)
When a Visual node holds a child, the child likely needs to be aligned. Our default way is to use Flutter's Align widget with the default mode. 

### Two-dimensional Alignment (Stack)
When a Stack holds children, each child uses Flutter's Positioned Widget to align the Layout or Visual nodes. The Positioned system has the top left corner points of 0,0. We apply 2 of the smallest valued properties for `top`,`left`,`bottom`, or `right` of the stack.


# Node Implementations
Now that we know the general definitions/algorithms for alignment, below are what the general nodes use for alignment.

### Columns
* Columns should use two layout algorithms: Parallel Alignment & Perpendicular Alignment. Parallel to align children vertically, & perpendicular to align children horizontally. All children will end up having a Flexible Widget wrap the child because of the parallel alignment. All Flexible widgets will be wrapped with a Padding widget because of the Parallel alignment.
* **Exception/Rule** The column needs to have access to the size of the context to generate the MediaQuery percentage. Otherwise use point values. 

### Rows
* Essentially just the inverse of Columns.

### Stacks
* Stacks use a different layout system. Each child except for the lowest layered child uses a Positioned to position itself. 
* **Exception/Rule** All children that are visual nodes must be aligned using a 2D algorithm with the class Positioned. Point 0,0 in this grid system is the `topLeftCorner` of the Stack. See Two-dimensional alignment (Stack)

### Visual Nodes
* Visual nodes can hold up to (1) children.
* **Exception/Rule**  If the child is a visual node, we must use the Align widget from the flutter for 2D alignment. This alignment system starts with point 0,0 being directly in the center of the parent widget. -1.0 being the min X or min Y, and 1.0 being the max X or max Y. See Two-dimensional alignment (Align)

***

# Upcoming
## Alignment for Plugins
Often times, a plugin converted to Flutter has baked in alignment under the hood. For example, playing with an `AppBar` makes this immediately obvious. When writing a plugin, we must take into consideration what that under the hood implementation is and compensate for it in the alignment service. This means that plugins should have some sort of ability to mess with how the output is, but it is not clear how much control we give to plugins nodes to modify this. For example, App Bars take in 3 properties: leading, middle, trailing. From mild research & understanding, AppBar automatically expands widgets regardless of the size you set the widget. In order to fix this, some sort of Math has to occur to create Padding on the widget to make it the correct size which could theoretically be applied in eggs.