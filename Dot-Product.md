# Dot Product Vector Relationships

The dot product between two vectors can tell you a lot about the vectors in question, and how they are related to one another.

The dot product of two normalised vectors will give you a value between -1 and 1.

|  dot  |  angle (degrees)  |
|---|---|
|  0   |  90  |
|  -1  |  180  |
|   1  |   0    |

### Are they perpendicular?
If the dot product of two vectors is exactly 0 then they are perpendicular.

### Are they parallel?
If the dot product of two vectors is exactly 1 or -1 then they are parallel.

### Which direction of rotation is it?
If they fall between the values -1 and 1 you cannot tell exactly which way the vector is rotating without using a cross-product-like calculation.

```
if (v1.y * v2.x < v1.x * v2.y)
{
    clockwise
}
else
{
    counter-clockwise
}
```

### Reflect a vector given a surface normal
Using dot product you can get a vector as if it were reflected off the surface.
```
float Dot = sqrtf((v1.x * v2.x) + (v1.y * v2.y) + (v1.z * v2.z));

vec3 OutVector = InVector - (2.0f * Dot * SurfaceNormal)
```
#### why?
Dot Product tells us how close the two vectors are to facing the same direction.
This means our surface normal is being scaled by how close these two vectors are.
Because the surface normal and InVector are always facing away from each other, our normal is being scaled negatively (pointing in the same direction away from the plane as our InVector).
Multiplying this by 2 ensures that our normal is far enough away so that when we subtract it from our in vector. We get the correct OutVector and the same angle between our original normal and our OutVector.

