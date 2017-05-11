# Box model of an object

## `i.box.actual` 
Represents the bounding box of the item as its parent see it. 
- `.width` and `.height` are the dimensions
- `.x` and `.y` is the offset between the center of the bounding box and the origin (`style.x`, `style.y`) of the item

Several  values for `.type`:
- `"real"` (for basic shapes: circles, ...) it is the bounding box of the corresponding svg object
- `"children"` (for structure shapes g,...) it is the smallest rectangle containing all its children boxes
- `"outside"` for "out-of-flow" elements: is contains only zeroes

Fine tuning:
- `.typeX` and `.typeY` may be used to have a different behavior in x and y
- setting the item's `style.width` and/or `style.height` overrides any other type. The corresponding `x` and/or `y` offset defaults to 0, unless `style.alignX` or `style.alignY` are set.

## `i.box.container` 

Represents a parent-defined box in which the item should contain itself

A `.width` or `.height` of `null` indicates that the item should take as little space as possible in this dimensions.

Several values for `.type`:
- `"inherit"` copy the parent's container box
- `"tight"` set the `width` or `height` to `null`

Fine tuning:
- `.typeX` and `.typeY` may be used to have a different behavior in x and y
- setting the item's `style.width` and/or `style.height` overrides any other type. The corresponding `x` and/or `y`  offset always defaults to 0.

The layout manager (in `vector`s, `array`s, ...) sets the dimensions of its children elements (as well as its `x` and `y`)

## `i.box.bg`

This defines the dimensions of the rectangle in which the background or the border may be drawn

- `.use`: may be `"actual"` or `"container"`: copy the corresponding box.
--  if `.use` is set to container and the container box dimension is null: use the actual box instead for this dimension
