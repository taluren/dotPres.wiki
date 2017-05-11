# Usage

The recommended usage is any of the following:

    .write("regular string here")

    .write` short text content here. No need to escape backslashes. `

    .write` 
    multi-line text content here. 
    No need to escape backslashes.
    `
Note that so far, there is no text wrapping implemented  (any line of text will be drawn in a single line, independently of the container's dimensions).

## itemize/enumerate

A line is interpreted as follows

    [bullet code]|[main text]

where `[bullet code]` represents the amount of indent (computed as a function of the number of characters in the code) and any bullet/numbering that needs to be applied.

Examples of `[bullet code]`
* `-` draw a simple dash
* `.` draw a bullet
* `o` draw an empty bullet
* `1` number the items with digits. The counting is done automatically (only use `1` for each item)
* `a` number the items with a, b, c... The counting is done automatically 
* `A` number the items with A, B, C... The counting is done automatically 
* `i` number the items with i, ii, iii, iv, ... The counting is done automatically
* `I` number the items with I, II, III, IV, ... The counting is done automatically
* any other character: draw this character with "bullet style" (given size and color)

A line without `[bullet code]` and `|` will have the same indent as the previous line (or none for the first line), and no bullet drawn.

Note that a line starting with `|` will have no indent, and all bullet counts are reset


## arrays

A paragraph is always interpreted as belonging to an array. Use character `&` to go to the next cell to the right, and `//` (note the inversed direction compared to latex) to go to the first cell in the next row.

## math

Any substring surrounded by `$...$`  will be interpreted as a math formula, and parsed through MathJax

## block

A block is defined with the following syntax: `\[commands] # [id] { [contents] }`

- `commands`: a comma-separated list of commands of the following form:
  - style commands: `color:blue`, `weight:bold`, `size:15`. Some shortcuts are possible use `bold` or `textbf` alone, a number for the size.
  - `array` create an array here with left-aligned, tight-width columns
  - `array:cols` create an array here with columns as specified by cols 
  - `box` create a simple `g` item which may used to place contents
 
## comments

An unescaped `%` is interpreted as a comment, and the rest of the line is ignored.







