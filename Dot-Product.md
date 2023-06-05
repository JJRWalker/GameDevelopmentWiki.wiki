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
Using dot product you can get a vector as if it were reflected of the surface.
```
float Dot = sqrtf((v1.x * v2.x) + (v1.y * v2.y) + (v1.z * v2.z));

vec3 OutVector = InVector - (2.0f * Dot * SurfaceNormal)
```