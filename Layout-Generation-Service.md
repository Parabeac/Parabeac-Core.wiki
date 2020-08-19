![Parabeac Layout Generation Service Animation](https://kindling-sketch.s3.amazonaws.com/parabeac-layout-generation-service.gif)

This service is a bit more interesting, as we break down each group of nodes to be laid out by the layout service. The service takes the first 2 nodes compares them & generates a layout, we grab the next node, compare it to the layout & then the leaves if needed to and continuously traverse the rest of the layer into the laid out tree that we construct.
****
There are 3 main layouts that are composed of different rules, rules that dictate if two nodes satisfy a particular layout or it doesn't. However, each layout also contains its own sets of exceptions. Exceptions are just special cases that should satisfy the layout's rules under special conditions that are described in the exception.

### **Rules**
Each layout is going to contain its own specific set of rules. For example, the stack has a specific test that looks if the two nodes are overlapping each other.

|Layout Rules ||
|---|---|
| OverlappingNodesLayoutRule  |Checks if two nodes are being overlapped on top of each other.
|  VerticalNodesLayoutRule |Checks if two nodes are overlapping in their vertical axis.
| HorizontalNodesLayoutRule  |Checks if two nodes are overlapping in their horizontal axis.
| HorizontalNodesLayoutRule  |Checks if two nodes are overlapping in their horizontal axis.

### **PostConditionRules**
Post Condition rules are just like regular rules, except that they run in the entire tree once it has been processed by the Layout Generation Service. This is useful when you want logic that manipulates the layout in the tree. For example, the `ContainerConstraintRule` is going to constraint each of the layouts in a container. This is to give the layouts a fixed size on the screen without expanding.

### **Exceptions**
Exceptions are those special cases where two certain nodes should inside of a specific layout. At the moment we only two exceptions:

|Layout Exceptions ||
|---|---|
| ColumnOverlappingException  |If the first node is overlapping the second node in the horizontal axis and its a layout but not a stack, then add it to the column layout.
|  RowOverlappingException |If the first node is overlapping the second node in the vertical axis and its a layout but not a stack, then add it to the row layout.

### **Layouts**
Each of the layouts is going to be composed of their own unique set of rules and exceptions. These rules and exceptions are the ones that make the algorithm described below work, they dictate what nodes should be absorbed by the layout and what others are except.

|Layout Exceptions | Rules                   |Exceptions|
|------------------|:------------------------|---------:|
| Column  | VerticalNodesLayoutRule | ColumnOverlappingException
|  Row |HorizontalNodesLayoutRule|RowOverlappingException
|  Stack|OverlappingNodesLayoutRule|N/A


### **Layout Service Algorithm**
It works as follows:

1. We are going to Grab the **N** and **N + 1** nodes from the tree
2. Compare the nodes with all the rules of the layouts (each layout is composed of their own set of layout rules)
3. If the two nodes satisfy the rules of a particular layout, we have to place the two nodes inside of that layout.
4. First, if one of the nodes is of the same type as the satisfying layout, we place the remaining node inside of the layout.
5. Else, if none of the nodes are of the type of the satisfying layout, we generate the layout and place both of the nodes inside.
6. When either of the nodes or both of the nodes is added to a layout, we are going to repeat the process starting from *step 1* on the children of that layout.
7. Once the nodes have become children of the generated Layout **L**, then we continue and grab Node **N + 2** from the tree. We are going to repeat the process from *step 1*, this time through two nodes are going to be Layout **L** and node **N + 2**.
8. Run the post condition rules in the entire tree.