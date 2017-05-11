A presentation with dotPres has the following outline
    
	fm=frameManager([style]);

        fm.frame("First frame title")
           (add contents here)

        fm.frame("Second frame title")
           (add contents here)

        fm.nextOverlay()
           (add contents for an overlay of the second frame)


Each frame content is represented as a tree (very similar to the tree structure of an SVG or HTML element), where the nodes are called **items**. Each item has a type (e.g. a text box, a basic shape, a graph, a graph edge, ...), and a style defining how it should be drawn. Most styles are inherited to the children, thus setting the text color of an inner node (or of the root node, i.e. the frame) will set the color of all the text areas in the subtree.

To add a children to a node, use `.append`  
To add a sibling to a node, use `.then`

     fm.frame("First frame title")
       .append("g")
          .append("circle")
          .then("rectangle")

This creates a type-"g" item (standard internal node, or "group") which contains two children: a circle and a rectangle.

