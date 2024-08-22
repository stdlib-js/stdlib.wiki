## About me

Hello 👋. I am Gunj Joshi, from Banswara, Rajasthan, India. I am a pre-final year undergraduate at Indian Institute of Information Technology, Kottayam, Kerala, India. It has been an year since I started my open-source journey, and believe me, it has been a great ride! Apart from stdlib, my interests include mathematics (which might be evident from [my GSoC project](https://summerofcode.withgoogle.com/programs/2024/projects/PVwSgrbG)) and sports.

## Project overview

The goals of my project included adding C implementations for various base special mathematical functions. Along with that, I also worked on adding single-precision variants for pre-existing functions. To achieve this, I followed certain reference implementations, some of which include:

-   [FreeBSD](https://svnweb.freebsd.org/base/release/)
-   [Cephes](https://svnweb.freebsd.org/base/release/)
-   [Boost](https://github.com/boostorg/math/tree/develop/include/boost/math/special_functions) and a few others.

The approach for developing a certain C implementation from the reference implementation to its stdlib equivalent included quite a few things, out of which some are as follows:

-   Using a relevant [`napi`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/@stdlib/math/base/napi/) function, in order to match the function signature.

    For instance, [`binomcoef`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/%40stdlib/math/base/special/binomcoef), has the following signature:

    ```c
    double stdlib_base_binomcoef( const int64_t n, const int64_t k ) {
    ```

    It takes in two `64-bit` integers, and gives a number of type `double` as output.

    In order to achieve this, I worked on adding [`LL_D`](https://github.com/stdlib-js/stdlib/pull/2726) in [`math/base/napi/binary`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/@stdlib/math/base/napi/binary), which was as follows:

    ```c
    napi_value stdlib_math_base_napi_ll_d( napi_env env, napi_callback_info info, double (*fcn)( double, int64_t, int64_t ) )
    ```

-   Replacing certain functions used in reference implementations with their stdlib equivalents. For instance, replacing [`scalbn`](https://svnweb.freebsd.org/base/release/12.2.0/lib/msun/src/s_scalbn.c?revision=367086&view=markup) in [`FreeBSD` implementation for `rempio2`](https://svnweb.freebsd.org/base/release/12.2.0/lib/msun/src/e_rem_pio2.c?revision=367086&view=markup) by [`ldexp`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/%40stdlib/math/base/special/ldexp), which is the appropriate stdlib equivalent.

-   ...and a few more tweaks to follow the conventions used in stdlib.

In order to develop single-precision implementations, certain conventions and methods were followed, some of which include:

-   Choosing an appropriate reference implementation.

-   Modifying tests to suit single-precision calculations, along with changing the range of the test fixtures.<br> For example, in [`math/base/special/ln`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/%40stdlib/math/base/special/ln), for testing subnormal inputs, we use the range as:

	```julia
	x = range( 1.0e-309, stop = 1.0e-312, length = 500 );
	```

	But, in [`math/base/special/lnf`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/%40stdlib/math/base/special/lnf), we use a smaller range, as it is only for single-precision values.

	```julia
	x = range( 1.0e-39, stop = 1.40129846e-45, length = 500 );
	```

-   Modifying the algorithm to align with single-precision arithmetic, whether it is casting expressions to `float32` after each arithmetic operation in JavaScript using [`float64ToFloat32`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/%40stdlib/number/float64/base/to-float32), or using a suffix `f` for every decimal number in C. For example,

	Double-precision in JavaScript:
	
	```javascript
	var a = 2.5;
	var b = 1.5e3;
	
	var c = a + b;
	```
	
	Single-precision in JavaScript:
	
	```javascript
	var float64ToFloat32 = require( '@stdlib/number/float64/base/to-float32' );
	
	var a = 2.5;
	var b = 1.5e3;
	
	var c = float64ToFloat32( float64ToFloat32( a ) + float64ToFloat32( b ) );
	```
	
	Double-precision in C:
	
	```c
	double a = 2.5;
	double b = 1.5e3;
	
	double c = a + b;
	```
	
	Single-precision in C:
	
	```c
	float a = 2.5f;
	float b = 1.5e3f;
	
	float c = a + b;
	```

Along with these, some updates were also made in existing packages to make sure they are up to the mark.

## Project recap

I started out with adding the C implementations for various base special mathematical functions. I generated a topological sort using:

```bash
node ./lib/node_modules/@stdlib/_tools/pkgs/toposort/bin/cli $PWD/lib/node_modules/@stdlib/math/base
```

to identify all the dependencies, with the help of which I made this [dependency diagram](https://drive.google.com/file/d/1IXWOhV_Zi1nEPIA_wKGogSVvUhywTmzs/view?usp=sharing). With the help of this diagram, I was able to work on those packages first, which could unlock several others. For instance, most of the trigonometric functions were dependent on [`rempio2`](https://github.com/stdlib-js/stdlib/pull/2279), and thus it was among the first ones to be focused upon. After I completed most of the C implementations, I moved towards adding single-precision variants for the packages whose double-precision variants we already had. 

In order to develop the C implementations or to add single-precision packages, I followed the steps which were explained in the previous section.

### Completed work

Everything that I did until now can be categorized in four major categories:

-   [Adding C implementations for various base special mathematical functions.](https://github.com/stdlib-js/stdlib/wiki/GSoC-2024-%E2%80%90-Gunj-Joshi#adding-c-implementations-for-various-base-special-mathematical-functions)
-   [Adding single-precision variants of pre-existing functions.](https://github.com/stdlib-js/stdlib/wiki/GSoC-2024-%E2%80%90-Gunj-Joshi#adding-single-precision-variants-of-pre-existing-functions)
-   [Adding new packages.](https://github.com/stdlib-js/stdlib/wiki/GSoC-2024-%E2%80%90-Gunj-Joshi#adding-new-packages)
-   [Various other maintenance work.](https://github.com/stdlib-js/stdlib/wiki/GSoC-2024-%E2%80%90-Gunj-Joshi#various-other-maintenance-work)

Let us have an overview for each one of them:

#### Adding C implementations for various base special mathematical functions:

-   [feat: add C implementation for `math/base/special/bessely0`](https://github.com/stdlib-js/stdlib/pull/2780)
-   [feat: add C implementation for `math/base/special/besselj0`](https://github.com/stdlib-js/stdlib/pull/2774)
-   [feat: add C implementation for `math/base/special/binomcoefln`](https://github.com/stdlib-js/stdlib/pull/2769)
-   [feat: add C implementation for `math/base/special/trigamma`](https://github.com/stdlib-js/stdlib/pull/2751)
-   [feat: add C implementation for `math/base/special/betaln`](https://github.com/stdlib-js/stdlib/pull/2743)
-   [feat: add C implementation for `math/base/special/gamma1pm1`](https://github.com/stdlib-js/stdlib/pull/2741)
-   [feat: add C implementation for `math/base/special/factorialln`](https://github.com/stdlib-js/stdlib/pull/2731)
-   [feat: add C implementation for `math/base/special/binomcoef`](https://github.com/stdlib-js/stdlib/pull/2729)
-   [feat: add C implementation for `math/base/special/sinc`](https://github.com/stdlib-js/stdlib/pull/2705)
-   [feat: add C implementation for `math/base/special/fresnel`](https://github.com/stdlib-js/stdlib/pull/2689)
-   [feat: add C implementation for `math/base/special/sincospi`](https://github.com/stdlib-js/stdlib/pull/2687)
-   [feat: add C implementation for `math/base/special/fresnelc`](https://github.com/stdlib-js/stdlib/pull/2680)
-   [feat: add C implementation for `math/base/special/besselj1`](https://github.com/stdlib-js/stdlib/pull/2679)
-   [feat: add C implementation for `math/base/special/fresnels`](https://github.com/stdlib-js/stdlib/pull/2675)
-   [feat!: add C implementation for `math/base/special/truncsd`](https://github.com/stdlib-js/stdlib/pull/2666)
-   [feat: add C implementation for `math/base/special/truncb`](https://github.com/stdlib-js/stdlib/pull/2665)
-   [feat: add C implementation for `math/base/special/gamma-delta-ratio`](https://github.com/stdlib-js/stdlib/pull/2662)
-   [feat: add C implementation for `math/base/special/powm1`](https://github.com/stdlib-js/stdlib/pull/2660)
-   [feat: add C implementation for `math/base/special/binet`](https://github.com/stdlib-js/stdlib/pull/2653)
-   [feat: add C implementation for `math/base/special/cosm1`](https://github.com/stdlib-js/stdlib/pull/2651)
-   [feat: add C implementation for `math/base/special/sincos`](https://github.com/stdlib-js/stdlib/pull/2646)
-   [feat: add C implementation for `math/base/special/gammaln`](https://github.com/stdlib-js/stdlib/pull/2636)
-   [feat!: add C implementation for `math/base/special/ceilsd`](https://github.com/stdlib-js/stdlib/pull/2631)
-   [feat: add C implementation for `math/base/special/ceilb`](https://github.com/stdlib-js/stdlib/pull/2627)
-   [feat: add C implementation for `math/base/special/ceil10`](https://github.com/stdlib-js/stdlib/pull/2626)
-   [feat: add C implementation for `math/base/special/floorb`](https://github.com/stdlib-js/stdlib/pull/2620)
-   [feat: add C implementation for `math/base/special/floor10`](https://github.com/stdlib-js/stdlib/pull/2619)
-   [feat: add C implementation for `math/base/special/factorial`](https://github.com/stdlib-js/stdlib/pull/2618)
-   [feat: add C implementation for `math/base/special/cospi`](https://github.com/stdlib-js/stdlib/pull/2612)
-   [feat: add C implementation for `math/base/special/sinpi`](https://github.com/stdlib-js/stdlib/pull/2610)
-   [feat: add C implementation for `math/base/special/floorsd`](https://github.com/stdlib-js/stdlib/pull/2603)
-   [feat: add C implementation for `math/base/special/ceil2`](https://github.com/stdlib-js/stdlib/pull/2602)
-   [feat: add C implementation for `math/base/special/truncn`](https://github.com/stdlib-js/stdlib/pull/2569)
-   [feat: add C implementation for `math/base/special/roundb`](https://github.com/stdlib-js/stdlib/pull/2544)
-   [feat: add C implementation for `math/base/special/round10`](https://github.com/stdlib-js/stdlib/pull/2538)
-   [feat: add C implementation for `math/base/special/round2`](https://github.com/stdlib-js/stdlib/pull/2537)
-   [feat: add C implementation for `math/base/special/digamma`](https://github.com/stdlib-js/stdlib/pull/2533)
-   [feat: add C implementation for `math/base/special/beta`](https://github.com/stdlib-js/stdlib/pull/2512)
-   [feat: add C implementation for `math/base/special/gamma`](https://github.com/stdlib-js/stdlib/pull/2504)
-   [feat: add C implementation for `math/base/special/floor2`](https://github.com/stdlib-js/stdlib/pull/2503)
-   [feat: add C implementation for `math/base/special/trunc10`](https://github.com/stdlib-js/stdlib/pull/2451)
-   [feat: add C implementation for `math/base/special/cotd`](https://github.com/stdlib-js/stdlib/pull/2443)
-   [feat: add C implementation for `math/base/special/trunc2`](https://github.com/stdlib-js/stdlib/pull/2436)
-   [feat: add C implementation for `math/base/special/tand`](https://github.com/stdlib-js/stdlib/pull/2411)
-   [feat: add C implementation for `math/base/special/havercos`](https://github.com/stdlib-js/stdlib/pull/2410)
-   [feat: add C implementation for `math/base/special/haversin`](https://github.com/stdlib-js/stdlib/pull/2408)
-   [feat: add C implementation for `math/base/special/secd`](https://github.com/stdlib-js/stdlib/pull/2406)
-   [feat: add C implementation for `math/base/special/versin`](https://github.com/stdlib-js/stdlib/pull/2398)
-   [feat: add C implementation for `math/base/special/vercos`](https://github.com/stdlib-js/stdlib/pull/2397)
-   [feat: add C implementation for `math/base/special/cosd`](https://github.com/stdlib-js/stdlib/pull/2393)
-   [feat: add C implementation for `math/base/special/hacovercos`](https://github.com/stdlib-js/stdlib/pull/2388)
-   [feat: add C implementation for `math/base/special/hacoversin`](https://github.com/stdlib-js/stdlib/pull/2387)
-   [feat: add C implementation for `math/base/special/cscd`](https://github.com/stdlib-js/stdlib/pull/2378)
-   [feat: add C implementation for `math/base/special/covercos`](https://github.com/stdlib-js/stdlib/pull/2377)
-   [feat: add C implementation for `math/base/special/cot`](https://github.com/stdlib-js/stdlib/pull/2374)
-   [feat: add C implementation for `math/base/special/tan`](https://github.com/stdlib-js/stdlib/pull/2368)
-   [feat: add C implementation for `math/base/special/csc`](https://github.com/stdlib-js/stdlib/pull/2367)
-   [feat: add C implementation for `math/base/special/coversin`](https://github.com/stdlib-js/stdlib/pull/2361)
-   [feat: add C implementation for `math/base/special/cos`](https://github.com/stdlib-js/stdlib/pull/2352)
-   [feat: add C implementation for `math/base/special/sin`](https://github.com/stdlib-js/stdlib/pull/2349)
-   [feat: add C implementation for `math/base/special/spence`](https://github.com/stdlib-js/stdlib/pull/2298)
-   [feat: add C implementation for `math/base/special/rempio2`](https://github.com/stdlib-js/stdlib/pull/2279)
-   [feat: add C implementation for `math/base/special/exp2`](https://github.com/stdlib-js/stdlib/pull/2277)
-   [feat: add C implementation for `math/base/special/lcm`](https://github.com/stdlib-js/stdlib/pull/2276)
-   [feat: add C implementation for `math/base/special/fibonacci-index`](https://github.com/stdlib-js/stdlib/pull/2272)
-   [feat: add C implementation for `math/base/special/gamma-lanczos-sum-expg-scaled`](https://github.com/stdlib-js/stdlib/pull/1980)
-   [feat: add C implementation for `math/base/special/modf`](https://github.com/stdlib-js/stdlib/pull/1934)
-   [feat: add C implementation for `math/base/special/fast/pow-int`](https://github.com/stdlib-js/stdlib/pull/1919)
-   [feat: add C implementation for `math/base/special/fast/hypot`](https://github.com/stdlib-js/stdlib/pull/1910)
-   [feat: add C implementation for `math/base/special/fast/acosh`](https://github.com/stdlib-js/stdlib/pull/1897)
-   [feat: add C implementation for `math/base/special/fast/abs`](https://github.com/stdlib-js/stdlib/pull/1894)
-   [feat: add C implementation for `math/base/special/boxcox1p`](https://github.com/stdlib-js/stdlib/pull/1883)
-   [feat: add C implementation for `math/base/special/asecd`](https://github.com/stdlib-js/stdlib/pull/1880)
-   [feat: add C implementation for `math/base/special/acotd`](https://github.com/stdlib-js/stdlib/pull/1879)
-   [feat: add C implementation for `math/base/special/acosd`](https://github.com/stdlib-js/stdlib/pull/1871)
-   [feat: add C implementation for `math/base/special/boxcox`](https://github.com/stdlib-js/stdlib/pull/1870)
-   [feat: add C implementation for `math/base/special/bernoulli`](https://github.com/stdlib-js/stdlib/pull/1860)
-   [feat: add C implementation for `math/base/special/gammasgn`](https://github.com/stdlib-js/stdlib/pull/1841)
-   [feat: add C implementation for `math/base/special/gamma-lanczos-sum`](https://github.com/stdlib-js/stdlib/pull/1834)
-   [feat: add C implementation for `math/base/special/csch`](https://github.com/stdlib-js/stdlib/pull/1819)
-   [feat: add C implementation for `math/base/special/negafibonacci`](https://github.com/stdlib-js/stdlib/pull/1813)
-   [feat: add C implementation for `math/base/assert/is-nonnegative-integer`](https://github.com/stdlib-js/stdlib/pull/1746)
-   [feat: add C implementation for `math/base/special/ellipe`](https://github.com/stdlib-js/stdlib/pull/1452)
-   [feat: add C implementation for `math/base/special/riemann-zeta`](https://github.com/stdlib-js/stdlib/pull/2737)

#### Adding single-precision variants of pre-existing functions:

-   [feat: add `math/base/assert/is-integerf`](https://github.com/stdlib-js/stdlib/pull/2762)
-   [feat: add `math/base/special/roundf`](https://github.com/stdlib-js/stdlib/pull/2725)
-   [feat: add `math/base/special/lnf`](https://github.com/stdlib-js/stdlib/pull/2315)
-   [feat: add `math/base/special/asecdf`](https://github.com/stdlib-js/stdlib/pull/2199)
-   [feat: add `math/base/special/rcbrtf`](https://github.com/stdlib-js/stdlib/pull/2185)
-   [feat: add `math/base/special/acscdf`](https://github.com/stdlib-js/stdlib/pull/2148)
-   [feat: add `math/base/special/asindf`](https://github.com/stdlib-js/stdlib/pull/2132)
-   [feat: add `math/base/special/rad2degf`](https://github.com/stdlib-js/stdlib/pull/2127)
-   [feat: add `math/base/special/asecf`](https://github.com/stdlib-js/stdlib/pull/2120)
-   [feat: add `math/base/special/acotf`](https://github.com/stdlib-js/stdlib/pull/2117)
-   [feat: add `math/base/special/acscf`](https://github.com/stdlib-js/stdlib/pull/2111)
-   [feat: add `math/base/special/acosf`](https://github.com/stdlib-js/stdlib/pull/2083)
-   [feat: add `math/base/special/atanf`](https://github.com/stdlib-js/stdlib/pull/2054)
-   [feat: add `math/base/special/asinf`](https://github.com/stdlib-js/stdlib/pull/2030)
-   [feat: add `math/base/special/minf`](https://github.com/stdlib-js/stdlib/pull/2820)
-   [feat: add `math/base/special/maxf`](https://github.com/stdlib-js/stdlib/pull/2816)
-   [feat: add `math/base/special/xlogyf`](https://github.com/stdlib-js/stdlib/pull/2813)
-   [feat: add `math/base/special/logf`](https://github.com/stdlib-js/stdlib/pull/2809)
-   [feat: add `math/base/special/ldexpf`](https://github.com/stdlib-js/stdlib/pull/2805)
-   [feat: add `math/base/special/acotdf`](https://github.com/stdlib-js/stdlib/pull/2799)

#### Adding new packages:

-   [feat: add `F_I` in `math/base/napi/unary`](https://github.com/stdlib-js/stdlib/pull/2768)
-   [feat: add `constants/float32/min-base2-exponent-subnormal`](https://github.com/stdlib-js/stdlib/pull/2750)
-   [feat: add `constants/float32/max-base2-exponent-subnormal`](https://github.com/stdlib-js/stdlib/pull/2749)
-   [feat: add `constants/float32/max-base2-exponent`](https://github.com/stdlib-js/stdlib/pull/2748)
-   [feat: add `LL_D` in `math/base/napi/binary`](https://github.com/stdlib-js/stdlib/pull/2726)
-   [feat: add `constants/float64/max-safe-nth-factorial`](https://github.com/stdlib-js/stdlib/pull/2633)
-   [feat: add `math/base/special/fmod`](https://github.com/stdlib-js/stdlib/pull/2562)
-   [feat: add a function for `dii_d` in `math/base/napi/ternary`](https://github.com/stdlib-js/stdlib/pull/2546)
-   [feat: add `constants/float32/phi`](https://github.com/stdlib-js/stdlib/pull/2249)
-   [feat: add `math/base/special/kernel-log1p`](https://github.com/stdlib-js/stdlib/pull/2144)
-   [feat: add `constants/float32/two-pi`](https://github.com/stdlib-js/stdlib/pull/2126)
-   [feat: add `constants/float32/fourth-pi`](https://github.com/stdlib-js/stdlib/pull/2046)
-   [feat: add `constants/float32/pi`](https://github.com/stdlib-js/stdlib/pull/2042)
-   [feat: add `constants/float32/half-pi`](https://github.com/stdlib-js/stdlib/pull/1953)
-   [feat: add `assert/is-well-formed-string`](https://github.com/stdlib-js/stdlib/pull/1388)
-   [feat: add `assert/is-negative-finite`](https://github.com/stdlib-js/stdlib/pull/1356)
-   [feat: add `constants/float32/max-safe-nth-factorial`](https://github.com/stdlib-js/stdlib/pull/2821)

#### Various other maintenance work:

-   [docs: update function description in `math/base/special/log`](https://github.com/stdlib-js/stdlib/pull/2808)
-   [fix: correct include directory name for `constants/float32/max-base2-exponent-subnormal`](https://github.com/stdlib-js/stdlib/pull/2797)
-   [fix: correct include directory name for `constants/float32/max-base2-exponent`](https://github.com/stdlib-js/stdlib/pull/2796)
-   [fix: correct include directory name for constants/float32/min-base2-exponent-subnormal](https://github.com/stdlib-js/stdlib/pull/2795)
-   [docs: add comment, revert to previous tolerance in math/base/special/factorialln](https://github.com/stdlib-js/stdlib/pull/2778)
-   [feat!: fix function name and update docs](https://github.com/stdlib-js/stdlib/pull/2777)
-   [bench: remove irrelevant benchmark, update `boost` link in `math/base/special/gamma-delta-ratio`](https://github.com/stdlib-js/stdlib/pull/2776)
-   [docs: compare `n` with `integer`, not a `double` in `math/base/special/binomcoefln`](https://github.com/stdlib-js/stdlib/pull/2775)
-   [docs: update function description comments in `math/base/special/betaln`](https://github.com/stdlib-js/stdlib/pull/2766)
-   [docs: update license header and remove `stdlib` include in `math/base/special/trigamma`](https://github.com/stdlib-js/stdlib/pull/2765)
-   [docs: update license header in `math/base/special/gamma1pm1`](https://github.com/stdlib-js/stdlib/pull/2764)
-   [bench: update sample value in `math/base/assert/is-integer`](https://github.com/stdlib-js/stdlib/pull/2763)
-   [bench: use `float` instead of `double` in benchmarks for `math/base/special/truncf`](https://github.com/stdlib-js/stdlib/pull/2761)
-   [docs: update comment to use 8 bits in `constants/float32/max-base2-exponent-subnormal`](https://github.com/stdlib-js/stdlib/pull/2756)
-   [refactor: use `int64_t`, check last bit, cast to `double` in `math/base/special/binomcoef`](https://github.com/stdlib-js/stdlib/pull/2733)
-   [docs: remove comments, set `isNegative` to `uint8_t` in `math/base/special/gammaln`](https://github.com/stdlib-js/stdlib/pull/2732)
-   [docs: add missing `stdint` includes in examples in `math/base/napi/binary`](https://github.com/stdlib-js/stdlib/pull/2728)
-   [docs: use native in `benchmark.native.js` in `math/base/special/gcd`](https://github.com/stdlib-js/stdlib/pull/2709)
-   [refactor: correct return value in math/base/special/sincos](https://github.com/stdlib-js/stdlib/pull/2702)
-   [test: add missing tests, return `NaN` in `math/base/special/powm1`](https://github.com/stdlib-js/stdlib/pull/2701)
-   [style: correct spacing and return format in `math/base/special/fresnel`](https://github.com/stdlib-js/stdlib/pull/2700)
-   [docs: remove `stdint` include, return F`loat64Array` in `math/base/special/sincospi`](https://github.com/stdlib-js/stdlib/pull/2699)
-   [docs: remove unused include from example in `math/base/special/gamma/README.md`](https://github.com/stdlib-js/stdlib/pull/2677)
-   [refactor: use `max-safe-nth-factorial` package in `math/base/special/factorial`](https://github.com/stdlib-js/stdlib/pull/2676)
-   [docs: add `@private` tag in `math/base/special/sincos/lib/native.js`](https://github.com/stdlib-js/stdlib/pull/2672)
-   [docs: use correct comments for variables in `math/base/special/cosm1/test`](https://github.com/stdlib-js/stdlib/pull/2657)
-   [refactor: perform explicit cast](https://github.com/stdlib-js/stdlib/pull/2642)
-   [test: fix tests for native implementation in `math/base/special/ceilsd`](https://github.com/stdlib-js/stdlib/pull/2641)
-   [refactor: remove extra `if` block, use `b` instead of base in `math/base/special/floorsd`](https://github.com/stdlib-js/stdlib/pull/2632)
-   [fix: remove unused include in `math/base/special/factorial`](https://github.com/stdlib-js/stdlib/pull/2624)
-   [docs: use correct notes in `math/base/special/cospi` function descriptions](https://github.com/stdlib-js/stdlib/pull/2623)
-   [refactor: make base argument compulsory in `math/base/special/floorsd`](https://github.com/stdlib-js/stdlib/pull/2617)
-   [test: add tests for negative values in `math/base/special/fmod`](https://github.com/stdlib-js/stdlib/pull/2600)
-   [docs: use correct function name in `math/base/special/gamma-lanczos-sum-expg-scaled/README.md`](https://github.com/stdlib-js/stdlib/pull/2580)
-   [docs: use correct function name in `math/base/special/gamma-lanczos-sum/README.md`](https://github.com/stdlib-js/stdlib/pull/2579)
-   [docs: update `boost` version in `math/base/special/digamma`](https://github.com/stdlib-js/stdlib/pull/2577)
-   [refactor: use stdlib equivalent of `pow` in `math/base/special/roundn`](https://github.com/stdlib-js/stdlib/pull/2539)
-   [docs: add missing `@private` in `math/base/special/round/lib/native.js`](https://github.com/stdlib-js/stdlib/pull/2536)
-   [docs: use correct function name for `math/base/special/gamma_lanczos_sum`](https://github.com/stdlib-js/stdlib/pull/2506)
-   [test: add missing test for `math/base/special/cotd`](https://github.com/stdlib-js/stdlib/pull/2449)
-   [test: add missing tests for `math/base/special/cosd`](https://github.com/stdlib-js/stdlib/pull/2418)
-   [test: add missing tests for `math/base/special/tand`](https://github.com/stdlib-js/stdlib/pull/2417)
-   [docs: use correct function name in example in `math/base/special/hacoversin`](https://github.com/stdlib-js/stdlib/pull/2409)
-   [docs: use descriptive variable names for `math/base/special/sin`](https://github.com/stdlib-js/stdlib/pull/2373)
-   [docs: use significand mask in `math/base/special/rempio2`](https://github.com/stdlib-js/stdlib/pull/2366)
-   [docs: remove long comment from `math/base/special/coversin`](https://github.com/stdlib-js/stdlib/pull/2364)
-   [refactor: reduce tolerance, correct castings for `math/base/special/lnf`](https://github.com/stdlib-js/stdlib/pull/2356)
-   [refactor: use constant packages, remove `stdint`](https://github.com/stdlib-js/stdlib/pull/2355)
-   [docs: style corrections for `math/base/special/lcm`](https://github.com/stdlib-js/stdlib/pull/2296)
-   [refactor: use signed integers for `math/base/special/log2`, as per `FreeBSD`](https://github.com/stdlib-js/stdlib/pull/2295)
-   [refactor: use signed integers for `math/base/special/log10`, as per `FreeBSD`](https://github.com/stdlib-js/stdlib/pull/2294)
-   [refactor: update `math/base/special/log10` to follow `FreeBSD` version `12.2.0`](https://github.com/stdlib-js/stdlib/pull/2215)
-   [refactor: update `math/base/special/rcbrt`](https://github.com/stdlib-js/stdlib/pull/2189)
-   [docs: fix example return value in `math/base/special/rcbrt`](https://github.com/stdlib-js/stdlib/pull/2186)
-   [refactor: update `math/base/special/log10` to `freeBSD` version `12.2.0`](https://github.com/stdlib-js/stdlib/pull/2176)
-   [refactor: update `math/base/special/log2` to follow `FreeBSD` version `12.2.0`](https://github.com/stdlib-js/stdlib/pull/2172)
-   [refactor: decrease tolerance and clean-up `math/base/special/asind`](https://github.com/stdlib-js/stdlib/pull/2138)
-   [refactor: generated fixtures using `asec`, updated `package.json`](https://github.com/stdlib-js/stdlib/pull/2123)
-   [fix: correctly handle signed zeroes in `math/base/special/atanf`](https://github.com/stdlib-js/stdlib/pull/2115)
-   [fix: corrected include directory name for `constants/float32/half-pi`](https://github.com/stdlib-js/stdlib/pull/1976)
-   [refactor: add support for ratios evaluating as `infinity` in `math/base/tools/evalrational-compile-c`](https://github.com/stdlib-js/stdlib/pull/1970)
-   [refactor: update `blas/ext/base/sapxsum` to follow current project conventions](https://github.com/stdlib-js/stdlib/pull/1850)
-   [fix: remove invalid examples in `native.js` for `stdlib/math/base/special/fibonacci`](https://github.com/stdlib-js/stdlib/pull/1814)
-   [chore: added message for successful initialization](https://github.com/stdlib-js/stdlib/pull/1401)
-   [refactor: use `stdlib_base_fmod` instead of built-in in `math/base/special/gcd`](https://github.com/stdlib-js/stdlib/pull/2815)
-   [refactor: use stdlib `fmod` and `DDD_D` `napi` function in `math/base/special/wrap`](https://github.com/stdlib-js/stdlib/pull/2814)
-   [refactor: use stdlib equivalent instead of built-in, fix indentation in `math/base/special/ldexp`](https://github.com/stdlib-js/stdlib/pull/2781)

### Current state

As of now, except a few, most of the base special mathematical functions have their C implementations. The single-precision variants for some of them have also been developed.

### What remains

Some of the packages have yet to get their C implementations. Also, the single-precision implementations of some of them also remains.

This [tracking issue](https://github.com/stdlib-js/stdlib/issues/649) lists every package, indicating what has been already done and what remains. 

Apart from these, some automation and scaffolding work also waits for getting started.

Hopefully, I would be continuing all this (and much more) even after the GSoC program ends!

## Challenges and lessons learned

Indeed, there were some challenges, but also a lot of lessons that I learned from them. Challenges such as replicating the exact workflow of the reference implementations, adjusting tolerance levels, and checking the intermediate values at every step when the intended results didn't came always had my back. Along with that, some minor mistakes always found their way into my PRs. 

But all this changed with time. Today, when I look back at my [first-ever PR to stdlib](https://github.com/stdlib-js/stdlib/pull/1356), I realize that I've came a long way in a few months. I believe this was one of the most important lessons that I learned. I didn't know much about the working of stdlib, just as any other new contributor. However, being consistent and always learning from past mistakes always helps!

## Conclusion

All of this would not have been possible without project mentors, [Athan Reines](https://github.com/kgryte) and [Philipp Burckhardt](https://github.com/planeshifter). The journey that I talked about, when I was a new contributor, and now, that I have made some progress -   credits go to both of them as well. Whether it was explaining things and concepts that I was confused about, or patiently listening to my questions and queries every time, they always had my back. Thanks to [Pranav Goswami](https://github.com/Pranavchiku) as well, for helping out.

Overall, I had a wonderful experience, and would be more than happy to keep working for the development of stdlib. Thanks!
