Welcome to building py!

look on the right to see the documentation per class.

go to [Setup](https://github.com/3BMLabs/building.py/wiki/Setup) to learn how to setup building py.

to search in code, use this filter:
`BuildingPy*,*single_file.py,docs/usage*,Versie*,example,sandbox`

## Conventions

we are using PEP guidelines:

- class names are PascalCased.
- other (method, function, file, folder, variable) names are snake_cased.
- indentation is 4 spaces per indent.

every variable should have a functional name. so no 'a', 'b', 'i', 'j', 'k' or '_'

we won't use nodes, because they slow things down, are dangerous to use, and can be easily replaced by a checking function in exports. imports should work fine.

module structure:
geometry contains all geometric classes that aren't mathematical concepts, like pointclouds.
abstract contains concept classes.
exchange contains extrenal libraries, we don't include any files from there in the default buildingpy.py

to use a class's own type, we use the name of the class in single apostrofs (').

### properties
properties don't have 'get' in front of them.
does the property not modify the object and doesn't take arguments? then it's marked with @property

### Math conventions
math follows the following conventions:
- rotation is counter-clockwise, PI * 2 is a full rotation. polygon winding order is counter-clockwise
- 2d rotation starts from x 1 y 0, so the angle of x 1 y 0 = 0 and the angle of x 0 y 1 = PI / 2
- matrixes and points multiply from right to left (matrix-last * matrix-first, matrix * point-first)
- we're following the right hand rule for things like axes and the cross product.
- z axis = up, y axis = forward, x axis = right
- color components are ordered in r, g, b, a order.
- statical moment takes y = 0 as origin, and multiplies area with the y coordinate of the centroid.
transform objects to measure statical moment on other orientations.

arrays are x - minor, y - major, z - even more major etc.

2D vectors use X, Y<br>

+X = right<br>
+Y = up<br>
+Z = front<br>

all classes derive from serializable

we don't check types at run time (using isinstance) but rather use try/catch as much as possible.
we denote types as much as possible.
we don't use import *
that way, we can import circularly when needed.

we use names from dynamo in python format, so PolyCurve.ByPoints becomes PolyCurve.by_points.
when there are operators available though, we prefer to use operators, but also provide named functions which just call these operators.