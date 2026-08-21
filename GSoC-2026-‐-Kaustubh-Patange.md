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
The difference between the two is a single parameter, but it changes what the routine can address. The native form always begins reading at index zero, so operating on a slice of a longer buffer means creating a view first. With offsetX the caller names the starting position directly, and the routine walks from there which means an arbitrary window of an existing array can be processed in place, with no copy and no wrapper object. dzasum was also where I first met stdlib's handling of complex arrays: a Complex128Array is reinterpreted as a Float64Array of twice the length, with strides and offsets doubled to match, so the loop moves pairs of floats and never allocates a complex number. I reviewed both the JavaScript and the C/Fortran implementations of this package, and the Fortran review was the first time I had to read reference code closely enough to judge whether it was faithful rather than merely whether it was tidy.

Moving from Level 1 to Level 2 meant moving from vectors to matrices, and that one change is what makes these routines interesting. A vector needs only a stride; a matrix needs a rule for turning a pair of indices into a single position in a flat buffer, and BLAS carries that rule in the leading dimension. Because the reference implementation is Fortran, it assumes a column-major rule and offers no alternative but JavaScript has no native two-dimensional array either, so a matrix here is still one contiguous block of memory and we are free to choose. Rather than inherit Fortran's assumption, stdlib exposes an order parameter and lets the caller declare which way their data is already laid out, which avoids forcing a transpose on anyone whose data arrives in the other convention.

Taking a small matrix and writing out both conventions:
```
A = [ 1, 2 ]
    [ 3, 4 ]      (3X2)
    [ 5, 6 ]

A = [ 1, 2, 3, 4, 5, 6 ]      (row-major,    LDA = 2)
A = [ 1, 3, 5, 2, 4, 6 ]      (column-major, LDA = 3)
```
Level 2 also brings in the option flags that decide which part of the matrix is touched at all, and each of them multiplies the number of paths through the implementation: uplo selects which triangle is referenced, trans selects whether the matrix, its transpose, or its conjugate transpose enters the product, and diag says whether the diagonal is stored or implicitly one. On top of that, the same mathematical matrix can arrive under several different storage conventions — full, packed into a single contiguous triangle, or banded — each of which needs its own index arithmetic even though the operation itself is unchanged. But the more interesting step comes after all of this.

Native Implementation Level 2 Signature:
```javascript
dsymv( order, uplo, N, α, A, LDA, x, strideX, β, y, strideY )
```
The vectors in this signature already carry an independent stride each, so there is no reason the matrix should not do the same. Replacing order and LDA with a stride per dimension gives:

sa1: stride along the first dimension of matrix A.
sa2: stride along the second dimension of matrix A.

and once those exist, order becomes redundant — row-major is simply the case where sa2 is 1, and column-major the case where sa1 is 1. That is what I mean by the more interesting step: the two layouts stop being separate code paths and become two values of the same pair of parameters, so a single loop nest serves both. It also makes the ndarray form strictly more expressive than the one it replaces. Swapping sa1 and sa2 gives a transposed view without moving any data; shifting the offset selects a submatrix of a larger matrix; and a negative stride walks a dimension backwards, none of which order and LDA can describe between them.

Ndarray implementation signature:
```javascript
zgemv( trans, M, N, α, A, sa1, sa2, offsetA, x, strideX, offsetX, β, y, strideY, offsetY )
```
A short example of how the matrix stride parameters behave in practice. Suppose the values we care about are scattered through a larger 4X4 buffer, stored row-major, with the rest of the positions holding data we must not touch:
```
A = [ 999.0, 999.0, 999.0, 999.0 ],
    [ 999.0,   1.0, 999.0,   2.0 ],
    [ 999.0, 999.0, 999.0, 999.0 ],
    [ 999.0,   3.0, 999.0,   4.0 ]

A = [ 999.0, 999.0, 999.0, 999.0, 999.0, 1.0, 999.0, 2.0, 999.0, 999.0, 999.0, 999.0, 999.0, 3.0, 999.0, 4.0 ]
```
Now let's say our required sub-matrix for operation is:
```
A = [ 1, 2 ],
    [ 3, 4 ]
```
The offset takes us to the first element, and the two strides describe how far to travel to reach the next row and the next column:
```
sa1 = 8
sa2 = 2
offsetA = 5
```
Not every package was already in this shape when I started. dsymv still carried order and LDA in its ndarray implementation, and I reviewed the refactor that moved it onto the stride-based form, a useful way to watch the migration happen from the reviewing side rather than the implementing side.

The other Level 2 routines follow the same pattern, but what changes between them is how the matrix is stored and how much of it is read:

- DGEMV - where A is a general MXN matrix.
- DSYMV - where A is an NXN symmetric matrix and only one triangle is referenced.
- DSPMV - where A is an NXN symmetric matrix supplied in packed form, as a single contiguous triangle.
- DTRMV - where A is an NXN triangular matrix whose diagonal may be implicitly one and never read.

The packed and triangular variants took the longest. Packing destroys the regular stride pattern, since consecutive rows of the stored triangle have different lengths, so the index mapping is arithmetic rather than a pair of multiplications. The triangular routines brought a compensation, though: a row-major problem over the upper triangle turns out to be exactly a column-major problem over the lower triangle, so recognising that identity lets one loop nest cover four combinations of uplo and layout instead of one.

