
# Basic shapes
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

## `path`

Draws a curve or polygon
* ******svg tag:****** path
* ******style:******
  * `x`, `y`: coordinates of the origin (can be edited by a parent element)
  * `d`: path description (see svg spec.)
  * `fill`: fill color or `null` for none  (default: white) 
  * `opacity`: opacity of the element (default: 1)
  * `stroke`: stroke color, or copy `fill` value color if `null` (default: black)
  * `stroke-width`: stroke width, or browser default if `null` (default: `null`)
  * `dash`: stroke dash array, e.g. "5,2" for 5pt dash and 2pt gap. Solid line if `null`. (default: `null`)

## `svgimage`

Adds an image element in the svg tree. Should not be used or edited directly, use `image` instead

## `image`

Draws an image from an external file.

* ******svg tag:****** g + image
* ******style:******
  * `x`, `y`: coordinates of the center (can be edited by a parent element)
  * `width`, `height`: fixed dimensions, or null otherwise (default: null). 
  * `maxWidth`, `maxHeight`: upper-bounds on the dimensions (default: 350,250)
  * `scale`: scale factor (applies after image dimensions are computed), null or 0 is interpreted as no scaling (default: null)
  * `rotate`: rotation angle around the center (default: 0)
* **method:** 
  * `i.url(link)`: loads the image from the given link
* **behavior:**
  * dimensions are a priori computed wrt. the image's own dimensions
  * if one of `width` or `height` is set: scale up or down the image to fit the dimension
  * if both `width` and `height` are set: deform the image to given dimensions
  * if none are set: scale down the image to fit within `maxWidth` and `maxHeight`


# Text items


## `writer`
Print paragraphs

* ******svg tag:****** g
* ******style:******
* **methods:**
  * `i.write(str)`: prints string `str` at the end of the paragraph. See [[Text format]] for styling/array/... syntax.


## `svgtext`

Adds a simple svg text box. There are two options:
* without children: one-liner, set the text with `text` style attribute
* with `tspan` children: the text style is ignored

* ******svg tag:****** text
* ******style:******
  * `x`, `y`: coordinates of the starting point (can be edited by a parent element)
  * `text`: text contents when there is no included `tspan`
  * `color`: text color (default: black) 
  * `size`: font size
  * `font`: font family name, e.g. "serif", "sans", ...
  * `weight`: font weight, e.g. "bold"
  * `cursor`: cursor shape when hovering the text (default: pointer)
  * `select`: boolean: is text selectable? (default: none)


## `tspan`

Adds an svg `tspan` element, i.e. a span of text within an actual `text` element. 

* ******svg tag:****** tspan
* ******style:******
  * `dx`, `dy`: relative coordinates of the tspan wrt. the end of the previous one (see svg spec.)
  * `color`: text color (default: black) 
  * `size`: font size
  * `font`: font family name, e.g. "serif", "sans", ...
  * `weight`: font weight, e.g. "bold"





# Structuring items

##  `g`

A group of items (the default internal node). all children coordinates are given relatively to the origin.

* ******svg tag:****** g
* ******style:******
  * `x`,`y`: coordinates of the origin (default: 0,0)

##  `transform`

Same as `g`, with additional transformation properties. Should only be used when necessary, since the bounding-box is harder to compute.

* ******svg tag:****** g
* ******style:******
  * `x`,`y`: coordinates of the origin (default: 0,0)
  * `scale`: scale factor of the contents, null or 0 is interpreted as no scaling (default: null)
  * `rotate`: rotation angle around the origin (default: 0)


##  `vector` or `verticalVector`

Arrange children in a vertical array.

* ******svg tag:****** g
* ******style:******
  * `x`,`y`: coordinates of the center (default: 0,0)


##  `horizontalVector`

Arrange children in a horizontal array.

* ******svg tag:****** g
* ******style:******
  * `x`,`y`: coordinates of the center (default: 0,0)

## `array`
arrange items in an array

* ******svg tag:****** g
* ******style:******

#Graph-related items
## `graph`
Draws a graph

* ******svg tag:****** g
* ******style:******







