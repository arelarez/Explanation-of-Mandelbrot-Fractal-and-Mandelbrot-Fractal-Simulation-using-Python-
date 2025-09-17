# Explanation-of-Mandelbrot-Fractal-and-Mandelbrot-Fractal-Simulation-using-Python-
The Mandelbrot set is the set of complex numbers that are used as non-diverging functions when iterations of, i.e., sequences of, etc., remain bounded in absolute value.

# Present

### Coder
[**lotu$flower** (arelarez)](https://github.com/arelarez)

# What is Mandelbrot Fractal? 

The Mandelbrot set is the set of complex numbers that are used as non-divergent functions when iterating over a sequence of fixed bounds in absolute value. Its definition is credited to [Adrien Douady](https://share.google/50LbQu1zVumMKMXqR) who named it in honor of mathematician [Benoit Mandelbrot](https://share.google/r9yhIXqGjoCEg8PNK).

A concise mathematical explanation of the Mandelbrot Fractal is **z_n+1 + c**. For any point **c** in the complex plane, if the value of **z** remains finite after repeated many times, then that point included in the Mandelbrot Set. The boundary of this set is that smaller fractal curves appear similar to the entire set, making it a famous example of a rough mathematical property, fragmented, and have self-similarity.

# Why is it called "Fractal"?

## Self-similarity:
The Mandelbrot set exhibits fractal properties, where parts of it, especially its boundaries, can be magnified to reveal finer details and even miniature replicas of the of the entire set.

## Infinite Complexity:
The limit of a set has infinite complexity, **meaning that the more you zoom in, the more details will emerge without limit**.

## Rough and Fragmented:
Its shape is **inherently rough and fragmented, exhibiting the roughness typical of fractals**. Significance of the Mandelbrot Set 

## Visualizing the Beauty of Mathematics:
This set is renowned for its stunning visual beauty and demonstrates how profound complexity can emerge from very simple mathematical rules.

## Role in Fractal Geometry
Discovered by **[Benoit Mandelbrot](https://share.google/r9yhIXqGjoCEg8PNK) in 1975**, this set became one of the most iconic examples of fractal geometry and popularized the term "fractal" to describe mathematical objects and self-similar

## Complexity Symbol:
The Mandelbrot set is often seen as a symbol of how profound complexity can emerge from the simplest rules, **providing insight into the nature of chaos and complexity in mathematics and the universe**.

# Python/Syntax for Fractal Mandelbrot Simulation 

```python
import mathplotlib.pyplot as plt 
import NumPy as np

X, Y = np.meshgrid(np.linspace(-2,1,400),
                                     np.linspace(-1.5,1.5,400))
C = X + 1j*Y
Z = np.zeros(C.shape, dtype=complex)
M = np.full(C.shape, true, dtype=bool)

for i in rage(100):
      Z[M] = Z[M]**2 + C[M]
      M[np.abs(Z) > 2] = False
plt.imshow(M, cmap="magma")
PLT.axis("off")
PLT.show()
```