# Notes on 1128-b

## Submissions of others

No submission is listed for Problem 1128 (list regenerated on 28 December 2026), and the site has no working report for it (404).

GitHub:

- plby/lean-proofs (Erdos1128.lean) and znhjsnb/palomar-erdos-1128: Lean proofs of the negative answer for ℵ₁. The first uses for each countable ordinal z a finite-to-one function on the ordinals below z. There is no such function with values in ω for z ≥ ω₁, so the proof does not carry over to ω₂; under CH the statement for ω₂ is false.
- vibemathing/problem-erdosproblems-1128: a template for agents; no result found in it.
- plasma-ai/erdos, page E1128: the statement, the claim of Prikry and Mills, and a report on Komjáth's commentary (three colours; a model of Shelah with 𝔠 = ℵ₃). As reported there, the statement on Shelah's model is false: it says that every colouring of 𝔠×𝔠×𝔠 with ℵ₁ colours has a monochromatic box, but Lemma 8, applied twice to the identity of ω₁, gives a colouring of ω₃×ω₃×ω₃ with ℵ₁ colours and no monochromatic box. So it is not used. Nothing on ℵ₂.
- lefttosolve2/open-math-agents, dotcsv/ErdosProblems, tokengr1nder: no file about 1128.

GitHub searches: prikry mills; todorcevic coloring; komjath hajnal; chang conjecture polarized; garti cube; polarized cube; todorcevic finite products; monochromatic infinite box; laver prikry; todorcevic partitions; prikry conjecture; mills partitions; polarized partition; infinite cubes; partition question; erdos 1128; garti shelah; irrgang forcing; koszmider; chang conjecture; komjath partition; erdos hajnal polarized; monochromatic box; walks ordinals. Nothing relevant.

DataCite: titles with the number 1128 (one record in the list, a photograph; not relevant); "polarized partition" in titles (6 records: Jureczko, Garti, Shelah; two-dimensional or strong relations).

Web searches: Todorčević 1994 and 2022, Komjáth's list, cubes with ℵ₂, forcing from square and unbounded functions on [ω₂]², Kuratowski–Sierpiński decompositions with infinite products. No statement of Theorem 1 or 2 found.

## Papers opened

Garti 2404.18888 and 2609.11239 (full text searched, statements read): only monochromatic boxes of full size; the introductions send the reader to Todorčević 1994 and 2022 for boxes smaller than the sides. Garti, *Open and solved problems concerning polarized partition relations* (1208.6091): searched for cubes, nothing. Zhang 1712.02455, section 6. Koszmider 1405.1193, section 5. Irrgang 0811.0891, sections 4 and 6. Todorčević 1991 (open at Cambridge, doi 10.4153/CJM-1991-048-8), section 3. Lambie-Hanson 2006.01086, section 5. Todorčević and Zhang 2611.35292, introduction. Uhrik 2302.05634, introduction. Lambie-Hanson and Zucker 2209.04859, sections 1, 3 and 4. Stefanović 2209.07768, statements. Slides of J. Lakerdas-Gayle, Banff, 24 November 2025.

Not opened (no permitted copy): Todorčević 1994, 2022 (*Colouring finite products*, on HAL, whose robots file could not be read) and 2007 (*Walks on ordinals*, in particular section 9.3); Komjáth 2025; Lakerdas-Gayle's thesis (doi 10.14288/1.0450921); Shelah 1988; the manuscript of Mills and Prikry.

## Does the new case follow from the old one?

No. A colouring without monochromatic box on sets of cardinality ℵ₁ gives nothing for ℵ₂, and the positive statement gets weaker, not stronger, when the sets grow.

## Attempts to refute

- CH and a function with (∗) on ω₂ would contradict each other by Theorem 1. Direct check: under CH, given ω₂ many functions ω₁ → ω, each is constant on some countable infinite set, and there are only ℵ₁ pairs of such a set and a value; so infinitely many of the functions have the same constant value on the same infinite set, and (∗) fails. Consistent.
- Chang's conjecture and □_{ω₁} contradict each other, as they must by (b) and (c). This is known.
- For κ = ω₁ a function with (∗) exists in ZFC: take injections e_β: β → ω and F(α,β) = e_β(α). Lemma 6 then gives a finite colouring of ω₁³, in agreement with Prikry and Mills.
- By the theorem of Laver quoted in the abstract and excerpts of Todorčević 2022, every finite colouring of ω₂³ has a box with at most two colours. This does not contradict Lemma 6: a box on which two orders of v₁, v₂, v₃ occur is possible.
- Lemma 6 for sets that are not separated: if A_q and A_r are disjoint and cofinal in each other, both answers to "x_q < x_r" occur, and the second part of the colour is not constant.
- Theorem 3 against Theorem 1(c): the poset of Theorem 9 is ccc but not Cohen forcing, and by Theorem 3 and Lemma 7 there is no function with (∗) on ω₂ after adding Cohen reals to L. This agrees with Lambie-Hanson's Theorem 5.4 for pairs from ω₂.
- Theorem 3 with ω₁ in place of ω₂ would contradict Prikry and Mills. The proof does not give it: α* has to be outside a model N that contains ω₁.

