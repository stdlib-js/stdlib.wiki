## About me

Hello 👋. I am Gunj Joshi, from Banswara, Rajasthan, India. I am a pre-final year undergraduate at Indian Institute of Information Technology, Kottayam, Kerala, India. It has been an year since I started my open-source journey, and believe me, it has been a great ride! Apart from stdlib, my interests include mathematics (which might be evident from [my GSoC project](https://summerofcode.withgoogle.com/programs/2024/projects/PVwSgrbG)) and sports.

## Project overview

The goals of my project included adding `C` implementations for various base special mathematical functions. Along with that, I also worked on adding single-precision variants for pre-existing functions. To achieve this, I followed certain reference implementations, some of which include:
- [FreeBSD](https://svnweb.freebsd.org/base/release/)
- [Cephes](https://svnweb.freebsd.org/base/release/)
- [Boost](https://github.com/boostorg/math/tree/develop/include/boost/math/special_functions) and a few others.

The approach for developing a certain C implementation from the reference implementation to its stdlib equivalent included quite a few things, out of which some are as follows:
- Using a relevant [`napi`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/@stdlib/math/base/napi/) function, in order to match the function signature.<br><br>For instance, [`binomcoef`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/%40stdlib/math/base/special/binomcoef), has the following signature:
```c
double stdlib_base_binomcoef( const int64_t n, const int64_t k ) {
```
It takes in two `64-bit` integers, and gives a number of type `double` as output.
In order to achieve this, I worked on adding [`LL_D`](https://github.com/stdlib-js/stdlib/pull/2726) in [`math/base/napi/binary`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/@stdlib/math/base/napi/binary), which was as follows:
```c
napi_value stdlib_math_base_napi_ll_d( napi_env env, napi_callback_info info, double (*fcn)( double, int64_t, int64_t ) )
```
- Replacing certain functions used in reference implementations with their stdlib equivalents. For instance, replacing [`scalbn`](https://svnweb.freebsd.org/base/release/12.2.0/lib/msun/src/s_scalbn.c?revision=367086&view=markup) in [`FreeBSD` implementation for `rempio2`](https://svnweb.freebsd.org/base/release/12.2.0/lib/msun/src/e_rem_pio2.c?revision=367086&view=markup) by [`ldexp`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/%40stdlib/math/base/special/ldexp), which is the appropriate stdlib equivalent.<br>

and a few more tweaks to follow the conventions used in stdlib.

In order to develop single-precision implementations, certain conventions and methods were followed, some of which include:
- Choosing an appropriate reference implementation.
- Modifying tests to suit single-precision calculations, along with changing the range of the test fixtures.<br> For example,
In [`math/base/special/ln`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/%40stdlib/math/base/special/ln), for testing subnormal inputs, we use the range as:
```julia
x = range( 1.0e-309, stop = 1.0e-312, length = 500 );
```
But, in [`math/base/special/lnf`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/%40stdlib/math/base/special/lnf), we use a smaller range, as it is only for single-precision values.
```julia
x = range( 1.0e-39, stop = 1.40129846e-45, length = 500 );
```
- Modifying the algorithm to align with single-precision arithmetic, whether it is casting expressions to `float32` after each arithmetic operation in `JavaScript` using [`float64ToFloat32`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/%40stdlib/number/float64/base/to-float32), or using a suffix `f` for every decimal number in `C`.
<br>For example,<br>

Double-precision in `JavaScript`:
```javascript
var a = 2.5;
var b = 1.5e3;

var c = a + b;
```
Single-precision in `JavaScript`:
```javascript
var float64ToFloat32 = require( '@stdlib/number/float64/base/to-float32' );

var a = 2.5;
var b = 1.5e3;

var c = float64ToFloat32( float64ToFloat32( a ) + float64ToFloat32( b ) );
```

Double-precision in `C`:
```c
double a = 2.5;
double b = 1.5e3;

double c = a + b;
```
Single-precision in `C`:
```c
float a = 2.5f;
float b = 1.5e3f;

float c = a + b;
```

Along with these, some updates were also made in existing packages to make sure they are up to the mark.

## Project recap

I started out with adding the `C` implementations for various base special mathematical functions. I generated a topological sort using: 
```bash
node ./lib/node_modules/@stdlib/_tools/pkgs/toposort/bin/cli $PWD/lib/node_modules/@stdlib/math/base
```
to identify all the dependencies, with the help of which I made this [dependency diagram](https://drive.google.com/file/d/1IXWOhV_Zi1nEPIA_wKGogSVvUhywTmzs/view?usp=sharing). With the help of this diagram, I was able to work on those packages first, which could unlock several others. For instance, most of the trigonometric functions were dependent on [`rempio2`](https://github.com/stdlib-js/stdlib/pull/2279), and thus it was among the first ones to be focused upon. After I completed most of the `C` implementations, I moved towards adding single-precision variants for the packages whose double-precision variants we already had. 

In order to develop the `C` implementations or to add single-precision packages, I followed the steps which were explained in the previous section.

### Completed work

TODO: include a list of links to all relevant PRs along with a short description for each. For small bug fix PRs, you can group them together and describe them as, e.g., "various maintenance work".

Everything that I did till now can be categorized in four major categories:
- Adding C implementations for various base special mathematical functions.
- Adding single-precision variants of pre-existing functions.
- Adding new packages
- Various other maintenance work

Let us have an overview for each one of them:

#### Adding C implementations for various base special mathematical functions:

- [feat: add C implementation for `math/base/special/bessely0`](https://github.com/stdlib-js/stdlib/pull/2780)
- [feat: add C implementation for `math/base/special/besselj0`](https://github.com/stdlib-js/stdlib/pull/2774)
- [feat: add C implementation for math/base/special/binomcoefln](https://github.com/stdlib-js/stdlib/pull/2769)
- [feat: add C implementation for `math/base/special/trigamma`](https://github.com/stdlib-js/stdlib/pull/2751)
- [feat: add C implementation for `math/base/special/betaln`](https://github.com/stdlib-js/stdlib/pull/2743)
- [feat: add C implementation for `math/base/special/gamma1pm1`](https://github.com/stdlib-js/stdlib/pull/2741)
- [feat: add C implementation for `math/base/special/factorialln`](https://github.com/stdlib-js/stdlib/pull/2731)
- [feat: add C implementation for `math/base/special/binomcoef`](https://github.com/stdlib-js/stdlib/pull/2729)
- [feat: add C implementation for `math/base/special/sinc`](https://github.com/stdlib-js/stdlib/pull/2705)
- [feat: add C implementation for `math/base/special/fresnel`](https://github.com/stdlib-js/stdlib/pull/2689)
- 

#### Adding single-precision variants of pre-existing functions:

- [feat: add `math/base/assert/is-integerf`](https://github.com/stdlib-js/stdlib/pull/2762)
- [feat: add `math/base/special/roundf`](https://github.com/stdlib-js/stdlib/pull/2725)
-

#### Adding new packages:

- [feat: add `F_I` in `math/base/napi/unary`](https://github.com/stdlib-js/stdlib/pull/2768)
- [feat: add `constants/float32/min-base2-exponent-subnormal`](https://github.com/stdlib-js/stdlib/pull/2750)
- [feat: add `constants/float32/max-base2-exponent-subnormal`](https://github.com/stdlib-js/stdlib/pull/2749)
- [feat: add `constants/float32/max-base2-exponent`](https://github.com/stdlib-js/stdlib/pull/2748)
- [feat: add `LL_D` in `math/base/napi/binary`](https://github.com/stdlib-js/stdlib/pull/2726)
-

#### Various other maintenance work:

- [docs: update function description in `math/base/special/log`](https://github.com/stdlib-js/stdlib/pull/2808)
- [fix: correct include directory name for `constants/float32/max-base2-exponent-subnormal`](https://github.com/stdlib-js/stdlib/pull/2797)
- [fix: correct include directory name for `constants/float32/max-base2-exponent`](https://github.com/stdlib-js/stdlib/pull/2796)
- [fix: correct include directory name for constants/float32/min-base2-exponent-subnormal](https://github.com/stdlib-js/stdlib/pull/2795)
- [docs: add comment, revert to previous tolerance in math/base/special/factorialln](https://github.com/stdlib-js/stdlib/pull/2778)
- [feat!: fix function name and update docs](https://github.com/stdlib-js/stdlib/pull/2777)
- [bench: remove irrelevant benchmark, update `boost` link in `math/base/special/gamma-delta-ratio`](https://github.com/stdlib-js/stdlib/pull/2776)
- [docs: compare `n` with `integer`, not a `double` in `math/base/special/binomcoefln`](https://github.com/stdlib-js/stdlib/pull/2775)
- [docs: update function description comments in `math/base/special/betaln`](https://github.com/stdlib-js/stdlib/pull/2766)
- [docs: update license header and remove `stdlib` include in `math/base/special/trigamma`](https://github.com/stdlib-js/stdlib/pull/2765)
- [docs: update license header in `math/base/special/gamma1pm1`](https://github.com/stdlib-js/stdlib/pull/2764)
- [bench: update sample value in `math/base/assert/is-integer`](https://github.com/stdlib-js/stdlib/pull/2763)
- [bench: use `float` instead of `double` in benchmarks for `math/base/special/truncf`](https://github.com/stdlib-js/stdlib/pull/2761)
- [docs: update comment to use 8 bits in `constants/float32/max-base2-exponent-subnormal`](https://github.com/stdlib-js/stdlib/pull/2756)
- [refactor: use `int64_t`, check last bit, cast to `double` in `math/base/special/binomcoef`](https://github.com/stdlib-js/stdlib/pull/2733)
- [docs: remove comments, set `isNegative` to `uint8_t` in `math/base/special/gammaln`](https://github.com/stdlib-js/stdlib/pull/2732)
- [docs: add missing `stdint` includes in examples in `math/base/napi/binary`](https://github.com/stdlib-js/stdlib/pull/2728)
- [docs: use native in `benchmark.native.js` in `math/base/special/gcd`](https://github.com/stdlib-js/stdlib/pull/2709)
- [refactor: correct return value in math/base/special/sincos](https://github.com/stdlib-js/stdlib/pull/2702)
- [test: add missing tests, return `NaN` in `math/base/special/powm1`](https://github.com/stdlib-js/stdlib/pull/2701)
- [style: correct spacing and return format in `math/base/special/fresnel`](https://github.com/stdlib-js/stdlib/pull/2700)
- [docs: remove `stdint` include, return F`loat64Array` in `math/base/special/sincospi`](https://github.com/stdlib-js/stdlib/pull/2699)
- 

### Current state

TODO: add a summary of the current state of the project.

### What remains

TODO: add a summary of what remains left to do. If there is a tracking issue, include a link to that issue.

## Challenges and lessons learned

TODO: add a summary of any unexpected challenges that you faced, along with any lessons learned during the course of your project.

## Conclusion

TODO: add a report summary and include any acknowledgments (e.g., shout outs to contributors/maintainers who helped out along the way, etc).
