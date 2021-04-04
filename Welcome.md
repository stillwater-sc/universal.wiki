Welcome to the Universal Numbers wiki!

Universal is a C++17/20 header-only library for plug-in replacements of native language types to optimize algorithmic performance and energy efficiency. 
The library consists of the following number systems:
* signed integer: integer<nbits>
* decimal: decimal
* fixed-point: fixpnt<nbits, rbits>
* linear floating-point: bfloat<nbits, es>
* tapered floating-point: posit<nbits, es>
* logarithmic: lns<nbits>
* interval: areal<nbits, es>, valid<nbits, es>
* Kulisch super-accumulator for floating-point: quire<nbits, es, capacity>

C++20 enables constexpr operations for floating-point types.
