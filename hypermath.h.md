This file provides differential geometric functions related to the hyperboloid model of hyperbolic space.
This file is header-only (is this a bad idea?).

## dist

Calculates the distance between two points.

## exp

Calculates the image of a tangent vector under the exponential map.
The tangent vector is passed as a pair (base point *basepoint*, vector part *direction*).

## expinv

Calculates the image of the point *target* under the inverse of the exponential map at the point *basepoint*. 

## translation0

Calculates the translation that will map the origin (0,0,0,1) to the point *target*.
Transformation is returned as a matrix.

## translation0inv

Calculates the inverse of the transformation in *translation0*.

## translation

Calculates the translation that will map the point *source* to *target*.
Transformation is returned as a matrix.

## correct_point

Maps a point of four-dimensional Euclidean space to the hyperboloid by changing its *w*-coordinate.
This is a naive method to get points back on the hyperboloid that have wandered off due to rounding errors.
