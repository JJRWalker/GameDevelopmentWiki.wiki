## Linear Interpolation
Linear interpolation between two values can be calculated using the following equation
```
result = ((1 - t) * v0) + (t * v1);
```

This will give you a value between two values based on a percentage from 0.0 to 1.0

### Interpolating vectors
To interpolate between two vectors or points you can take the equation above and just apply it to each of the x, y, and z values like so
```
vec3 result;
result.X = ((1 - t) * v0.X) + (t * v1.X);
result.Y = ((1 - t) * v0.Y) + (t * v1.Y);
result.Z = ((1 - t) * v0.Z) + (t * v1.Z);
```
This interpolation can be used for any decimal value that you want to generate between two numbers.