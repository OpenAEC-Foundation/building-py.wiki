Represents a 3D vector with x, y, and z coordinates.

### Constructor

#### `__init__(self, x, y, z)`

Initializes a new Vector3 instance with the given x, y, and z coordinates.

- `x` (float): X-coordinate of the vector.
- `y` (float): Y-coordinate of the vector.
- `z` (float): Z-coordinate of the vector.

---

### Methods

- `__str__(self) -> str`: Converts the vector to its string representation.
- `sum(vector_1: Vector3, vector_2: Vector3) -> Vector3`: Adds two vectors element-wise.
- `diff(vector_1: Vector3, vector_2: Vector3) -> Vector3`: Subtracts two vectors element-wise.
- `scale(vector: Vector3, scale_factor: float) -> Vector3`: Scales a vector by a given factor.
- `dot_product(vector_1: Vector3, vector_2: Vector3) -> float`: Computes the dot product of two vectors.
- `cross_product(vector_1: Vector3, vector_2: Vector3) -> Vector3`: Computes the cross product of two vectors.
- `normalize(vector: Vector3) -> Vector3`: Normalizes a vector (converts it to a unit vector).
- `angle_between(vector_1: Vector3, vector_2: Vector3) -> float`: Computes the angle between two vectors in degrees.

### Documentation

---

#### `__str__(self) -> str`

Converts the vector to its string representation.

Returns:
(str): String representation of the vector.

#### Example usage:

```python
output = Vector3(0, 1, 2)
# Vector3(X = 0.000, Y = 1.000, Z = 2.000)
```

---

#### `sum(vector_1: Vector3, vector_2: Vector3) -> Vector3`

Adds two vectors element-wise.

#### Parameters:
- `vector_1` (Vector3): First vector.
- `vector_2` (Vector3): Second vector.

Returns:
(Vector3): Sum of the two input vectors.

#### Example usage:

```python
vector_1 = Vector3(19, 18, 17)
vector_2 = Vector3(8, 17, 1)
output = Vector3.sum(vector_1, vector_2)
# Vector3(X = 27.000, Y = 35.000, Z = 18.000)
```

---

#### `diff(vector_1: Vector3, vector_2: Vector3) -> Vector3`

Subtracts two vectors element-wise.

#### Parameters:
- `vector_1` (Vector3): First vector.
- `vector_2` (Vector3): Second vector.

Returns:
(Vector3): Difference of the two input vectors.

#### Example usage:

```python
vector_1 = Vector3(1, 42, 9)
vector_2 = Vector3(2, 32, 4)
output = Vector3.diff(vector_1, vector_2)
# Vector3(X = -1.000, Y = 10.000, Z = 5.000)
```

---

#### `scale(vector: Vector3, scale_factor: float) -> Vector3`

Scales a vector by a given factor.

#### Parameters:
- `vector` (Vector3): The vector to be scaled.
- `scale_factor` (float): The factor by which to scale the vector.

Returns:
(Vector3): Scaled vector.

#### Example usage:

```python
vector_1 = Vector3(19, 18, 17)
scale_f = 9
output = Vector3.scale(vector_1, scale_f)
# Vector3(X = 171.000, Y = 162.000, Z = 153.000)
```

---

#### `dot_product(vector_1: Vector3, vector_2: Vector3) -> float`

Computes the dot product of two vectors.

#### Parameters:
- `vector_1` (Vector3): First vector.
- `vector_2` (Vector3): Second vector.

Returns:
(float): Dot product of the two input vectors.

#### Example usage:

```python
vector_1 = Vector3(19, 18, 17)
vector_2 = Vector3(8, 17, 1)
output = Vector3.dot_product(vector_1, vector_2)
# 475
```

---

#### `cross_product(vector_1: Vector3, vector_2: Vector3) -> Vector3`

Computes the cross product of two vectors.

#### Parameters:
- `vector_1` (Vector3): First vector.
- `vector_2` (Vector3): Second vector.

Returns:
(Vector3): Cross product of the two input vectors.

#### Example usage:

```python
vector_1 = Vector3(19, 18, 17)
vector_2 = Vector3(8, 17, 1)
output = Vector3.cross_product(vector_1, vector_2)
# Vector3(X = -271.000, Y = 117.000, Z = 179.000)
```

---

#### `normalize(vector: Vector3) -> Vector3`

Normalizes a vector (converts it to a unit vector).

#### Parameters:
- `vector` (Vector3): The vector to be normalized.

Returns:
(Vector3): Normalized vector.

#### Example usage:

```python
vector_1 = Vector3(19, 18, 17)
output = Vector3.normalize(vector_1)
# Vector3(X = 0.609, Y = 0.577, Z = 0.545)
```

---

#### `angle_between(vector_1: Vector3, vector_2: Vector3) -> float`

Computes the angle between two vectors in degrees.

#### Parameters:
- `vector_1` (Vector3): First vector.
- `vector_2` (Vector3): Second vector.

Returns:
(float): Angle between the two input vectors in degrees.

#### Example usage:

```python
vector_1 = Vector3(19, 18, 17)
vector_2 = Vector3(8, 17, 1)
output = Vector3.angle_between(vector_1, vector_2)
# 36.0081962646058
```