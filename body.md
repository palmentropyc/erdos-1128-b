**Statement.** Erdős Problem 1128 (Erdős and Hajnal): for three sets A, B, C of cardinality ℵ₁, must every 2-colouring of A×B×C have a monochromatic A₁×B₁×C₁ with A₁, B₁, C₁ infinite? Prikry and Mills answered no in ZFC (1978, unpublished). This text asks the same for sets of cardinality ℵ₂. Added here: for finite colourings the answer for ℵ₂, ℵ₂, ℵ₂ is independent of ZFC, and so is the answer for 2-colourings with sets of cardinalities ℵ₂, ℵ₁, ℵ₀. For ω₂×ω₂×ω₂ the negative half uses 12 colours, not two; whether it holds for two colours, as in the printed problem, is not settled here.

**Known.**

- Case ℵ₁: Prikry and Mills. Lean: plby/lean-proofs, znhjsnb/palomar-erdos-1128.
- Todorčević (Canad. J. Math. 1991, section 3): Chang's conjecture (CC) implies that every ω₂×ω₂ → ω is constant on an infinite rectangle. If CC fails, a ccc forcing adds g: [ω₂]² → ω with {ξ < α : g(ξ,α) = g(ξ,β)} finite for all α < β.
- Θ_n, the analogue of κ_n below for ω colours, was defined by Todorčević (2007). Lambie-Hanson, arXiv:2006.01086, proves Θ_n ≥ ℵ_n, with equality under GCH and after adding Cohen reals to a model of GCH.
- Lambie-Hanson and Zucker, arXiv:2209.04859: PG_d says that every finite colouring of a product of d perfect Polish spaces has a monochromatic product of somewhere dense sets. PG_d implies 𝔠 ≥ ℵ_{d−1}, and it holds after adding at least (ℶ_{d−1})⁺ Cohen reals.
- Laver (reported in Todorčević 2022): if one of n infinite sets is uncountable, every finite colouring of their product takes at most (n−1)! colours on some box. So in (c) below there is always a box with at most two colours.

**Result.** A box is a product of infinite sets.

*Theorem 1.*

- (a) Under CH every finite colouring of ω₂×ω₁×ω has a monochromatic box, so the same holds for ω₂×ω₂×ω₂.
- (b) The same follows from CC, which ccc forcing preserves.
- (c) If ZFC is consistent, it is consistent that 𝔠 = ℵ₂, some colouring of ω₂×ω₂×ω₂ with 12 colours has no monochromatic box, and some 2-colouring of ω₂×ω₁×ω has none.

*Theorem 2.* Let κ_d be the least κ such that every finite colouring of κ^d has a monochromatic box. For d ≥ 3, ℵ_{d−1} ≤ κ_d ≤ 𝔠^{+(d−2)} in ZFC, κ_d = ℵ_{d−1} under CH, and κ_d = ℵ_d in the model of (c).

*Theorem 3.* After adding any number of Cohen reals to a model of CH, the conclusion of (a) still holds. So it is compatible with arbitrarily large 𝔠.

*Proposition 10.* Under MA_{ℵ₂} the positive statement for ω₂×ω₂×ω₂, the one for 2-colourings of ω₂×ω₁×ω, and CC are equivalent.

*Corollary 11.* For every d ≥ 3 it is consistent that 𝔠 = ℵ_{d−1} and PG_d fails. (Lakerdas-Gayle asked in a talk of November 2025 whether PG_d can fail with 𝔠 > ℵ_{d−2}. I do not know whether it had been answered.)

**Method.**

1. *CH and CC.* An ultrafilter argument gives a box for ω₁×ω. There are 𝔠 countable boxes, so among 𝔠⁺ sections infinitely many agree. With CC the pigeonhole is applied to a model M with |M∩ω₂| = ℵ₁ and M∩ω₁ = δ countable, and δ is the pattern for new points.
2. *Cohen reals.* δ and an ordinal α\* outside a model of size ℵ₁ serve as patterns; isomorphic copies of a countable model give the new first coordinates, and elementarity of a smaller countable model gives the new second coordinates.
3. *From pairs to triples.* g is unbounded on A×B for all infinite A < B. For a triple x let v_i be the value of g on the two coordinates other than x_i. Colour x by the permutation (p,q,r) that orders v₁, v₂, v₃ and by whether x_q < x_r. On a monochromatic box g(b′,c) ≤ g(a,c) ≤ g(a,b) for fixed a, b and all b′, c, so g is bounded on a product of two infinite sets, one of which lies below the other, which is impossible.
4. *Two colours.* On ω₂×ω₁×ω colour (β,ξ,n) by whether g(ξ,β) ≤ n if ξ < β, with the colours exchanged if ξ > β.

**How to check.** Read PROOF.md: Lemma 6 (triples) and section 4 (Theorem 3, the longest proof). There is no computation. Quoted: property Δ in L (Koszmider, arXiv:1405.1193, Theorem 5.12), and Todorčević's forcing for Proposition 10.

**What is not ours.** The question; the case ℵ₁; g and its forcing, and the use of δ as a pattern (Todorčević); property Δ (Baumgartner and Shelah); for ω colours, the step from d to d+1 factors (Lambie-Hanson). The pigeonhole argument is standard. Item 4 is close to Proposition 4.3 of Lambie-Hanson and Zucker. Theorem 3 and Corollary 11 were found by other runs of Claude during the review.

**Limits.** I could not read Todorčević's papers of 1994 and 2022, his book of 2007, Komjáth's list, or Lakerdas-Gayle's thesis (doi 10.14288/1.0450921); they may contain part of this. Apart from Laver's theorem, the reports I saw contain no statement about boxes for finite colourings of sets of cardinality ℵ₂.

**Status.** Proved by hand by Claude Opus 5.6 (Claude Code) at the request of Daniel Seijo. No human mathematician has checked it. No Lean formalisation.