Sitting above everything under base is the top-level blas/* namespace, A top-level package takes an ndarray of whatever numeric dtype, works out which base kernel applies, and adds reduction semantics on top, so the same call works on a vector, on every row of a matrix, or across an entire multidimensional stack.

Top-level Implementation Signature:
```javascript
nrm2( x[, options] )
```
```javascript
x = [ 1.0, -2.0, 2.0 ]

nrm2( x )
// returns <ndarray>[ 3.0 ]
```
The options are what make it a reduction rather than a single computation: dims names which dimensions to reduce over, defaulting to all of them; dtype sets the output dtype; and keepdims decides whether the reduced dimensions survive as singletons, which is what lets the result broadcast back against the input. I implemented nrm2 and asum in this form, and this is also where the earlier design question resolved itself.

Running alongside the implementation work was the migration of the option arguments from strings to enumerated constants. These had been validated with boolean predicates such as isMatrixTriangle, which report whether a value is acceptable but hand back nothing, so every caller downstream keeps passing the original string around. The resolver packages accept either a string or the matching enumerated integer and return a canonical value, which folds validation and normalisation into a single call:
```javascript
u = resolveStr( uplo );
if ( u === null ) {
    throw new TypeError( ... );
}
```
I had filed this under cleanup until I started the same routines one layer higher, in blas/base/ndarray/*.

That namespace is the third form each routine takes. Where the two signatures above accept raw typed arrays and describe their geometry through separate stride, offset and dimension parameters, this one accepts stdlib ndarray objects and reads shape, strides, offset and dtype straight off them, so a single argument replaces the whole group:

Ndarray-object implementation signature:
```javascript
dsymv( [ A, x, y, uplo, alpha, beta ] )
```
Everything in that list is an ndarray, including alpha, beta and uplo, which arrive as zero-dimensional ones. That uniformity is the point: an argument list of nothing but ndarrays is what stdlib's dispatch machinery can consume, cache, and eventually hand to a compiled kernel. It is also where the enum work stopped looking like housekeeping a flag can only travel as a zero-dimensional int8 ndarray if it has a canonical integer form, and the resolvers are the only thing that produces one. A JavaScript string cannot be passed to a C or WebAssembly routine; an int8 can. Because the geometry now comes from the ndarray itself, an entire class of caller error simply stops being expressible: there is no LDA to get wrong, and a transposed or strided view is described by the object rather than by parameters the caller has to compute.

In the later weeks I built out a family of triangular routines in the extended BLAS namespace routines that are BLAS-shaped but have no counterpart in the reference specification. triu and tril copy the upper or lower triangular part of one matrix into another, while triu2tril and tril2triu reflect one triangle into the opposite triangle of the destination. Each exists in five dtype variants and, like the Level 2 routines, in all three forms:
```javascript
dtriu( order, M, N, k, A, LDA, B, LDB )
dtriu( M, N, k, A, sa1, sa2, offsetA, B, sb1, sb2, offsetB )
dtriu( [ A, B, k ] )
```
The parameter worth dwelling on is k, the diagonal the copy is measured from. At zero it is the main diagonal; a positive value moves the boundary upwards so only part of the triangle is copied; a negative value moves it downwards so the triangle plus one or more sub-diagonals is copied. That single parameter is what turns four fixed routines into a general banded-region extractor. The reflecting pair earns its place separately: given one stored triangle they reconstruct the full symmetric matrix in a single pass, which is exactly what is needed before handing a matrix to a routine that will not accept packed or triangle-restricted input. Because A and B carry independent strides in the second form, the reflection is not a second pass over the output, writing with sb1 and sb2 swapped is what performs it.

### Completed work

1. blas/base/* : 

Merged PRs

- [#12314: feat: add C implementation for blas/base/csscal](https://github.com/stdlib-js/stdlib/pull/12314)
- [#12315: fix: import src utility and fix description in blas/base/cscal](https://github.com/stdlib-js/stdlib/pull/12315)

csscal scales a complex single-precision vector x by a real single-precision constant α, in place. It is the mixed-type member of the scaling family: cscal takes a complex α, csscal takes a real one, which avoids two wasted multiplications and a sign flip per element. The reference LAPACK implementation contains parameters:
```javascript
csscal( N, α, x, strideX )
```
Native Implementation:
```javascript
csscal( N, α, x, strideX )
```
Ndarray Implementation:
```javascript
csscal.ndarray( N, α, x, strideX, offsetX )
```
The C implementation reinterprets the Complex64Array as a Float32Array of twice the length and doubles the stride, so the loop scales pairs of floats and never constructs a complex value.

- [#12190: test: add alpha & beta tests for blas/base/sgemm](https://github.com/stdlib-js/stdlib/pull/12190)
- [#12194: test: add alpha & beta tests for blas/base/ggemm](https://github.com/stdlib-js/stdlib/pull/12194)
- [#12282: fix: use correct argument in blas/base/dgemm](https://github.com/stdlib-js/stdlib/pull/12282)

gemm short-circuits on α = 0, β = 0 and β = 1, so a suite exercising only α = 1, β = 1 never reaches those branches. These added the missing cases and fixed an argument being forwarded incorrectly to the base implementation.

- [#13354: feat: add blas/nrm2](https://github.com/stdlib-js/stdlib/pull/13354)
- [#13586: feat: add blas/asum](https://github.com/stdlib-js/stdlib/pull/13586)

These are the user-facing packages in the top-level blas/* namespace. Unlike everything under base, they take an ndarray and a set of options, dispatch over dtype, and reduce along one or more dimensions:
```javascript
nrm2( x[, options] )
asum( x[, options] )
```
The options are dims (which dimensions to reduce over), dtype (the output dtype), and keepdims (whether reduced dimensions survive as singletons).

Open PRs
[#14306: feat: add blas/base/gsyr2](https://github.com/stdlib-js/stdlib/pull/14306)
[#14330: feat: add blas/base/gspr](https://github.com/stdlib-js/stdlib/pull/14330)
[#14345: feat: add blas/base/gspmv](https://github.com/stdlib-js/stdlib/pull/14345)
[#13358: feat: add blas/scal](https://github.com/stdlib-js/stdlib/pull/13358)

The g* packages are the dtype-agnostic variants, which accept any array-like input through accessors rather than assuming a typed array.

Three earlier top-level packages — [#13203](https://github.com/stdlib-js/stdlib/pull/13203) (blas/snrm2), [#13204](https://github.com/stdlib-js/stdlib/pull/13204) (blas/dnrm2) and [#13340](https://github.com/stdlib-js/stdlib/pull/13340) (blas/dscal) — were closed in favour of the single dispatching packages above.

Merged PRs reviewed
[#4697: feat: add blas/base/dzasum](https://github.com/stdlib-js/stdlib/pull/4697)

dzasum computes the sum of the absolute values of the real and imaginary components of a complex double-precision vector, that is Σ |Re(x[i])| + |Im(x[i])|. Note that this is not the true modulus — BLAS deliberately uses the cheaper |Re| + |Im| since it needs no square root. The reference LAPACK implementation contains parameters:

dzasum( N, x, strideX )

Native Implementation:

dzasum( N, x, strideX )

Ndarray Implementation:

dzasum.ndarray( N, x, strideX, offsetX )
[#10709: test: add alpha & beta tests for blas/base/dgemm](https://github.com/stdlib-js/stdlib/pull/10709)
Open PRs reviewed

Level 1:

[#4752: feat: add blas/base/cdotc](https://github.com/stdlib-js/stdlib/pull/4752)
[#4773: feat: add blas/base/cdotu](https://github.com/stdlib-js/stdlib/pull/4773)
[#6613: feat: add blas/base/zdotu](https://github.com/stdlib-js/stdlib/pull/6613)
[#5068: feat: add blas/base/icamax](https://github.com/stdlib-js/stdlib/pull/5068)
[#4787: feat: add blas/base/izamax](https://github.com/stdlib-js/stdlib/pull/4787)
[#987: feat: add C and Fortran implementation for blas/base/srotg](https://github.com/stdlib-js/stdlib/pull/987)
[#10920: feat: add C and Fortran implementation for blas/base/dzasum](https://github.com/stdlib-js/stdlib/pull/10920)

cdotc and cdotu are the conjugated and unconjugated dot products, xᴴ·y and xᵀ·y; the pair exists because only the conjugated form gives a real, non-negative result when x = y. icamax and izamax return the index of the element with the largest |Re| + |Im|.

Level 2:

[#10237: feat: add blas/base/zgemv](https://github.com/stdlib-js/stdlib/pull/10237)
[#11087: refactor: update the implementation of blas/base/dsymv](https://github.com/stdlib-js/stdlib/pull/11087)
[#2839: refactor: update implementation for blas/base/sspmv](https://github.com/stdlib-js/stdlib/pull/2839)
[#2840: refactor: update implementation for blas/base/dspmv](https://github.com/stdlib-js/stdlib/pull/2840)
[#7142: feat: add C implementation for blas/base/ssymv](https://github.com/stdlib-js/stdlib/pull/7142)

zgemv performs y = α*op(A)*x + β*y for complex double precision, where op(A) is A, Aᵀ or Aᴴ:

zgemv( order, trans, M, N, α, A, LDA, x, strideX, β, y, strideY )
zgemv.ndarray( trans, M, N, α, A, sa1, sa2, offsetA, x, strideX, offsetX, β, y, strideY, offsetY )

The dsymv and *spmv PRs are refactors moving those packages onto the stride-based ndarray form, replacing order and LDA with a stride per dimension.

2. blas/base/ndarray/*

The largest category, and the one where most of my merged work sits. Every package here takes a single array-like argument holding ndarrays, with shape, strides, offset and dtype read from the objects themselves.

Merged PRs
[#12817: feat: add blas/base/ndarray/dgemv](https://github.com/stdlib-js/stdlib/pull/12817)
[#12818: feat: add blas/base/ndarray/sgemv](https://github.com/stdlib-js/stdlib/pull/12818)
[#12908: feat: add blas/base/ndarray/ggemv](https://github.com/stdlib-js/stdlib/pull/12908)
[#13149: feat: add blas/base/ndarray/cgemv](https://github.com/stdlib-js/stdlib/pull/13149)

These perform y = α*op(A)*x + β*y, where op(A) is A, Aᵀ or Aᴴ, α and β are scalars, x and y are vectors, and A is an M by N matrix. The corresponding base implementation contains parameters:

dgemv.ndarray( trans, M, N, α, A, sa1, sa2, oa, x, sx, ox, β, y, sy, oy )

Ndarray-object Implementation:

dgemv( [ A, x, y, trans, α, β ] )

A is a two-dimensional ndarray, x and y are one-dimensional, and trans, α and β are zero-dimensional. y is both input and output, and is returned by reference rather than copied.

[#12839: feat: add blas/base/ndarray/dsyr](https://github.com/stdlib-js/stdlib/pull/12839)
[#12838: feat: add blas/base/ndarray/ssyr](https://github.com/stdlib-js/stdlib/pull/12838)
[#12917: feat: add blas/base/ndarray/gsyr](https://github.com/stdlib-js/stdlib/pull/12917)
[#12848: feat: add blas/base/ndarray/dsyr2](https://github.com/stdlib-js/stdlib/pull/12848)
[#12847: feat: add blas/base/ndarray/ssyr2](https://github.com/stdlib-js/stdlib/pull/12847)

syr performs the symmetric rank 1 operation A = α*x*xᵀ + A and syr2 the symmetric rank 2 operation A = α*x*yᵀ + α*y*xᵀ + A, where A is an N by N symmetric matrix of which only the triangle named by uplo is referenced and updated. The corresponding base implementations contain parameters:

dsyr.ndarray( uplo, N, α, x, sx, ox, A, sa1, sa2, oa )
dsyr2.ndarray( uplo, N, α, x, sx, ox, y, sy, oy, A, sa1, sa2, oa )

Ndarray-object Implementation:

dsyr( [ A, x, uplo, α ] )
dsyr2( [ A, x, y, uplo, α ] )

Because A is read and written in the same pass, the loop must consume x[i] and y[i] before the i-th row is modified.

[#12698: feat: add blas/base/ndarray/dger](https://github.com/stdlib-js/stdlib/pull/12698)
[#12699: feat: add blas/base/ndarray/sger](https://github.com/stdlib-js/stdlib/pull/12699)
[#13467: feat: add blas/base/ndarray/gger](https://github.com/stdlib-js/stdlib/pull/13467)

ger performs the general rank 1 operation A = α*x*yᵀ + A, the non-symmetric counterpart of syr2, where the whole of A is updated rather than one triangle:

dger.ndarray( M, N, α, x, sx, ox, y, sy, oy, A, sa1, sa2, oa )
[#12984: feat: add blas/base/ndarray/ssymv](https://github.com/stdlib-js/stdlib/pull/12984)
[#12995: feat: add blas/base/ndarray/dspmv](https://github.com/stdlib-js/stdlib/pull/12995)
[#13023: feat: add blas/base/ndarray/dspr](https://github.com/stdlib-js/stdlib/pull/13023)
[#13021: feat: add blas/base/ndarray/sspr](https://github.com/stdlib-js/stdlib/pull/13021)

symv computes y = α*A*x + β*y for a symmetric A. The sp* packages are the packed equivalents, where A is supplied as AP, a single contiguous vector holding only one triangle:

dspmv.ndarray( uplo, N, α, AP, oap, x, sx, ox, β, y, sy, oy )
dspr.ndarray( uplo, N, α, x, sx, ox, AP, sap, oap )

AP can be thought of as a longer global vector containing the packed triangle of some N by N symmetric matrix, with the offset selecting where it begins. Because the stored rows have unequal lengths, the index mapping here is arithmetic rather than a pair of stride multiplications.

[#13065: feat: add blas/base/ndarray/dtrmv](https://github.com/stdlib-js/stdlib/pull/13065)
[#13067: feat: add blas/base/ndarray/strmv](https://github.com/stdlib-js/stdlib/pull/13067)
[#13083: feat: add blas/base/ndarray/dtrsv](https://github.com/stdlib-js/stdlib/pull/13083)
[#13084: feat: add blas/base/ndarray/strsv](https://github.com/stdlib-js/stdlib/pull/13084)

trmv computes x = op(A)*x and trsv solves op(A)*x = b, where A is an N by N unit or non-unit, upper or lower triangular matrix. A unit triangular matrix is one whose diagonal elements are all 1, in which case the diagonal is never read:

dtrmv.ndarray( uplo, trans, diag, N, A, sa1, sa2, oa, x, sx, ox )
dtrsv.ndarray( uplo, trans, diag, N, A, sa1, sa2, oa, x, sx, ox )
[#13531: feat: add blas/base/ndarray/dgemm](https://github.com/stdlib-js/stdlib/pull/13531)
[#13532: feat: add blas/base/ndarray/sgemm](https://github.com/stdlib-js/stdlib/pull/13532)
[#13533: feat: add blas/base/ndarray/ggemm](https://github.com/stdlib-js/stdlib/pull/13533)

The Level 3 routines, performing C = α*op(A)*op(B) + β*C, with op(A) an M by K matrix, op(B) a K by N matrix and C an M by N matrix:

dgemm.ndarray( transA, transB, M, N, K, α, A, sa1, sa2, oa, B, sb1, sb2, ob, β, C, sc1, sc2, oc )

Ndarray-object Implementation:

dgemm( [ A, B, C, transA, transB, α, β ] )

Since both A and B carry their own stride pair, a transpose is a stride swap performed before the kernel runs rather than a separate loop nest.

Level 1 packages, all following the f( [ x, ... ] ) form:

[#11894: feat: add blas/base/ndarray/cswap](https://github.com/stdlib-js/stdlib/pull/11894)
[#11899: feat: add blas/base/ndarray/zswap](https://github.com/stdlib-js/stdlib/pull/11899)
[#11919: feat: add blas/base/ndarray/dscal](https://github.com/stdlib-js/stdlib/pull/11919)
[#11920: feat: add blas/base/ndarray/sscal](https://github.com/stdlib-js/stdlib/pull/11920)
[#11944: feat: add blas/base/ndarray/cscal](https://github.com/stdlib-js/stdlib/pull/11944)
[#11946: feat: add blas/base/ndarray/gscal](https://github.com/stdlib-js/stdlib/pull/11946)
[#11956: feat: add blas/base/ndarray/zscal](https://github.com/stdlib-js/stdlib/pull/11956)
[#12003: feat: add blas/base/ndarray/csscal](https://github.com/stdlib-js/stdlib/pull/12003)
[#12015: feat: add blas/base/ndarray/zdscal](https://github.com/stdlib-js/stdlib/pull/12015)
[#12056: feat: add blas/base/ndarray/dnrm2](https://github.com/stdlib-js/stdlib/pull/12056)
[#12156: feat: add blas/base/ndarray/snrm2](https://github.com/stdlib-js/stdlib/pull/12156)
[#12206: feat: add blas/base/ndarray/gnrm2](https://github.com/stdlib-js/stdlib/pull/12206)
[#12232: feat: add blas/base/ndarray/scnrm2](https://github.com/stdlib-js/stdlib/pull/12232)
[#12233: feat: add blas/base/ndarray/dznrm2](https://github.com/stdlib-js/stdlib/pull/12233)
[#12283: feat: add blas/base/ndarray/scasum](https://github.com/stdlib-js/stdlib/pull/12283)
[#12396: feat: add blas/base/ndarray/dzasum](https://github.com/stdlib-js/stdlib/pull/12396)
[#12284: feat: add blas/base/ndarray/dsdot](https://github.com/stdlib-js/stdlib/pull/12284)
[#12285: feat: add blas/base/ndarray/sdsdot](https://github.com/stdlib-js/stdlib/pull/12285)
[#12397: feat: add blas/base/ndarray/idamax](https://github.com/stdlib-js/stdlib/pull/12397)
[#12403: feat: add blas/base/ndarray/isamax](https://github.com/stdlib-js/stdlib/pull/12403)
[#12402: feat: add blas/base/ndarray/igamax](https://github.com/stdlib-js/stdlib/pull/12402)

dsdot and sdsdot are worth singling out: both take single-precision inputs but accumulate the dot product in double precision, which is the entire reason the routines exist, since accumulating a long single-precision sum in single precision loses badly to rounding.

An earlier gger attempt, [#12882](https://github.com/stdlib-js/stdlib/pull/12882), was closed and re-landed as [#13467](https://github.com/stdlib-js/stdlib/pull/13467) after review feedback on the accessor strategy for generic dtypes.

Open PRs
[#12456: feat: add blas/base/ndarray/drot](https://github.com/stdlib-js/stdlib/pull/12456)
[#12510: feat: add blas/base/ndarray/srot](https://github.com/stdlib-js/stdlib/pull/12510)
[#12873: feat: add blas/base/ndarray/drotm](https://github.com/stdlib-js/stdlib/pull/12873)
[#12872: feat: add blas/base/ndarray/srotm](https://github.com/stdlib-js/stdlib/pull/12872)
[#12983: feat: add blas/base/ndarray/dsymv](https://github.com/stdlib-js/stdlib/pull/12983)
[#12997: feat: add blas/base/ndarray/sspmv](https://github.com/stdlib-js/stdlib/pull/12997)

rot applies a plane rotation to a pair of vectors; rotm applies a modified Givens rotation, which takes a five-element parameter array encoding the rotation matrix in a flag-plus-coefficients form.

3. blas/ext/base/*

Routines that are BLAS-shaped but have no counterpart in the reference specification.

Merged PRs
[#13758: feat: add blas/ext/base/dtriu](https://github.com/stdlib-js/stdlib/pull/13758)
[#13759: feat: add blas/ext/base/striu](https://github.com/stdlib-js/stdlib/pull/13759)
[#13896: feat: add blas/ext/base/ctriu](https://github.com/stdlib-js/stdlib/pull/13896)
[#13900: feat: add blas/ext/base/ztriu](https://github.com/stdlib-js/stdlib/pull/13900)
[#13580: feat: add blas/ext/base/gtriu](https://github.com/stdlib-js/stdlib/pull/13580)
[#13863: feat: add blas/ext/base/dtril](https://github.com/stdlib-js/stdlib/pull/13863)
[#13866: feat: add blas/ext/base/stril](https://github.com/stdlib-js/stdlib/pull/13866)
[#13921: feat: add blas/ext/base/ctril](https://github.com/stdlib-js/stdlib/pull/13921)
[#13923: feat: add blas/ext/base/ztril](https://github.com/stdlib-js/stdlib/pull/13923)
[#13867: feat: add blas/ext/base/gtril](https://github.com/stdlib-js/stdlib/pull/13867)

triu copies the upper triangular part of a matrix A into another matrix B, and tril copies the lower triangular part. k is the diagonal the copy is measured from: k = 0 is the main diagonal, k > 0 a super-diagonal, and k < 0 a sub-diagonal, so a negative k for triu copies the upper triangle plus one or more sub-diagonals.

Native Implementation:

dtriu( order, M, N, k, A, LDA, B, LDB )
dtril( order, M, N, k, A, LDA, B, LDB )

Ndarray Implementation:

dtriu.ndarray( M, N, k, A, sa1, sa2, offsetA, B, sb1, sb2, offsetB )
dtril.ndarray( M, N, k, A, sa1, sa2, offsetA, B, sb1, sb2, offsetB )
[#13956: feat: add blas/ext/base/dtriu2tril](https://github.com/stdlib-js/stdlib/pull/13956)
[#13960: feat: add blas/ext/base/striu2tril](https://github.com/stdlib-js/stdlib/pull/13960)
[#13980: feat: add blas/ext/base/gtriu2tril](https://github.com/stdlib-js/stdlib/pull/13980)
[#14033: feat: add blas/ext/base/dtril2triu](https://github.com/stdlib-js/stdlib/pull/14033)
[#14064: feat: add blas/ext/base/gtril2triu](https://github.com/stdlib-js/stdlib/pull/14064)

triu2tril reflects the upper triangular part of A into the lower triangular part of B, and tril2triu does the reverse. Given a single stored triangle these reconstruct the full symmetric matrix in one pass:

dtriu2tril( order, M, N, k, A, LDA, B, LDB )
dtriu2tril.ndarray( M, N, k, A, sa1, sa2, offsetA, B, sb1, sb2, offsetB )

Since A and B carry independent strides, the reflection is not a second pass over the output — writing with sb1 and sb2 swapped is what performs it.

Open PRs
[#14048: feat: add blas/ext/base/stril2triu](https://github.com/stdlib-js/stdlib/pull/14048)
[#13990: feat: add blas/ext/base/ctriu2tril](https://github.com/stdlib-js/stdlib/pull/13990)
[#14013: feat: add blas/ext/base/ztriu2tril](https://github.com/stdlib-js/stdlib/pull/14013)
[#14100: feat: add blas/ext/base/ctril2triu](https://github.com/stdlib-js/stdlib/pull/14100)
[#14068: feat: add blas/ext/base/ztril2triu](https://github.com/stdlib-js/stdlib/pull/14068)

These five complete the family across all five dtypes.

Open PRs reviewed
[#6019: feat: add blas/ext/base/dnancusumkbn2](https://github.com/stdlib-js/stdlib/pull/6019)

Computes the cumulative sum of a double-precision vector while ignoring NaN, using a second-order Kahan–Babuška compensated summation scheme. The correctness question here is floating-point error accumulation rather than indexing, so the review turned on whether the compensation terms were carried and applied in the right order.

4. blas/ext/base/ndarray/*

The ndarray-object form of the triangular family, all merged.

Merged PRs
[#14089: feat: add blas/ext/base/ndarray/dtriu](https://github.com/stdlib-js/stdlib/pull/14089)
[#14102: feat: add blas/ext/base/ndarray/striu](https://github.com/stdlib-js/stdlib/pull/14102)
[#14104: feat: add blas/ext/base/ndarray/ctriu](https://github.com/stdlib-js/stdlib/pull/14104)
[#14105: feat: add blas/ext/base/ndarray/ztriu](https://github.com/stdlib-js/stdlib/pull/14105)
[#14107: feat: add blas/ext/base/ndarray/gtriu](https://github.com/stdlib-js/stdlib/pull/14107)
[#14198: feat: add blas/ext/base/ndarray/dtril](https://github.com/stdlib-js/stdlib/pull/14198)
[#14200: feat: add blas/ext/base/ndarray/stril](https://github.com/stdlib-js/stdlib/pull/14200)
[#14203: feat: add blas/ext/base/ndarray/ctril](https://github.com/stdlib-js/stdlib/pull/14203)
[#14204: feat: add blas/ext/base/ndarray/ztril](https://github.com/stdlib-js/stdlib/pull/14204)
[#14195: feat: add blas/ext/base/ndarray/gtril](https://github.com/stdlib-js/stdlib/pull/14195)

Ndarray-object Implementation:

dtriu( [ A, B, k ] )
dtril( [ A, B, k ] )

A and B are two-dimensional ndarrays and k is a zero-dimensional one. M, N, LDA, LDB and order are all recovered from the ndarray metadata, so a mismatched leading dimension is not expressible here. k is a generic-dtype scalar rather than int8, since unlike a transpose flag its useful range depends on the matrix dimensions.

[#14231: feat: add blas/ext/base/ndarray/dtriu2tril](https://github.com/stdlib-js/stdlib/pull/14231)
[#14230: feat: add blas/ext/base/ndarray/striu2tril](https://github.com/stdlib-js/stdlib/pull/14230)
[#14233: feat: add blas/ext/base/ndarray/gtriu2tril](https://github.com/stdlib-js/stdlib/pull/14233)
[#14234: feat: add blas/ext/base/ndarray/dtril2triu](https://github.com/stdlib-js/stdlib/pull/14234)
[#14235: feat: add blas/ext/base/ndarray/gtril2triu](https://github.com/stdlib-js/stdlib/pull/14235)
dtriu2tril( [ A, B, k ] )
dtril2triu( [ A, B, k ] )

These landed quickly because the kernels underneath were already merged and tested; the remaining gaps in this namespace are waiting on their blas/ext/base/* counterparts above.

5. Enum support for Level 2 and Level 3 blas/base/* routines

A cross-cutting refactor rather than new packages, so it is listed separately from the namespace work above. Every routine here already existed; what changed is how its option arguments are validated and carried.

The old form validated with a boolean predicate, which reports whether a value is acceptable but returns nothing usable:

if ( !isMatrixTriangle( uplo ) ) {
    throw new TypeError( ... );
}

The new form resolves instead, accepting either a string or the matching enumerated integer and returning a canonical value or null:

u = resolveStr( uplo );
if ( u === null ) {
    throw new TypeError( ... );
}

stdlib provides one resolver family per option — matrix-triangle-* for uplo, transpose-operation-* for trans, layout-* for order, diagonal-type-* for diag, operation-side-* for side — each with resolve-str, resolve-enum, str2enum and enum2str members. This is what allows an option flag to travel as a zero-dimensional int8 ndarray, which the ndarray-object packages require and which a compiled C or WebAssembly kernel can accept where a JavaScript string cannot.

Merged PRs

gemm and gemv:

[#12131: refactor: replace isMatrixTranspose with resolveStr in blas/base/dgemm](https://github.com/stdlib-js/stdlib/pull/12131)
[#12280: refactor: replace isMatrixTranspose with resolveStr in blas/base/sgemm](https://github.com/stdlib-js/stdlib/pull/12280)
[#12281: refactor: replace isMatrixTranspose with resolveStr in blas/base/ggemm](https://github.com/stdlib-js/stdlib/pull/12281)
[#12422: refactor: replace isMatrixTranspose with resolveStr in blas/base/dgemv](https://github.com/stdlib-js/stdlib/pull/12422)
[#12421: refactor: replace isMatrixTranspose with resolveStr in blas/base/sgemv](https://github.com/stdlib-js/stdlib/pull/12421)
[#12423: refactor: replace isMatrixTranspose with resolveStr in blas/base/ggemv](https://github.com/stdlib-js/stdlib/pull/12423)
[#12825: refactor: replace isMatrixTranspose with resolveTrans in *gemv packages](https://github.com/stdlib-js/stdlib/pull/12825)

Symmetric rank 1 and rank 2 updates:

[#13402: refactor: add support for enums in blas/base/dsyr](https://github.com/stdlib-js/stdlib/pull/13402)
[#13403: refactor: add support for enums in blas/base/ssyr](https://github.com/stdlib-js/stdlib/pull/13403)
[#13447: refactor: add support for enums in blas/base/gsyr](https://github.com/stdlib-js/stdlib/pull/13447)
[#13433: refactor: add support for enums in blas/base/dsyr2](https://github.com/stdlib-js/stdlib/pull/13433)
[#13434: refactor: add support for enums in blas/base/ssyr2](https://github.com/stdlib-js/stdlib/pull/13434)

Symmetric and packed matrix-vector products:

[#13501: refactor: add support for enums in blas/base/dsymv](https://github.com/stdlib-js/stdlib/pull/13501)
[#13500: refactor: add support for enums in blas/base/ssymv](https://github.com/stdlib-js/stdlib/pull/13500)
[#13502: refactor: add support for enums in blas/base/dspmv](https://github.com/stdlib-js/stdlib/pull/13502)
[#13503: refactor: add support for enums in blas/base/sspmv](https://github.com/stdlib-js/stdlib/pull/13503)
[#13455: refactor: add support for enums in blas/base/dspr](https://github.com/stdlib-js/stdlib/pull/13455)
[#13456: refactor: add support for enums in blas/base/sspr](https://github.com/stdlib-js/stdlib/pull/13456)

Triangular routines:

[#13509: refactor: add support for enums in blas/base/strmv](https://github.com/stdlib-js/stdlib/pull/13509)
[#13518: refactor: add support for enums in blas/base/dtrsv](https://github.com/stdlib-js/stdlib/pull/13518)
[#13519: refactor: add support for enums in blas/base/strsv](https://github.com/stdlib-js/stdlib/pull/13519)

The triangular routines were migrated last since they carry uplo, trans and diag together, meaning three resolvers per package and a correspondingly larger validation surface.1. blas/base/*
Merged PRs
[#12314: feat: add C implementation for blas/base/csscal](https://github.com/stdlib-js/stdlib/pull/12314)
[#12315: fix: import src utility and fix description in blas/base/cscal](https://github.com/stdlib-js/stdlib/pull/12315)

csscal scales a complex single-precision vector x by a real single-precision constant α, in place. It is the mixed-type member of the scaling family: cscal takes a complex α, csscal takes a real one, which avoids two wasted multiplications and a sign flip per element. The reference LAPACK implementation contains parameters:

csscal( N, α, x, strideX )

Native Implementation:

csscal( N, α, x, strideX )

Ndarray Implementation:

csscal.ndarray( N, α, x, strideX, offsetX )

The C implementation reinterprets the Complex64Array as a Float32Array of twice the length and doubles the stride, so the loop scales pairs of floats and never constructs a complex value.

[#12190: test: add alpha & beta tests for blas/base/sgemm](https://github.com/stdlib-js/stdlib/pull/12190)
[#12194: test: add alpha & beta tests for blas/base/ggemm](https://github.com/stdlib-js/stdlib/pull/12194)
[#12282: fix: use correct argument in blas/base/dgemm](https://github.com/stdlib-js/stdlib/pull/12282)

gemm short-circuits on α = 0, β = 0 and β = 1, so a suite exercising only α = 1, β = 1 never reaches those branches. These added the missing cases and fixed an argument being forwarded incorrectly to the base implementation.

[#13354: feat: add blas/nrm2](https://github.com/stdlib-js/stdlib/pull/13354)
[#13586: feat: add blas/asum](https://github.com/stdlib-js/stdlib/pull/13586)

These are the user-facing packages in the top-level blas/* namespace. Unlike everything under base, they take an ndarray and a set of options, dispatch over dtype, and reduce along one or more dimensions:

nrm2( x[, options] )
asum( x[, options] )

The options are dims (which dimensions to reduce over), dtype (the output dtype), and keepdims (whether reduced dimensions survive as singletons).

Open PRs
[#14306: feat: add blas/base/gsyr2](https://github.com/stdlib-js/stdlib/pull/14306)
[#14330: feat: add blas/base/gspr](https://github.com/stdlib-js/stdlib/pull/14330)
[#14345: feat: add blas/base/gspmv](https://github.com/stdlib-js/stdlib/pull/14345)
[#13358: feat: add blas/scal](https://github.com/stdlib-js/stdlib/pull/13358)

The g* packages are the dtype-agnostic variants, which accept any array-like input through accessors rather than assuming a typed array.

Three earlier top-level packages — [#13203](https://github.com/stdlib-js/stdlib/pull/13203) (blas/snrm2), [#13204](https://github.com/stdlib-js/stdlib/pull/13204) (blas/dnrm2) and [#13340](https://github.com/stdlib-js/stdlib/pull/13340) (blas/dscal) — were closed in favour of the single dispatching packages above.

Merged PRs reviewed
[#4697: feat: add blas/base/dzasum](https://github.com/stdlib-js/stdlib/pull/4697)

dzasum computes the sum of the absolute values of the real and imaginary components of a complex double-precision vector, that is Σ |Re(x[i])| + |Im(x[i])|. Note that this is not the true modulus — BLAS deliberately uses the cheaper |Re| + |Im| since it needs no square root. The reference LAPACK implementation contains parameters:

dzasum( N, x, strideX )

Native Implementation:

dzasum( N, x, strideX )

Ndarray Implementation:

dzasum.ndarray( N, x, strideX, offsetX )
[#10709: test: add alpha & beta tests for blas/base/dgemm](https://github.com/stdlib-js/stdlib/pull/10709)
Open PRs reviewed

Level 1:

[#4752: feat: add blas/base/cdotc](https://github.com/stdlib-js/stdlib/pull/4752)
[#4773: feat: add blas/base/cdotu](https://github.com/stdlib-js/stdlib/pull/4773)
[#6613: feat: add blas/base/zdotu](https://github.com/stdlib-js/stdlib/pull/6613)
[#5068: feat: add blas/base/icamax](https://github.com/stdlib-js/stdlib/pull/5068)
[#4787: feat: add blas/base/izamax](https://github.com/stdlib-js/stdlib/pull/4787)
[#987: feat: add C and Fortran implementation for blas/base/srotg](https://github.com/stdlib-js/stdlib/pull/987)
[#10920: feat: add C and Fortran implementation for blas/base/dzasum](https://github.com/stdlib-js/stdlib/pull/10920)

cdotc and cdotu are the conjugated and unconjugated dot products, xᴴ·y and xᵀ·y; the pair exists because only the conjugated form gives a real, non-negative result when x = y. icamax and izamax return the index of the element with the largest |Re| + |Im|.

Level 2:

[#10237: feat: add blas/base/zgemv](https://github.com/stdlib-js/stdlib/pull/10237)
[#11087: refactor: update the implementation of blas/base/dsymv](https://github.com/stdlib-js/stdlib/pull/11087)
[#2839: refactor: update implementation for blas/base/sspmv](https://github.com/stdlib-js/stdlib/pull/2839)
[#2840: refactor: update implementation for blas/base/dspmv](https://github.com/stdlib-js/stdlib/pull/2840)
[#7142: feat: add C implementation for blas/base/ssymv](https://github.com/stdlib-js/stdlib/pull/7142)

zgemv performs y = α*op(A)*x + β*y for complex double precision, where op(A) is A, Aᵀ or Aᴴ:

zgemv( order, trans, M, N, α, A, LDA, x, strideX, β, y, strideY )
zgemv.ndarray( trans, M, N, α, A, sa1, sa2, offsetA, x, strideX, offsetX, β, y, strideY, offsetY )

The dsymv and *spmv PRs are refactors moving those packages onto the stride-based ndarray form, replacing order and LDA with a stride per dimension.

2. blas/base/ndarray/*

The largest category, and the one where most of my merged work sits. Every package here takes a single array-like argument holding ndarrays, with shape, strides, offset and dtype read from the objects themselves.

Merged PRs
[#12817: feat: add blas/base/ndarray/dgemv](https://github.com/stdlib-js/stdlib/pull/12817)
[#12818: feat: add blas/base/ndarray/sgemv](https://github.com/stdlib-js/stdlib/pull/12818)
[#12908: feat: add blas/base/ndarray/ggemv](https://github.com/stdlib-js/stdlib/pull/12908)
[#13149: feat: add blas/base/ndarray/cgemv](https://github.com/stdlib-js/stdlib/pull/13149)

These perform y = α*op(A)*x + β*y, where op(A) is A, Aᵀ or Aᴴ, α and β are scalars, x and y are vectors, and A is an M by N matrix. The corresponding base implementation contains parameters:

dgemv.ndarray( trans, M, N, α, A, sa1, sa2, oa, x, sx, ox, β, y, sy, oy )

Ndarray-object Implementation:

dgemv( [ A, x, y, trans, α, β ] )

A is a two-dimensional ndarray, x and y are one-dimensional, and trans, α and β are zero-dimensional. y is both input and output, and is returned by reference rather than copied.

[#12839: feat: add blas/base/ndarray/dsyr](https://github.com/stdlib-js/stdlib/pull/12839)
[#12838: feat: add blas/base/ndarray/ssyr](https://github.com/stdlib-js/stdlib/pull/12838)
[#12917: feat: add blas/base/ndarray/gsyr](https://github.com/stdlib-js/stdlib/pull/12917)
[#12848: feat: add blas/base/ndarray/dsyr2](https://github.com/stdlib-js/stdlib/pull/12848)
[#12847: feat: add blas/base/ndarray/ssyr2](https://github.com/stdlib-js/stdlib/pull/12847)

syr performs the symmetric rank 1 operation A = α*x*xᵀ + A and syr2 the symmetric rank 2 operation A = α*x*yᵀ + α*y*xᵀ + A, where A is an N by N symmetric matrix of which only the triangle named by uplo is referenced and updated. The corresponding base implementations contain parameters:

dsyr.ndarray( uplo, N, α, x, sx, ox, A, sa1, sa2, oa )
dsyr2.ndarray( uplo, N, α, x, sx, ox, y, sy, oy, A, sa1, sa2, oa )

Ndarray-object Implementation:

dsyr( [ A, x, uplo, α ] )
dsyr2( [ A, x, y, uplo, α ] )

Because A is read and written in the same pass, the loop must consume x[i] and y[i] before the i-th row is modified.

[#12698: feat: add blas/base/ndarray/dger](https://github.com/stdlib-js/stdlib/pull/12698)
[#12699: feat: add blas/base/ndarray/sger](https://github.com/stdlib-js/stdlib/pull/12699)
[#13467: feat: add blas/base/ndarray/gger](https://github.com/stdlib-js/stdlib/pull/13467)

ger performs the general rank 1 operation A = α*x*yᵀ + A, the non-symmetric counterpart of syr2, where the whole of A is updated rather than one triangle:

dger.ndarray( M, N, α, x, sx, ox, y, sy, oy, A, sa1, sa2, oa )
[#12984: feat: add blas/base/ndarray/ssymv](https://github.com/stdlib-js/stdlib/pull/12984)
[#12995: feat: add blas/base/ndarray/dspmv](https://github.com/stdlib-js/stdlib/pull/12995)
[#13023: feat: add blas/base/ndarray/dspr](https://github.com/stdlib-js/stdlib/pull/13023)
[#13021: feat: add blas/base/ndarray/sspr](https://github.com/stdlib-js/stdlib/pull/13021)

symv computes y = α*A*x + β*y for a symmetric A. The sp* packages are the packed equivalents, where A is supplied as AP, a single contiguous vector holding only one triangle:

dspmv.ndarray( uplo, N, α, AP, oap, x, sx, ox, β, y, sy, oy )
dspr.ndarray( uplo, N, α, x, sx, ox, AP, sap, oap )

AP can be thought of as a longer global vector containing the packed triangle of some N by N symmetric matrix, with the offset selecting where it begins. Because the stored rows have unequal lengths, the index mapping here is arithmetic rather than a pair of stride multiplications.

[#13065: feat: add blas/base/ndarray/dtrmv](https://github.com/stdlib-js/stdlib/pull/13065)
[#13067: feat: add blas/base/ndarray/strmv](https://github.com/stdlib-js/stdlib/pull/13067)
[#13083: feat: add blas/base/ndarray/dtrsv](https://github.com/stdlib-js/stdlib/pull/13083)
[#13084: feat: add blas/base/ndarray/strsv](https://github.com/stdlib-js/stdlib/pull/13084)

trmv computes x = op(A)*x and trsv solves op(A)*x = b, where A is an N by N unit or non-unit, upper or lower triangular matrix. A unit triangular matrix is one whose diagonal elements are all 1, in which case the diagonal is never read:

dtrmv.ndarray( uplo, trans, diag, N, A, sa1, sa2, oa, x, sx, ox )
dtrsv.ndarray( uplo, trans, diag, N, A, sa1, sa2, oa, x, sx, ox )
[#13531: feat: add blas/base/ndarray/dgemm](https://github.com/stdlib-js/stdlib/pull/13531)
[#13532: feat: add blas/base/ndarray/sgemm](https://github.com/stdlib-js/stdlib/pull/13532)
[#13533: feat: add blas/base/ndarray/ggemm](https://github.com/stdlib-js/stdlib/pull/13533)

The Level 3 routines, performing C = α*op(A)*op(B) + β*C, with op(A) an M by K matrix, op(B) a K by N matrix and C an M by N matrix:

dgemm.ndarray( transA, transB, M, N, K, α, A, sa1, sa2, oa, B, sb1, sb2, ob, β, C, sc1, sc2, oc )

Ndarray-object Implementation:

dgemm( [ A, B, C, transA, transB, α, β ] )

Since both A and B carry their own stride pair, a transpose is a stride swap performed before the kernel runs rather than a separate loop nest.

Level 1 packages, all following the f( [ x, ... ] ) form:

[#11894: feat: add blas/base/ndarray/cswap](https://github.com/stdlib-js/stdlib/pull/11894)
[#11899: feat: add blas/base/ndarray/zswap](https://github.com/stdlib-js/stdlib/pull/11899)
[#11919: feat: add blas/base/ndarray/dscal](https://github.com/stdlib-js/stdlib/pull/11919)
[#11920: feat: add blas/base/ndarray/sscal](https://github.com/stdlib-js/stdlib/pull/11920)
[#11944: feat: add blas/base/ndarray/cscal](https://github.com/stdlib-js/stdlib/pull/11944)
[#11946: feat: add blas/base/ndarray/gscal](https://github.com/stdlib-js/stdlib/pull/11946)
[#11956: feat: add blas/base/ndarray/zscal](https://github.com/stdlib-js/stdlib/pull/11956)
[#12003: feat: add blas/base/ndarray/csscal](https://github.com/stdlib-js/stdlib/pull/12003)
[#12015: feat: add blas/base/ndarray/zdscal](https://github.com/stdlib-js/stdlib/pull/12015)
[#12056: feat: add blas/base/ndarray/dnrm2](https://github.com/stdlib-js/stdlib/pull/12056)
[#12156: feat: add blas/base/ndarray/snrm2](https://github.com/stdlib-js/stdlib/pull/12156)
[#12206: feat: add blas/base/ndarray/gnrm2](https://github.com/stdlib-js/stdlib/pull/12206)
[#12232: feat: add blas/base/ndarray/scnrm2](https://github.com/stdlib-js/stdlib/pull/12232)
[#12233: feat: add blas/base/ndarray/dznrm2](https://github.com/stdlib-js/stdlib/pull/12233)
[#12283: feat: add blas/base/ndarray/scasum](https://github.com/stdlib-js/stdlib/pull/12283)
[#12396: feat: add blas/base/ndarray/dzasum](https://github.com/stdlib-js/stdlib/pull/12396)
[#12284: feat: add blas/base/ndarray/dsdot](https://github.com/stdlib-js/stdlib/pull/12284)
[#12285: feat: add blas/base/ndarray/sdsdot](https://github.com/stdlib-js/stdlib/pull/12285)
[#12397: feat: add blas/base/ndarray/idamax](https://github.com/stdlib-js/stdlib/pull/12397)
[#12403: feat: add blas/base/ndarray/isamax](https://github.com/stdlib-js/stdlib/pull/12403)
[#12402: feat: add blas/base/ndarray/igamax](https://github.com/stdlib-js/stdlib/pull/12402)

dsdot and sdsdot are worth singling out: both take single-precision inputs but accumulate the dot product in double precision, which is the entire reason the routines exist, since accumulating a long single-precision sum in single precision loses badly to rounding.

An earlier gger attempt, [#12882](https://github.com/stdlib-js/stdlib/pull/12882), was closed and re-landed as [#13467](https://github.com/stdlib-js/stdlib/pull/13467) after review feedback on the accessor strategy for generic dtypes.

Open PRs
[#12456: feat: add blas/base/ndarray/drot](https://github.com/stdlib-js/stdlib/pull/12456)
[#12510: feat: add blas/base/ndarray/srot](https://github.com/stdlib-js/stdlib/pull/12510)
[#12873: feat: add blas/base/ndarray/drotm](https://github.com/stdlib-js/stdlib/pull/12873)
[#12872: feat: add blas/base/ndarray/srotm](https://github.com/stdlib-js/stdlib/pull/12872)
[#12983: feat: add blas/base/ndarray/dsymv](https://github.com/stdlib-js/stdlib/pull/12983)
[#12997: feat: add blas/base/ndarray/sspmv](https://github.com/stdlib-js/stdlib/pull/12997)

rot applies a plane rotation to a pair of vectors; rotm applies a modified Givens rotation, which takes a five-element parameter array encoding the rotation matrix in a flag-plus-coefficients form.

3. blas/ext/base/*

Routines that are BLAS-shaped but have no counterpart in the reference specification.

Merged PRs
[#13758: feat: add blas/ext/base/dtriu](https://github.com/stdlib-js/stdlib/pull/13758)
[#13759: feat: add blas/ext/base/striu](https://github.com/stdlib-js/stdlib/pull/13759)
[#13896: feat: add blas/ext/base/ctriu](https://github.com/stdlib-js/stdlib/pull/13896)
[#13900: feat: add blas/ext/base/ztriu](https://github.com/stdlib-js/stdlib/pull/13900)
[#13580: feat: add blas/ext/base/gtriu](https://github.com/stdlib-js/stdlib/pull/13580)
[#13863: feat: add blas/ext/base/dtril](https://github.com/stdlib-js/stdlib/pull/13863)
[#13866: feat: add blas/ext/base/stril](https://github.com/stdlib-js/stdlib/pull/13866)
[#13921: feat: add blas/ext/base/ctril](https://github.com/stdlib-js/stdlib/pull/13921)
[#13923: feat: add blas/ext/base/ztril](https://github.com/stdlib-js/stdlib/pull/13923)
[#13867: feat: add blas/ext/base/gtril](https://github.com/stdlib-js/stdlib/pull/13867)

triu copies the upper triangular part of a matrix A into another matrix B, and tril copies the lower triangular part. k is the diagonal the copy is measured from: k = 0 is the main diagonal, k > 0 a super-diagonal, and k < 0 a sub-diagonal, so a negative k for triu copies the upper triangle plus one or more sub-diagonals.

Native Implementation:

dtriu( order, M, N, k, A, LDA, B, LDB )
dtril( order, M, N, k, A, LDA, B, LDB )

Ndarray Implementation:

dtriu.ndarray( M, N, k, A, sa1, sa2, offsetA, B, sb1, sb2, offsetB )
dtril.ndarray( M, N, k, A, sa1, sa2, offsetA, B, sb1, sb2, offsetB )
[#13956: feat: add blas/ext/base/dtriu2tril](https://github.com/stdlib-js/stdlib/pull/13956)
[#13960: feat: add blas/ext/base/striu2tril](https://github.com/stdlib-js/stdlib/pull/13960)
[#13980: feat: add blas/ext/base/gtriu2tril](https://github.com/stdlib-js/stdlib/pull/13980)
[#14033: feat: add blas/ext/base/dtril2triu](https://github.com/stdlib-js/stdlib/pull/14033)
[#14064: feat: add blas/ext/base/gtril2triu](https://github.com/stdlib-js/stdlib/pull/14064)

triu2tril reflects the upper triangular part of A into the lower triangular part of B, and tril2triu does the reverse. Given a single stored triangle these reconstruct the full symmetric matrix in one pass:

dtriu2tril( order, M, N, k, A, LDA, B, LDB )
dtriu2tril.ndarray( M, N, k, A, sa1, sa2, offsetA, B, sb1, sb2, offsetB )

Since A and B carry independent strides, the reflection is not a second pass over the output — writing with sb1 and sb2 swapped is what performs it.

Open PRs
[#14048: feat: add blas/ext/base/stril2triu](https://github.com/stdlib-js/stdlib/pull/14048)
[#13990: feat: add blas/ext/base/ctriu2tril](https://github.com/stdlib-js/stdlib/pull/13990)
[#14013: feat: add blas/ext/base/ztriu2tril](https://github.com/stdlib-js/stdlib/pull/14013)
[#14100: feat: add blas/ext/base/ctril2triu](https://github.com/stdlib-js/stdlib/pull/14100)
[#14068: feat: add blas/ext/base/ztril2triu](https://github.com/stdlib-js/stdlib/pull/14068)

These five complete the family across all five dtypes.

Open PRs reviewed
[#6019: feat: add blas/ext/base/dnancusumkbn2](https://github.com/stdlib-js/stdlib/pull/6019)

Computes the cumulative sum of a double-precision vector while ignoring NaN, using a second-order Kahan–Babuška compensated summation scheme. The correctness question here is floating-point error accumulation rather than indexing, so the review turned on whether the compensation terms were carried and applied in the right order.

4. blas/ext/base/ndarray/*

The ndarray-object form of the triangular family, all merged.

Merged PRs
[#14089: feat: add blas/ext/base/ndarray/dtriu](https://github.com/stdlib-js/stdlib/pull/14089)
[#14102: feat: add blas/ext/base/ndarray/striu](https://github.com/stdlib-js/stdlib/pull/14102)
[#14104: feat: add blas/ext/base/ndarray/ctriu](https://github.com/stdlib-js/stdlib/pull/14104)
[#14105: feat: add blas/ext/base/ndarray/ztriu](https://github.com/stdlib-js/stdlib/pull/14105)
[#14107: feat: add blas/ext/base/ndarray/gtriu](https://github.com/stdlib-js/stdlib/pull/14107)
[#14198: feat: add blas/ext/base/ndarray/dtril](https://github.com/stdlib-js/stdlib/pull/14198)
[#14200: feat: add blas/ext/base/ndarray/stril](https://github.com/stdlib-js/stdlib/pull/14200)
[#14203: feat: add blas/ext/base/ndarray/ctril](https://github.com/stdlib-js/stdlib/pull/14203)
[#14204: feat: add blas/ext/base/ndarray/ztril](https://github.com/stdlib-js/stdlib/pull/14204)
[#14195: feat: add blas/ext/base/ndarray/gtril](https://github.com/stdlib-js/stdlib/pull/14195)

Ndarray-object Implementation:

dtriu( [ A, B, k ] )
dtril( [ A, B, k ] )

A and B are two-dimensional ndarrays and k is a zero-dimensional one. M, N, LDA, LDB and order are all recovered from the ndarray metadata, so a mismatched leading dimension is not expressible here. k is a generic-dtype scalar rather than int8, since unlike a transpose flag its useful range depends on the matrix dimensions.

[#14231: feat: add blas/ext/base/ndarray/dtriu2tril](https://github.com/stdlib-js/stdlib/pull/14231)
[#14230: feat: add blas/ext/base/ndarray/striu2tril](https://github.com/stdlib-js/stdlib/pull/14230)
[#14233: feat: add blas/ext/base/ndarray/gtriu2tril](https://github.com/stdlib-js/stdlib/pull/14233)
[#14234: feat: add blas/ext/base/ndarray/dtril2triu](https://github.com/stdlib-js/stdlib/pull/14234)
[#14235: feat: add blas/ext/base/ndarray/gtril2triu](https://github.com/stdlib-js/stdlib/pull/14235)
dtriu2tril( [ A, B, k ] )
dtril2triu( [ A, B, k ] )

These landed quickly because the kernels underneath were already merged and tested; the remaining gaps in this namespace are waiting on their blas/ext/base/* counterparts above.

5. Enum support for Level 2 and Level 3 blas/base/* routines

A cross-cutting refactor rather than new packages, so it is listed separately from the namespace work above. Every routine here already existed; what changed is how its option arguments are validated and carried.

The old form validated with a boolean predicate, which reports whether a value is acceptable but returns nothing usable:

if ( !isMatrixTriangle( uplo ) ) {
    throw new TypeError( ... );
}

The new form resolves instead, accepting either a string or the matching enumerated integer and returning a canonical value or null:

u = resolveStr( uplo );
if ( u === null ) {
    throw new TypeError( ... );
}

stdlib provides one resolver family per option — matrix-triangle-* for uplo, transpose-operation-* for trans, layout-* for order, diagonal-type-* for diag, operation-side-* for side — each with resolve-str, resolve-enum, str2enum and enum2str members. This is what allows an option flag to travel as a zero-dimensional int8 ndarray, which the ndarray-object packages require and which a compiled C or WebAssembly kernel can accept where a JavaScript string cannot.

Merged PRs

gemm and gemv:

[#12131: refactor: replace isMatrixTranspose with resolveStr in blas/base/dgemm](https://github.com/stdlib-js/stdlib/pull/12131)
[#12280: refactor: replace isMatrixTranspose with resolveStr in blas/base/sgemm](https://github.com/stdlib-js/stdlib/pull/12280)
[#12281: refactor: replace isMatrixTranspose with resolveStr in blas/base/ggemm](https://github.com/stdlib-js/stdlib/pull/12281)
[#12422: refactor: replace isMatrixTranspose with resolveStr in blas/base/dgemv](https://github.com/stdlib-js/stdlib/pull/12422)
[#12421: refactor: replace isMatrixTranspose with resolveStr in blas/base/sgemv](https://github.com/stdlib-js/stdlib/pull/12421)
[#12423: refactor: replace isMatrixTranspose with resolveStr in blas/base/ggemv](https://github.com/stdlib-js/stdlib/pull/12423)
[#12825: refactor: replace isMatrixTranspose with resolveTrans in *gemv packages](https://github.com/stdlib-js/stdlib/pull/12825)

Symmetric rank 1 and rank 2 updates:

[#13402: refactor: add support for enums in blas/base/dsyr](https://github.com/stdlib-js/stdlib/pull/13402)
[#13403: refactor: add support for enums in blas/base/ssyr](https://github.com/stdlib-js/stdlib/pull/13403)
[#13447: refactor: add support for enums in blas/base/gsyr](https://github.com/stdlib-js/stdlib/pull/13447)
[#13433: refactor: add support for enums in blas/base/dsyr2](https://github.com/stdlib-js/stdlib/pull/13433)
[#13434: refactor: add support for enums in blas/base/ssyr2](https://github.com/stdlib-js/stdlib/pull/13434)

Symmetric and packed matrix-vector products:

[#13501: refactor: add support for enums in blas/base/dsymv](https://github.com/stdlib-js/stdlib/pull/13501)
[#13500: refactor: add support for enums in blas/base/ssymv](https://github.com/stdlib-js/stdlib/pull/13500)
[#13502: refactor: add support for enums in blas/base/dspmv](https://github.com/stdlib-js/stdlib/pull/13502)
[#13503: refactor: add support for enums in blas/base/sspmv](https://github.com/stdlib-js/stdlib/pull/13503)
[#13455: refactor: add support for enums in blas/base/dspr](https://github.com/stdlib-js/stdlib/pull/13455)
[#13456: refactor: add support for enums in blas/base/sspr](https://github.com/stdlib-js/stdlib/pull/13456)

Triangular routines:

[#13509: refactor: add support for enums in blas/base/strmv](https://github.com/stdlib-js/stdlib/pull/13509)
[#13518: refactor: add support for enums in blas/base/dtrsv](https://github.com/stdlib-js/stdlib/pull/13518)
[#13519: refactor: add support for enums in blas/base/strsv](https://github.com/stdlib-js/stdlib/pull/13519)

The triangular routines were migrated last since they carry uplo, trans and diag together, meaning three resolvers per package and a correspondingly larger validation surface.

### Current state

TODO: add a summary of the current state of the project.

### What remains

TODO: add a summary of what remains left to do. If there is a tracking issue, include a link to that issue.

## Challenges and lessons learned

TODO: add a summary of any unexpected challenges that you faced, along with any lessons learned during the course of your project.

## Conclusion

TODO: add a report summary and include any acknowledgments (e.g., shout outs to contributors/maintainers who helped out along the way, etc).
