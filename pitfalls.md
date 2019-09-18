# Pitfalls

This describes common pitfalls with the [BCmath extension](https://www.mediawiki.org/wiki/Extension:BCmath), the [bcmath library](https://www.php.net/manual/en/book.bc.php), and the [bc programming language](https://en.wikipedia.org/wiki/Bc_(programming_language)).

## Modulo operation

The [modulo operation](https://en.wikipedia.org/wiki/Modulo_operation) exists in several variants. In particular Lua uses *floored division* while Bc uses *truncated division*. For the most common situations, where both dividend and divisor is positive, the results are the same. Any use where dividend or divisor, or both, are negative might give discrepancies. This does not imply that any specific variant is wrong, they are just different.

## False precision

Using [arbitrary-precision arithmetic](https://en.wikipedia.org/wiki/Arbitrary-precision_arithmetic) can easily lead to [false precision](https://en.wikipedia.org/wiki/False_precision). Numbers with a given precision can be combined, for example with addition or multiply, and accumulate more and more digits.

A simple example of addition

	  1.1?
	+ 0.01
	= 1,1?

Do we really have two decimal places, or just one? The second decimal place in the first number is really unknown, and we can't really say what is more likely.

With multiply the problem gets more pronounced

	1.2 × 1.2
	   24
	  12?
	  14?

The summation will then contain digits without sufficient certainty, unless the answer is rounded or otherwise truncated.

## Arbitrary-precision fixed-point arithmetic

This library implements arbitrary-precision fixed-point arithmetic by scaling (shifting) arbitrary-precision integers. This is a rather simple solution that solves most problems with big numbers. It has some additional support for converting floating-point numbers into such fixed-point numbers. It does not implement so-called arbitrary-precision floating-point arithmetic.
