# get

**get** string :: record

#### Definition

Get data from an internet resource. The argument is a string containing a URL. The result is a record representing the response. The purpose of this function is to pass the URLs of JSON objects to the 'data' function.

#### Examples

`get "my.url"`
> `{ "name": "William", "location": "Boulder" }`

`get "foo" "bar"`
> ERROR _Invalid URL._

#### Errors

1. _Invalid URL._

---

Data - Takes in a string specifying a JSON object, an object of the form {goal: num, value: num}, or a list thereof to specify the initial numeric data. All functions, unless otherwise stated, take 'data' or another function that acts on 'data' as a parameter. As such, it should typically be at the end of the expression.

Bar - Sets the type of the graph to display as a bar graph or group of bar graphs. This also sets defaults for the graph size and thickness, if they have not been set already.

Radial - Sets the type of the graph to display as a radial graph or group of concentric radial graphs. This also sets defaults for the graph size and thickness, if they have not been set already.

Size - Takes in a positive number and sets the size of the graph specified. For bar graphs, this sets the length of the graph. For radial graphs, the size of the graph specifies the radius of the outermost graph, with the concentric graphs inside of that area.

Thickness - Takes in a positive number and sets the width of the graph specified. The thickness of each bar is equal, and is determined by this value.

Inner-radius - Takes in a positive number less than the previously specified graph size, and specifies the radius of the innermost graph in radial graphs. This sets the thickness based on the number of graphs to satisfy the desired value.

Gap - Takes in a positive number and specifies the distance between graphs in both bar and radial graphs. In bar graphs, this defaults to a five pixel buffer. In radial graphs, this defaults to the thickness of the graph.

Dividers - Takes in a positive number and displays the graph with the specified number of dividers.

Divider-width - Takes in a positive number and sets the width of the space between dividers accordingly. This fails if the space is too wide for the dividers themselves to fit.

Arc - Takes in a positive number less than 360 and sets the fraction of the specified radial graph, in degrees, to display.

Rotate - Takes in a number in degrees and rotates the specified graph by the same amount.

Animate - Takes in a positive number and sets the specified graph to fill itself in - that is, increase in value to the specified amount - during the given number of seconds. This defaults to zero, resulting in no animation occurring.

Secondary-bar - Sets the specified radial graph to create a secondary, inner bar that displays the remainder of the value given, provided it is over 100%.

Rounding - Takes in a positive number and sets the specified bar graph to have edges rounded with the given radius.

Labels - Takes in a string and sets the specified graph to have labels numerically displaying progress. In the case of bar graphs, the string need only be set to "on". In radial graphs, the string can specify the position of the labels relative to the graph with strings such as "top left", "middle right", or "bottom center". Labels use the same number of decimal places as the initial values given in 'data', though this caps at 4 decimal places.

Fraction - Sets the specified, labelled graph to display progress in the form of the fraction of progress over goal rather than a percentage.

Style - Takes in an object with CSS style parameters and formats the labels of the specified graph accordingly. Use at own risk.

rgb - Takes in three positive numbers below 255 and outputs a color to be used by the color specification functions. This does not require a specified graph, and is typically passed in as a parameter to the aforementioned functions.

rbga - Takes in four positive numbers, the first three below 255, and outputs a color and opacity to be used by the color specification functions. This does not require a specified graph, and is typically passed in as a parameter to the aforementioned functions.

brewer - Takes in a positive number and a string specifying a brewer palette and outputs a list of colors to be used by the color specification functions. The terminology takes a color or set of colors, such as "yellow green" or "orange red". This does not require a specified graph, and is typically passed in as a parameter to the aforementioned functions.

fill - Takes in a color or list of colors and sets the bar color of the specified graph. In the case of a group of graphs, the list of colors is used in order before looping back to the start if there are less colors than graphs.

bar-background - Takes in a color or list of colors and sets the background bar color of the specified graph. In the case of a group of graphs, the list of colors is used in order before looping back to the start if there are less colors than graphs.

opacity - Takes in a positive number and sets the bar opacity of the specified graph. This is used as the default opacity for all graphs that do not have a specified alpha on their colors.

backopacity - Takes in a positive number and sets the background bar opacity of the specified graph. This is used as the default opacity for all graphs that do not have a specified alpha on their background colors.

background - Takes in a single color and sets the background to that color. This is separate from the declaration of the graph itself, unlike most other functions.