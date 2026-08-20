## About me

My self Kaustubh Patange, an undergraduate in Computer Science & Engineering at the Walchand Institute of Technology, Solapur. I am passionate about algebra, programming and backend systems. My prior work spans full-stack and backend engineering beyond this I like exploring machine learning and scaling systems under load.

## Project overview

Extending Level 2 and Level 3 BLAS routines for linear algebra [#2039](https://github.com/stdlib-js/stdlib/issues/2039) is stdlib's long-standing tracking issue for a complete, native BLAS surface in JavaScript. It enumerates every routine in the reference BLAS specification across Levels 1, 2, and 3.The major goals associated with the project are:

add JavaScript implementations for the remaining Level 2 and Level 3 routines, add C implementations, re-implement BLAS subroutines using the existing [lapack-netlib](https://www.netlib.org/lapack/) Fortran implementation, write Node.js bindings to allow calling BLAS routines in compiled C/Fortran from JavaScript, complete the blas/base/ndarray/* layer that sits between the low-level strided kernels. The approach I followed was the one set out in the [proposal](https://github.com/stdlib-js/google-summer-of-code/issues/205). In each level, the priority was first real, followed by complex datatypes; for real datatypes, double precision first, then single precision, then the generic variations. Starting from reviewing the Level 1 routines during community bonding, I worked up through real Level 2 and Level 3 before the midterm, lifting each routine into the ndarray layer once its underlying kernels were merged and tested.

## Project recap

During the community bonding period, I began coding by focusing on the BLAS Level 1 routines, as outlined in tracking issue [#2039](https://github.com/stdlib-js/stdlib/issues/2039), and the ndarray layer; it let me get used to stdlib's conventions on routines whose mathematics I understood first. The complex routines were harder to grasp at first, but after a few packages it became routine. From there I moved up to the real Level 2 routines, then the packed and triangular variants, and the complex Level 2 routines. Alongside this I worked on migrating the option arguments from strings to enumerated constants, work I had underestimated at the start, but which turned out to be the prerequisite for the ndarray layer.

Native Implementation Level 1 Signature:
```javascript
dzasum( N, x, strideX )
```
Ndarray Implementation Level 1 Signature:
```javascript
dzasum( N, x, strideX, offsetX )
```
This additional offset parameter in the ndarray implementation gives the user the freedom to select their starting index for the operation along with the stride. dzasum also introduced me to how complex arrays are handled: a Complex128Array is reinterpreted as a Float64Array of twice the length with the strides and offsets doubled, so the inner loop moves pairs of floats and never allocates a complex number object. I reviewed both the JavaScript and the C/Fortran implementations for this package, which was the first time I had to read the reference Fortran closely enough to judge fidelity rather than style.

After the Level 1 routines, I switched to working on Level 2 routines, which involve matrix-vector operations. Here we have additional parameters like order. The existing reference LAPACK implementation is Fortran-based and hence follows a column-major layout by default. However, in JavaScript, we can provide the user with the freedom to choose whether they want to pass the matrix in a row-major or column-major order. This flexibility is important since matrices are represented as arrays in JavaScript, ensuring contiguous memory allocation. However, the key innovation comes after this.

This is a small example:
```
A = [ 1, 2, 3 ]
    [ 4, 5, 6 ] (2X3)
A = [ 1, 2, 3, 4, 5, 6 ] (row-major)
A = [ 1, 4, 2, 5, 3, 6 ] (column-major)
```
Native Implementation Level 2 Signature:
```javascript
dsymv( order, uplo, N, α, A, LDA, x, strideX, β, y, strideY )
```
Similar to the ndarray implementation for the Level 1 routine, we have an offset parameter associated with the matrix and the vector. Additionally, there are use cases where we need to perform operations on a specific submatrix within a larger global matrix. To accommodate this, our ndarray implementation includes the following parameters:

sa1: stride along the first dimension of matrix A.
sa2: stride along the second dimension of matrix A.

These parameters give users full flexibility to utilize the BLAS implementation as needed, even allowing for negative stride values depending on the use case. They also make order and LDA unnecessary, since a row-major matrix is simply one where sa2 is 1 and a column-major matrix is one where sa1 is 1. At each stage of implementation, the idea was to reduce code duplication and maintain cache optimality.

Ndarray implementation signature:
```javascript
cgemv( trans, M, N, α, A, sa1, sa2, offsetA, x, strideX, offsetX, β, y, strideY, offsetY )
```
A short example to understand how stride parameters for matrix A operate:

A = [ 999.0, 1.0, 999.0, 2.0, 999.0, 3.0 ],
    [ 999.0, 4.0, 999.0, 5.0, 999.0, 6.0 ],
    [ 999.0, 7.0, 999.0, 8.0, 999.0, 9.0 ],

A = [ 999.0, 1.0, 999.0, 2.0, 999.0, 3.0, 999.0, 4.0, 999.0, 5.0, 999.0, 6.0, 999.0, 7.0, 999.0, 8.0, 999.0, 9.0 ] (row-major)

Now let's say our required sub-matrix for operation is:

A = [ 1, 2, 3 ],
    [ 4, 5, 6 ],
    [ 7, 8, 9 ]

Hence, the stride parameters along with offset give flexibility here.

sa1 = 6
sa2 = 2
offsetA = 1

With the initial offset, we reach the position of 1 in the array representation, and using the sa1 (1-->6) and sa2 (1-->2) we perform the required operation seamlessly. Not every package was in this form when I started — dsymv still carried order and LDA in its ndarray implementation, and I reviewed the refactor that brought it onto the stride-based form, which was a useful way to see the migration from the other side.

The same follows for the other Level 2 routines as mentioned above the operation might look similar but the matrix representation varied along packages.

There exist sets such as:

DGEMV - where A is an MXN matrix.
DSYMV - where A is an NXN symmetric matrix.
DSPMV - where A is an NXN symmetric matrix supplied as a packed form.
DTRMV - where A is an NXN triangular matrix, optionally unit triangular.

The packed and triangular variants took the most time. In a packed matrix only one triangle is stored contiguously, so the index mapping is no longer a simple pair of strides, and in the triangular solves the diagonal may be implicitly 1 and never read at all. The symmetric and triangular routines are also where a pleasant symmetry appears: a row-major upper-triangular problem is exactly a column-major lower-triangular problem, so a single loop nest covers four cases instead of one.

After getting the real single- and double-precision routines over the finish line, I moved on to the complex Level 2 routines, starting with cgemv and reviewing ([zgemv](https://www.netlib.org/lapack/explore-html/dd/d67/group__gemv.html)). These were the most challenging part for me, since the transpose parameter now has a third value, conjugate-transpose, and the conjugation has to be applied on exactly one side of the product. Getting cgemv merged mattered beyond the package itself, because it now serves as the reference template for the remaining complex Level 2 routines.
### Completed work

TODO: include a list of links to all relevant PRs along with a short description for each. For small bug fix PRs, you can group them together and describe them as, e.g., "various maintenance work".

### Current state

TODO: add a summary of the current state of the project.

### What remains

TODO: add a summary of what remains left to do. If there is a tracking issue, include a link to that issue.

## Challenges and lessons learned

TODO: add a summary of any unexpected challenges that you faced, along with any lessons learned during the course of your project.

## Conclusion

TODO: add a report summary and include any acknowledgments (e.g., shout outs to contributors/maintainers who helped out along the way, etc).
