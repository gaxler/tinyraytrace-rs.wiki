## How I imagine it?
A ray is a line, so projecting the center of the sphere onto a line can tell us if the line intersect with the sphere. If the distance to the projection is `<= radius`, we know that ray and sphere intersect.

![source: http://www.lighthouse3d.com/tutorials/maths/ray-sphere-intersection/](https://i1.wp.com/www.lighthouse3d.com/wp-content/uploads/2011/03/raysphere3.gif?w=343)

## How it is in the code?
[ray-sphere intersection func](https://github.com/ssloy/tinyraytracer/blob/a9a1d11af287f4473eafa70f8bef160799c9bc64/tinyraytracer.cpp#L26)
