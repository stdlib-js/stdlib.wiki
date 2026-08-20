## About me

Hi there! I am Prajjwal Bajpai from Greater Noida, Uttar Pradesh, India. I am a final year student at the Indian Institute of Technology(BHU), Varanasi, Uttar Pradesh, India. I have been interested in mathematics since school and have been coding for more than three years, and last year, I began my open-source journey with stdlib, where I have learned a great deal. Apart from software, I am also interested in cars and motorsports.

## Project overview

My project aimed to do the JavaScript implementation of the `dgesvd` (DGESVD computes the singular value decomposition (SVD)
for general matrices) routine under Singular Value Decomposition (SVD): Standard SVD driver, `A = UΣV^H`. The implementation was carried out by starting with the low-level routines and progressing upward through the dependency tree to the high-level, user-facing routines.

The implementation of a routine generally consisted of the following steps:
- Base implementation
- `ndarray` API(stdlib)
- Support for both row-major(C-style) and column-major(Fortran-style) memory layouts
- Testing the implementation against Fortran output or through mathematical verification
- Benchmarking the routine
- Writing the documentations for the routine.

For the base implementation of a routine, I primarily referred to the [Netlib's LAPACK documentation](https://www.netlib.org/lapack/explore-html/) and [LAPACKE C Interface to LAPACK](https://www.netlib.org/lapack/lapacke.html). LAPACKE provides a C wrapper around the original Fortran routines while supporting both column-major (Fortran-style) and row-major (C-style) memory layouts.

In addition, I made updates to some existing LAPACK/BLAS routine PRs to ensure that they met the required standards.

## Project recap

Prior to GSoC, I built an LAPACK dependency graph. The dependency graph on the Netlib site is not always accurate and it includes BLAS routines. To tackle this, I parsed each file and checked for any valid LAPACK routine name followed by ‘(‘ which indicates that routine is being called and is therefore a dependency. This approached fixed the issue of
encountering cycles during the topological sort of routines and produced a valid working order. All the graphs and orders are stored in [this GitHub repository](https://github.com/prajjwalbajpai/LAPACK-deps).

TO elaborate on the aforementioned process of implementing a LAPACK routine,the base API required strides and offsets for 1-D and 2-D arrays in addition to the routine's standard input parameters. Scalar output values were preferably stored in an `out` array to keep the implementation clean and convenient. This base implementation was kept private, with `<routine_name>.js`, `ndarray.js` providing the public-facing APIs on top of it.

The sources I used for reference primarily support column-major storage for 2-D matrices. Although interfaces such as LAPACKE provide an option for row-major storage, they internally transform the input to column-major format before calling the underlying LAPACK routine and then transform the output back to row-major format. Stdlib provides native support for both row-major and column-major storage layouts for LAPACK routines, providing greater flexibility for users and avoiding these additional transformations.

To support both row-major and column-major layouts, matrices are represented in linear memory using strides and offsets. For example, a matrix `A`:
```math
A = \left[
\begin{matrix}
  1 & 2 & 3 \\
  4 & 5 & 6 \\
  7 & 8 & 9
\end{matrix}
\right]
```
is represented in row-major format as,
```javascript
A = [ 1, 2, 3, 4, 5, 6, 7, 8, 9 ] // (`strideA1 = 3`, `strideA2 = 1`, `offsetA = 0`)
```
and in column-major format as,
```javascript
A = [ 1, 4, 7, 2, 5, 8, 3, 6, 9 ] // (`strideA1 = 1`, `strideA2 = 3`, `offsetA = 0`)
```

To expose these strides and offsets in the `ndarray` API, the function signature had to be adapted from the original Fortran implementation. For example, the Fortran `dlarft` routine has the following signature:
```fortran
SUBROUTINE DLARFT ( DIRECT, STOREV, N, K, V, LDV, TAU, T, LDT )
```
The corresponding base and `ndarray` API in JavaScript uses the following signature:
```javascript
function dlarft( direct, storev, N, K, V, strideV1, strideV2, offsetV, TAU, strideTAU, offsetTAU, T, strideT1, strideT2, offsetT )
```
whereas the `dlarft.js` API more closely matches the original Fortran signature:
```javascript
function dlarft( order, direct, storev, N, K, V, LDV, TAU, T, LDT )
```

To further optimize these routines, techniques such as loop reordering and loop tiling were employed, with the goal of maintaining comparable performance for both column-major and row-major arrays.

For testing, I compared the outputs of our implementation against those of the corresponding LAPACK routine across various test cases. The outputs were stored in JSON format and used as fixtures for tests written with tape. Achieving 100% test coverage for the higher-level routines required creating 128 × 128 2-D arrays to trigger the blocked algorithms. A blocked algorithm is a specialized execution path that processes data in submatrices (blocks) rather than element by element, improving cache reuse and overall computational efficiency.

However, creating multiple JSON fixtures of this size would have resulted in unnecessarily large test files. Therefore, we adopted mathematical verification techniques, such as checking the orthogonality of the resulting matrices, to test these code paths without relying on large output fixtures.

### Completed work

LAPACK Routines
- [feat: add `lapack/base/dlasq6`](https://github.com/stdlib-js/stdlib/pull/12231)

  Performs a single dqd (differential quotient-difference) transformation with a zero shift in the dqds algorithm, using a ping-pong data representation for improved computational efficiency. It incorporates safeguards against underflow and overflow while updating intermediate quantities required for accurate singular value computations of bidiagonal matrices.4

- [feat: add `lapack/base/dlasq5`](https://github.com/stdlib-js/stdlib/pull/12250)
  
  Performs a single dqds (differential quotient-difference with shifts) transformation in ping-pong form as part of LAPACK's singular value computation algorithm for bidiagonal matrices. It applies a specified shift while updating the qd array and tracking key intermediate quantities, with separate execution paths for IEEE and non-IEEE arithmetic to ensure numerical stability and robustness.

- [feat: add `lapack/base/dlasq4`](https://github.com/stdlib-js/stdlib/pull/12297)

  Computes an approximation to the smallest eigenvalue of a bidiagonal matrix by estimating an appropriate shift (`TAU`) from the results of the previous dqds transformation. It employs multiple shift-selection strategies based on the current state of the computation, improving both the convergence rate and numerical stability of the dqds algorithm used in singular value decomposition.

- [feat: add `lapack/base/dlasrt`](https://github.com/stdlib-js/stdlib/pull/12354)

  Sorts the elements of a real-valued array in either increasing or decreasing order, as specified by the input parameter. It uses a hybrid sorting strategy that combines Quick Sort for large partitions with Insertion Sort for small subarrays, providing efficient performance while maintaining low overhead for small datasets.

- [feat: add `lapack/base/dorgl2`](https://github.com/stdlib-js/stdlib/pull/12378)

  Constructs an `MXN` real orthogonal matrix `Q` with orthonormal rows from the elementary Householder reflectors produced by the LQ factorization routine DGELQF. The matrix is formed as `Q=H(k)H(k−1)⋯H(2)H(1)`, where each `H(i)` is an elementary reflector. DORGL2 implements the unblocked (Level-2 BLAS) algorithm, making it suitable for smaller matrices or as the base case of the blocked routine DORGLQ.

- [feat: add `lapack/base/dorml2`](https://github.com/stdlib-js/stdlib/pull/12433)
- [feat: add `lapack/base/dlasr`](https://github.com/stdlib-js/stdlib/pull/12643)
- [feat: add `lapack/base/dgelq2`](https://github.com/stdlib-js/stdlib/pull/12716)
- [feat: add `lapack/base/dgeqr2`](https://github.com/stdlib-js/stdlib/pull/12858)
- [feat: add `lapack/base/dlarft`](https://github.com/stdlib-js/stdlib/pull/12972)
- [feat: add `lapack/base/dlabrd`](https://github.com/stdlib-js/stdlib/pull/12999)
- [feat: add `lapack/base/dgebd2`](https://github.com/stdlib-js/stdlib/pull/13141)
- [feat: add `lapack/base/dlasq3`](https://github.com/stdlib-js/stdlib/pull/13199)
- [feat: add `lapack/base/dgebrd`](https://github.com/stdlib-js/stdlib/pull/13291)
- [feat: add `lapack/base/dlasq2`](https://github.com/stdlib-js/stdlib/pull/13336)
- [feat: add `lapack/base/dorgqr`](https://github.com/stdlib-js/stdlib/pull/13458)
- [feat: add `lapack/base/dorgqr`](https://github.com/stdlib-js/stdlib/pull/13458)
- [feat: add `lapack/base/dorgqr`](https://github.com/stdlib-js/stdlib/pull/13458)
- [feat: add `lapack/base/dorglq`](https://github.com/stdlib-js/stdlib/pull/13702)
- [feat: add `lapack/base/dormqr`](https://github.com/stdlib-js/stdlib/pull/13743)
- [feat: add `lapack/base/dormlq`](https://github.com/stdlib-js/stdlib/pull/13807)
- [feat: add `lapack/base/dlasq1`](https://github.com/stdlib-js/stdlib/pull/13856)
- [feat: add `lapack/base/dgeqrf`](https://github.com/stdlib-js/stdlib/pull/14020)
- [feat: add `lapack/base/dgelqf`](https://github.com/stdlib-js/stdlib/pull/14065)
- [feat: add `lapack/base/dorgbr`](https://github.com/stdlib-js/stdlib/pull/14145)
- [feat: add `lapack/base/dormbr`](https://github.com/stdlib-js/stdlib/pull/14382)

Cleanup and maintenance
- [feat: add `blas/base/dtrmm`](https://github.com/stdlib-js/stdlib/pull/7366)
- [feat: add `lapack/base/dlasv2`](https://github.com/stdlib-js/stdlib/pull/2819)

### Current state

TODO: add a summary of the current state of the project.

### What remains

TODO: add a summary of what remains left to do. If there is a tracking issue, include a link to that issue.

## Challenges and lessons learned

TODO: add a summary of any unexpected challenges that you faced, along with any lessons learned during the course of your project.

## Conclusion

TODO: add a report summary and include any acknowledgments (e.g., shout outs to contributors/maintainers who helped out along the way, etc).
