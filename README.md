# C++ Linear Algebra Library

A template-based library for vector and matrix arithmetic, numerical calculations and 3D transformations. Initialiser lists, overloaded arithmetic and custom iterators let mathematical operations stay recognisable in the code.

The library was developed as a 42 project and later used in [Kalman filtering](https://github.com/gmehdevi/kalman) and [3D animation](https://github.com/gmehdevi/humanGL).

![Illustrative matrix multiplication and a geometric transform](docs/images/overview.svg)

*Illustrative placeholder showing a 2D shear.*

## Main capabilities

- Vector and matrix construction from dimensions, values and initialiser lists.
- Matrix addition, multiplication, transpose, trace, row reduction, determinant, inverse and rank.
- Vector arithmetic, dot and cross products, norms and normalisation.
- Translation, rotation, scaling, camera and perspective transformations.
- Custom vector storage and forward/reverse iteration.

## Run a numerical example

Use a C++17 compiler. The numerical examples do not require the graphics libraries used by the viewer example.

```sh
git clone https://github.com/gmehdevi/matrix.git
cd matrix
g++ -std=c++17 -I. tests/ex12.cpp -o matrix_example
./matrix_example
```

This example prints two matrices and their inverses. Individual exercise programs can also be run through the supplied script:

```sh
bash test.sh 0
```

## Example API

```cpp
#include "ft_mat.hpp"
#include <iostream>

int main() {
    const double dt = 0.1;
    ft::matrix<double> transition({{1.0, dt}, {0.0, 1.0}});
    ft::matrix<double> state({{0.0}, {2.0}});

    auto next = transition * state;
    std::cout << next << '\n';
}
```

`matrix(n)` creates an identity matrix. `matrix(rows, columns, value)` fills a rectangular matrix, while nested initialiser lists specify its rows explicitly. Use floating-point element types when calculations require fractional results.

## Graphics example

The default Makefile builds `tests/ex14.cpp` as `display`. It requires OpenGL, GLU, GLUT, GLEW and GLFW development libraries in addition to the compiler:

```sh
make
./display
```

Run it from the repository root. The remaining examples are in [`tests/`](tests/); the test script compiles and runs exercise programs and displays their output.

## Source guide

| File | Purpose |
| --- | --- |
| [`ft_mat.hpp`](ft_mat.hpp) | Matrices, arithmetic, numerical operations and transformation helpers |
| [`ft_vec.hpp`](ft_vec.hpp) | Vector storage and mathematical operations |
| [`iterators.hpp`](iterators.hpp) | Iterator infrastructure |
| [`utils.hpp`](utils.hpp) | Shared template utilities |

The implementation of `inv()` uses an adjugate and determinant.
