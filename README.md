# Hessian rank spectra of permanents

This work is preserved in the [supporting research archive](https://github.com/4ndrxxs/formal-combinatorics/blob/main/archive/README.md#permanent-and-hessian-results).

Which Hessian ranks occur for the permanent, across orders and at the specified small fixed orders?

## Theorem

The spectrum across orders is classified in each characteristic, including the smooth locus. Separate theorems give the fixed-order spectra at orders three and four and the fixed-order rank in characteristic two.

## Proof

The main Lean files are listed in reading order.

- [PermanentSmoothSpectrum](verification/permanent/PermanentSmoothSpectrum.lean)
- [PermanentAmbientSpectrum](verification/permanent/PermanentAmbientSpectrum.lean)
- [PermanentOrderThreeSpectrum](verification/permanent/PermanentOrderThreeSpectrum.lean)
- [PermanentFourAllFields](verification/permanent/PermanentFourAllFields.lean)
- [HollowGridDisjoint](verification/permanent/HollowGridDisjoint.lean)
- [HollowGridBinary](verification/permanent/HollowGridBinary.lean)
- [PermanentBinaryFixedOrder](verification/permanent/PermanentBinaryFixedOrder.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources


The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
