Each frame in dotPres is structured as tree, where the nodes are called items, where the leaves are "drawable" items such as text or graphics units, and internal nodes are layout items (apply a common translation, style, ... to all children, arrange children in some array, ...)

The root item is a specific "frame" object, with id "root", created with the command `fm.frame()`

Each item has a type and an id. An item matches a string such as `type`, `type#id` or `#id` if the type and/or the id correspond to the indicated. A `bag` is a set of items.

The style of every item, independently of its type comes with `x` and `y` coordinates that places it relatively to its parent. They may be set manually or by the parent if it is a layout item.

* `.append(str, style, data)` adds and returns a child to the current node. `str`can be either a type name or a type followed by `#` and the id. If no id is specified, one is computed automatically (based on the type name and a unique integer). 

* `.up(selector)` returns the closest node that matches `selector`. Returns the parent if `selector` is empty.

* `.then(str, style, data)` has the same effect as `.up().append(str,style,data)`, i.e., add a sibling rather than a child to the current node.

* `.goto(selector)` returns the last node matching `selector` in the whole tree

* `.down(selector)` returns the last node matching `selector` in the subtree under the current node

* `.allNodes(selector)` returns a bag with all nodes matching `selector` in the  subtree under the current node


