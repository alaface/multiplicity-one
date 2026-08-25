# Canonical Fano Tetrahedra and Rees Multiplicity One

Magma computations for the 225 three-dimensional canonical Fano tetrahedra.

The script `canonical_fano_tetrahedra.m` performs two tests related to the Cox ring of the blow-up of the associated fake weighted projective threefold at the torus identity.

## What the script does

For the 225 canonical Fano tetrahedra with Magma database IDs

```text
547304,...,547528
```

the script:

1. searches for a pair of Demazure-root automorphisms moving the torus identity to a point on a torus-invariant curve;
2. identifies the cases covered by this reduction;
3. for the remaining cases, constructs the toric-point lattice ideal (I_X);
4. tests whether (I_X) is a complete intersection;
5. computes the full Cox grading, including the torsion part of (\operatorname{Cl}(X)), for the complete-intersection cases.

The computation gives

```text
Canonical Fano tetrahedra: 225
Two-root reduction cases: 131
Remaining cases: 94
Complete-intersection cases among the remaining: 27
Non-complete-intersection cases among the remaining: 67
```

Thus 131 cases are reduced to a torus action of complexity at most one, while among the remaining 94 cases exactly 27 have complete-intersection toric-point ideal.

## Requirements

* Magma
* the optional Magma database `canonical3`

The database must be installed so that `PolytopeCanonicalFanoDim3` is available.

## Running the computation

From Magma, run

```magma
load "canonical_fano_tetrahedra.m";
```

The script checks the numerical results with assertions and prints the database IDs and full Cox gradings of the 27 complete-intersection cases.

## Mathematical context

Let \(X\) be the fake weighted projective threefold associated with a canonical Fano tetrahedron, and let

\[
R=\mathbb K[x_1,x_2,x_3,x_4]
\]

be its Cox ring.

If two Cox degrees can be expressed as nonnegative combinations of the other two, the corresponding Demazure-root automorphisms move the torus identity to a point on a torus-invariant curve. The blow-up then carries a torus action of complexity at most one.

For the cases not covered by this reduction, the script computes the lattice ideal \(I_X\). Since the corresponding lattice has rank three, \(I_X\) is a complete intersection exactly when it has three minimal generators.

These computations accompany the application of the Rees multiplicity-one criterion in the associated paper.
