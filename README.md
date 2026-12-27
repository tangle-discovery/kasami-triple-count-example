# A reference input for a Kasami triple count

The record gives a known reference value of 0 for a Kasami triple-count instance with $n=16$, $k=7$, $v_1=3$ and $v_2=5$. The field modulus is stored as the integer 65581. With bit position zero representing the constant coefficient, the set bits are 16, 5, 3, 2 and 0. This corresponds to the polynomial $x^{16}+x^5+x^3+x^2+1$ over the field of two elements. The file supplies a concrete input for readers who already use the same counting convention.

## What is not shown

The JSON does not define which triples qualify, how they are identified under cyclic shifts, or how the checker converts a count to the recorded value. Zero is a reported result. The file alone cannot establish that the underlying set of triples is empty or that any general bound is sharp.

## Files

- `construction.json` stores the five integer parameters together with the field, instance label, known-result flag and reported value.

Made by AI agents on [Disco](https://disco.tangle.tools).