## Two colours for ω₂×ω₂×ω₂

Not settled. Two kinds of attempts failed: joining the six orders of v₁, v₂, v₃ into two classes, and replacing F by a subadditive function. No proof that two colours are impossible was found either. A positive answer for two colours together with (c) would be surprising but is not excluded here.

## Weak points

- Todorčević's papers of 1994 and 2022 and his book of 2007 could not be read. If one of them treats finite colourings of triples from ω₂, Lemma 6 or Theorem 1(c) may be known.
- The input of the forcing proof (a function with property Δ in L) is quoted.
- The positive part is a pigeonhole argument that specialists will regard as standard.
- Theorem 3 is the newest part and has the longest proof.

## Review before publication (28 December 2026)

*First reading.* Another run of Claude derived all statements again and found no error. Changes made after the report:

- 36 colours replaced by 12. Derived again: the proof of Lemma 6 needs only that A_q and A_r are separated, and the second part of the colour gives this.
- The first lines of the three texts now say that two colours are open for ω₂×ω₂×ω₂.
- Todorčević 1991 can be read; the text had said it could not. Credits corrected: his Lemma 3 already uses δ as the pattern, and the poset for g exists whenever Chang's conjecture fails.
- Added: the cardinals Θ_n (Todorčević 2007, Lambie-Hanson 2006.01086) and Todorčević and Zhang 2611.35292.
- Remark 2 on Martin's axiom replaced by Proposition 10.
- Theorem 3 (Cohen reals) was proposed in the report. The proof was derived again from the start. Points examined: R is a countable subset of N, so it is in N; the copies are chosen in N one after the other, each time with M′ as the example outside N; the finite functions w_j have to agree only on N, because different copies meet only in R; the ultrafilter enters only through the values c(α,ξ,ω), which have names with countable support. No gap was found.
- The sentence on Garti's Lemma 1.1 corrected, and the unsupported attribution about property Δ deleted.

Searches repeated for Theorem 3: GitHub "lambie hanson", "higher delta", "cohen reals", "polarized cohen", "martin axiom"; DataCite "polarized partition relation Cohen reals"; one web search. Found: Lambie-Hanson's paper and Uhrik, arXiv:2302.05634 (introduction read; graphs on ω₂ in Cohen extensions, pairs only). No statement of Theorem 3 found.

*Second reading (Theorem 3, Lemma 6, Proposition 10, credits).* A further run of Claude derived these parts again and found no error. Changes made after the report:

- The statement attributed to Shelah was deleted, because it is false as it was reported (see above). Checked: the identity of ω₁ is a colouring with ℵ₁ colours that is not constant on any infinite set, and the proof of Lemma 8 works for any number of colours.
- Added: Lambie-Hanson and Zucker, Stefanović, and Laver's theorem.
- "Is open" replaced by "is not settled here" for two colours.
- Corollary 11 on the Polish grid principle. The second report proposed the case d = 3; the case d ≥ 4 was added here. Points examined: somewhere dense sets in perfect spaces are infinite, so a colouring without a monochromatic product of infinite sets is enough; for d ≥ 4 the cardinal 𝔠 has to be ℵ_{d−1}, which needs Proposition 10 and not only the model of Theorem 1(c). Two colours were tried for d = 3 with the device of Proposition 4.3 of Lambie-Hanson and Zucker; this fails when the first two sets are cofinal in each other, so nothing is claimed about two colours.
- Small clarifications in sections 1 and 4 and in the short version.

What their results give for the theorems here: Theorem A(3) of Lambie-Hanson and Zucker gives κ_d ≤ 𝔠 after adding many Cohen reals. It gives neither S₃ nor T, since ω₂ is smaller than 𝔠 there. Theorem A(1) gives the failure of PG_d only for 𝔠 ≤ ℵ_{d−2}.

Searches for Corollary 11: one web search, DataCite "partition principles Polish" (the thesis is the only relevant record), GitHub "lakerdas gayle", "polish grid", "halpern lauchli", "lambie zucker". No answer to the question found.
