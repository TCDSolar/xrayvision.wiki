# Visibility class
## Purpose
During synthesis imaging the data comes from different telescopes with different distance from each other. As a result of this we can create images with the same angular resolution what we would get by using a telescope with the size of what is the distance between our two most distant telescopes.

These telescopes measure the so called visibility values which is a phase and intensity information at the same time. This can be represented by complex values. The Visibility class is able to store the different needed informations.

## How to use the class

First of all, you need to import the module:
```python
from xrayvision.Visibility import Visibility
```

And most probably you will need _numpy_ too:
```python
import numpy as np
```
### Creating a Visibility object
In this case you already have the the coordinates and the corresponding visibility values:
```python
# The first line contains u values
# The second line contains the v values
# The values are matched by their position
uv_in = np.array([[0, 1, 7, 6],
                  [3, 8, 5, 2]])

# The complex visibility values
# The values are paired with the visibilities at the same position
vis_in = np.array([1.1j, 1+2j, -0.5-1j, 1.0], dtype=complex)

# Note: the dtype is not necessary if the values are complex

# Creating the Visibility object:
vis = Visibility(uv_in, vis_in)
```

### Calculate visibility values from a given map
In this case a Visbility object have to be created first with the _u, v_ coordinates where you would like to get the visibility values:

```python
# Selecting the coordinates
uv_in = np.array([[0, 1, 7, 6],
                  [3, 8, 5, 2]])

# Providing fake visibilities
vis_in = np.zeros(4, dtype=complex)

# Creating the Visibility object
vis = Visibility(uv_in, vis_in)

# Let's say that we have our intensity image as a 2D np.array in image
new_visibilities = vis.from_map(image)

# The new_visibilities contains an np.array with the just calculated visibility values
```

### Create an intensity image from the visibilities

From the visibilities an image can be created with the real intensities:

```python
# Let's say our visibilities in vis in a Visibility object
# The first step is to create an np.array with the size of our final image
image_tmp = np.zeros((N, M))

# Convert the visibilities into the image
image = Visibility.to_map(image_tmp)

# image now stores the converted image
```