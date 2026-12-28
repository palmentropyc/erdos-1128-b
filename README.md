# Erdős Problem 1128 for sets of cardinality ℵ₂

Problem 1128 (Erdős and Hajnal) asks whether for three sets of cardinality ℵ₁ every 2-colouring of their product has a monochromatic product of three infinite subsets. Prikry and Mills answered no (1978, unpublished; reported by Todorčević and by Komjáth). This folder treats sets of cardinality ℵ₂ and products of more than three sets, for colourings with finitely many colours. For ω₂×ω₂×ω₂ and two colours, as in the printed problem, the negative half is not settled here.

Added here:

- the statement "every finite colouring of ω₂×ω₂×ω₂ has a monochromatic product of three infinite sets" is independent of ZFC: it follows from CH, and also from Chang's conjecture, and it fails in a ccc forcing extension of L, for a colouring with 12 colours; for two colours the negative half is not settled here;
- the same independence for 2-colourings of ω₂×ω₁×ω;
- both positive statements hold after adding any number of Cohen reals to a model of CH, and under MA_{ℵ₂} each of them is equivalent to Chang's conjecture;
- for d ≥ 3 factors, the least cardinal κ such that every finite colouring of κ^d has a monochromatic product of infinite sets is ℵ_{d−1} under CH, and ℵ_d in the ccc extension of L;
- for every d ≥ 3 it is consistent that 𝔠 = ℵ_{d−1} and the Polish grid principle PG_d of Lambie-Hanson and Zucker fails.

The negative part uses a function on pairs of ordinals below ω₂ that is due to Todorčević. The new step is a lemma that turns it into a colouring of triples.

Files:

- `PROOF.md`: statements, proofs, open points, relation to earlier work, sources.
- `body.md`: short version.
- `NOTES.md`: attempts to refute the theorems, searches for prior work, weak points.

There is no program: the statements are about infinite sets, and nothing in the proofs rests on a computation.

## Use of AI

Claude Opus 5.6 (Claude Code) wrote proof and text at the request of Daniel Seijo. The theorem on Cohen reals and the corollary on the Polish grid principle were found by other runs of Claude during the review of the text. No human mathematician has checked it. There is no Lean formalisation.
