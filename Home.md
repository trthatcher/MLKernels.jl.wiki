## Outstanding Features
- Kernels
  - [ ] Add Kernels
    - [ ] Periodic kernel: `exp(-2sin(π*(x-y)/k.p)^2 / k.ell^2)`
    - [ ] Automatic Relevance Determination Kernel: one for each euclidean distance and scalar product kernel
      - [X] kernel
      - [X] kernel_dx, kernel_dy
      - [ ] kernel_dxdy
      - [ ] kernel_dp: derivatives w.r.t. elements of the weight vector
      - [ ] fast kernelmatrix[_dx,_dy,_dxdy]() methods
      - [ ] test coverage
  - [ ] Expand derivatives to the other kernels
    - [X] Laplacian Kernel
    - [X] Rational Quadratic Kernel
    - [X] Multi-Quadratic Kernel
    - [X] Inverse Multi-Quadratic Kernel
    - [X] Power Kernel
    - [X] Log Kernel
    - [X] Linear Kernel
    - [X] Polynomial Kernel
    - [ ] Sigmoid Kernel
    - [ ] Mercer Sigmoid Kernel
  - [ ] Composites of composite kernels
    - [ ] Derivatives w.r.t. parameters of subkernels

- Methods
  - [X] Efficient computation of weighted squared norms/scalar products
    - [ ] Efficient computation of derivatives w.r.t. the weights
  - [ ] Efficient computation of kernel derivatives
  - [X] Efficient computation of weighted gramians
  - [ ] Efficient kernel matrix approximation (this should be last and it's not a hurry)

## Style Guide
- First derivatives are named using the pattern *function*_d\* and second derivatives *function*_d\*d\*. For example, kernel_dxdy. Since the name of a function does not change when it is differentiated with respect to a variable, it is redundant to write something like '*function*_d*function*_dxdy'
- Line lengths are variable - aim to keep lines of code under 80 characters but allow the definition of a function to be as long as needed as julia often has long function names/definitions
  
## Optimisation Strategies
- Don't construct intermediate objects (vectors, matrices) inside loops - this leads to a lot of memory allocation and then the GC slows everything down. Instead, need to write functions such that everything is done in-place.
- When scanning an array, ensure that the innermost loop corresponds to the leftmost index when accessing an array - Julia's arrays are in column-major order
- When a function contains two or more loops in succession (not composition) or some set-up code, try to break these into separate functions
- Avoid operating on multiple arrays at once in Julia (eg. attempt to use BLAS where possible)
- more?

## Notes
- [LaTeX Notes](https://github.com/trthatcher/MLKernels.jl/blob/development/devdoc/Kernel.pdf)