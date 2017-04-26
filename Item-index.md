
# Visible items
## `circle` (or `circ`)

Draws a simple circle.

* ******svg tag:****** circle
* ******style:******
  * `x`, `y`: coordinates of the center (can be edited by a parent element)
  * `offsetx`, `offsety`: additional shift (default: 0,0)
  * `r`: radius (default: 5)
  * `fill`: fill color or `null` for none  (default: white) 
  * `opacity`: opacity of the element (default: 1)
  * `stroke`: stroke color, or copy `fill` value color if `null` (default: black)
  * `stroke-width`: stroke width, or browser default if `null` (default: `null`)
  * `dash`: stroke dash array, e.g. "5,2" for 5pt dash and 2pt gap. Solid line if `null`. (default: `null`)

## `rectangle` (or `rect`)

Draws a simple axis-aligned rectangle.

* ******svg tag:****** rect
* ******style:******
  * `x`, `y`: coordinates of the center (can be edited by a parent element)
  * `offsetx`, `offsety`: additional shift (default: 0,0)
  * `w`, `h`: dimensions (default: 5,5)
  * `fill`: fill color or `null` for none  (default: white) 
  * `opacity`: opacity of the element (default: 1)
  * `stroke`: stroke color, or copy `fill` value color if `null` (default: black)
  * `stroke-width`: stroke width, or browser default if `null` (default: `null`)
  * `dash`: stroke dash array, e.g. "5,2" for 5pt dash and 2pt gap. Solid line if `null`. (default: `null`)




# Structuring items

##  `g`

A group of element (the default internal node).

* ******tag:****** g
* ******style:******
  * `x`,`y`: coordinates

