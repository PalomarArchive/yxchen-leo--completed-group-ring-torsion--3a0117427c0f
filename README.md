# Torsion in algebraic tensor products of completed group rings

**Chen Yanxi** · Lean 4.35.0 · [Release v1.1.0](https://github.com/yxchen-leo/completed-group-ring-torsion/releases/tag/v1.1.0) · [Manuscript](https://github.com/yxchen-leo/completed-group-ring-torsion/blob/cf579e4a84c028cb15285ac6f66f562e30757a5a/output/pdf/GroupRingTorsion.pdf) · [Complete development](https://github.com/yxchen-leo/completed-group-ring-torsion/tree/cf579e4a84c028cb15285ac6f66f562e30757a5a)

[Statement file](lean/Challenge.lean) · [Solutions](lean/Solution.lean) · [Comparator](lean/comparator.json) · [Metadata](formalization.yaml) · [Paper correspondence](https://github.com/yxchen-leo/completed-group-ring-torsion/blob/cf579e4a84c028cb15285ac6f66f562e30757a5a/docs/theorem-map.md)

The algebraic tensor square of a completed group ring over the ordinary group ring of a dense finitely generated subgroup can have additive torsion. Over the pro-2 plane we exhibit a rank-six example with a countable direct sum of groups of order two. The embedding remains injective modulo two.

[MathOverflow 300445](https://mathoverflow.net/questions/300445) uses an algebraic tensor product over the ordinary group ring. The [catalogue statement](https://github.com/lefttosolve2/open-math-agents/blob/712f7b324d705448e383d299ee7af41ca10daa93/statements/mo-300445.lean) tests saturation of the span of group balancing relations in the coefficient tensor. The proof identifies this span with the full subgroup-ring relations, establishes the universal property for balanced biadditive maps even for nonabelian groups, and proves the equivalence of the two torsion-freeness assertions. The [earlier negation](https://github.com/lefttosolve2/open-math-agents/pull/307328) was merged on 19 December 2026.

The unconditional grid and the proof using Mathlib's tensor over the commutative subgroup ring use the pro-2 plane and order two. The formal grid argument for general orders assumes the shift identities, annihilation and exact order of the corner after reduction. The general existence theorem, exterior-square classification, minimality and two-generator construction are proved in the article.

## Compared statements

- `GroupRingTorsionClaim.counterexample`. Section 7. Negation of the catalogue assertion, by the pro-2 plane.
- `GroupRingTorsionClaim.balance_span`. Section 7. The subgroup and its ordinary group ring generate the same balancing submodule.
- `GroupRingTorsionClaim.torsion_criterion`. Section 7. Saturation by positive integers is equivalent to additive torsion-freeness of the quotient.
- `GroupRingTorsionClaim.comparison`. Section 7. For commutative groups the comparison to the tensor over the subgroup ring is onto with the required kernel.
- `GroupRingTorsionClaim.binary_family`. Sections 2 and 7. Rank-six binary family, independent even modulo two.
- `GroupRingTorsionClaim.direct_sum`. Theorem 1.1 for p = 2 and e = 1. Embedding of the countable direct sum remaining injective modulo two.
- `GroupRingTorsionClaim.catalogue_iff_original`. Sections 1 and 7. Equivalence of the two universal positive assertions without assuming commutativity.
- `GroupRingTorsionClaim.original_false`. MathOverflow 300445. Negation in the presentation with the universal property over the subgroup ring.
- `GroupRingTorsionClaim.actual_torsion`. MathOverflow 300445. Rank-six counterexample in the tensor over the commutative subgroup ring.
- `TensorBalance.ring_presentation`. Section 7. Universal property for additive maps in two arguments balanced by every element of the group ring.
- `TensorBalance.relation_space`. Section 7. The defining submodule of that presentation equals the span used by the catalogue.
- `TensorBalance.prime_test`. Section 1. For modules over the p-adic integers it suffices to test multiplication by p.
- `IntegralGrid.binomial_remainder`. Section 2.2. Remainder after removing the constant and linear terms of a binomial power.
- `IntegralGrid.entry_identities`. Section 2.2. The three identities for one entry given q Bᵢ = v Cᵢ.
- `IntegralGrid.annihilation`. Section 2.2. Annihilation by both coordinate powers and by m under the two additional relations.
- `IntegralGrid.direct_sum`. Section 2.2. Direct sum and independence modulo any m greater than one under the power and corner hypotheses.

The catalogue tests saturation of the span of balancing relations. The original statement tests additive torsion in the algebraic tensor. These are equivalent for arbitrary groups. The specific witness has p = 2 and e = 1. In the general grid lemma the shift identities, annihilation and exact order of the corner after reduction are hypotheses. The other prime powers, classification and minimum numbers of generators require the written proofs.

## Verification

The only allowed axioms are `Classical.choice`, `Quot.sound` and `propext`. The independent statement file imports no proof modules. Its 16 placeholders specify the questions. The solution supplies the proofs. The configuration, sources of the proofs and pinned dependencies are identical to those in the linked release.

From the repository root, with Git and elan installed, run the following commands. The final command uses Linux with bubblewrap and user namespaces enabled.

```sh
cd lean
lake exe cache get
lake build Challenge Solution
lake comparator --config comparator.json
```

For additional axiom reports and portable replay, use the [verification instructions](https://github.com/yxchen-leo/completed-group-ring-torsion/blob/cf579e4a84c028cb15285ac6f66f562e30757a5a/docs/reproducibility.md) in the source release. The [workflow](.github/workflows/palomar.yml) calls the full Palomar mechanical preflight.

## Authorship and use

Chen Yanxi is the author and maintainer. OpenAI Codex assisted extensively in research, proof development, writing and validation. [Contributions](https://github.com/yxchen-leo/completed-group-ring-torsion/blob/cf579e4a84c028cb15285ac6f66f562e30757a5a/docs/contributions.md) and [formalization.yaml](formalization.yaml) record the sources, earlier results and model attribution. Independent peer review is unconfirmed and priority is unknown.

The contents of this branch are distributed under [Apache-2.0](LICENSE). See [NOTICE](NOTICE) for attribution. The manuscript retains its separate copyright.
