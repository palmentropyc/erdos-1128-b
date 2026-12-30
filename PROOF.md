# Erdős Problem 1128 one cardinal higher

Problem 1128 (Erdős and Hajnal) asks whether for three sets A, B, C of cardinality ℵ₁ every 2-colouring of A×B×C has a monochromatic set A₁×B₁×C₁ with A₁, B₁, C₁ infinite. Prikry and Mills answered no in 1978 (unpublished; reported by Todorčević and by Komjáth). This text asks the same question for sets of cardinality ℵ₂, and for more than three factors. What is added: for finite colourings of a product of three sets of cardinality ℵ₂ the answer is independent of ZFC, and so is the answer for 2-colourings of a product of sets of cardinalities ℵ₂, ℵ₁, ℵ₀. The positive answers follow from CH, and they also hold after adding any number of Cohen reals to a model of CH. For ω₂×ω₂×ω₂ the negative half uses 12 colours, not two; whether it holds for two colours, as in the printed problem, is not settled here.

The consistency of the negative answer rests on a function on pairs of ordinals below ω₂ that is due to Todorčević; the step from that function to colourings of triples is Lemma 6 below.

## 1. Statements

A *box* in X₁×…×X_d is a set A₁×…×A_d with A_i ⊆ X_i and all A_i infinite. A *finite colouring* is a map into a finite set. Cardinals are identified with initial ordinals, 𝔠 = 2^ℵ₀, and 𝔠^{+k} is the k-th cardinal successor of 𝔠. For sets of ordinals, A < B means that α < β for all α ∈ A, β ∈ B. [X]² is the set of two-element subsets of X, and F(α,β) stands for F({α,β}).

Consider the statements

- **S₃**: every finite colouring of ω₂×ω₂×ω₂ has a monochromatic box;
- **T**: every 2-colouring of ω₂×ω₁×ω has a monochromatic box.

**Theorem 1.**
(a) If CH holds, every finite colouring of ω₂×ω₁×ω has a monochromatic box. So CH implies S₃ and T.
(b) If Chang's conjecture (ω₂,ω₁) ↠ (ω₁,ω) holds, every finite colouring of ω₂×ω₁×ω has a monochromatic box. Chang's conjecture is preserved by ccc forcing, so S₃ and T are compatible with MA and with any large value of 𝔠; this route needs a large cardinal.
(c) If ZFC is consistent, then so is ZFC + 𝔠 = ℵ₂ + "S₃ and T are false". In the model there are a colouring of ω₂×ω₂×ω₂ with 12 colours and a 2-colouring of ω₂×ω₂×ω without monochromatic boxes.

So S₃ and T are independent of ZFC. The independence itself, (a) and (c), needs no large cardinal. Neither half follows from the case ℵ₁: a colouring for ℵ₁ says nothing about larger sets, and the positive statement for ℵ₁ is false.

For d ≥ 2 let κ_d be the least cardinal κ such that every finite colouring of κ^d has a monochromatic box.

**Theorem 2.**
(a) (ZFC) κ₂ = ℵ₁, and ℵ_{d−1} ≤ κ_d ≤ 𝔠^{+(d−2)} for every d ≥ 3.
(b) Under CH, κ_d = ℵ_{d−1} for every d ≥ 3.
(c) In the model of Theorem 1(c), κ_d = ℵ_d for every d ≥ 3.

**Theorem 3.** If CH holds in V and G adds any number of Cohen reals to V, then in V[G] every finite colouring of ω₂×ω₁×ω has a monochromatic box. So S₃, T and κ₃ = ℵ₂ hold in V[G], and they are compatible with arbitrarily large values of 𝔠 without a large cardinal.

In the negative parts the colourings of ω₂×ω₂×ω₂ and of κ^d (d ≥ 3) have, as proved here, a finite number of colours larger than two; only for T two colours are enough. Whether two colours suffice for ω₂×ω₂×ω₂ in some model is not settled here (section 8).

## 2. Positive results: CH

**Lemma 4.** (i) Every finite colouring of ω₁×ω has a monochromatic box. (This is the case n = 2 of a theorem of Laver; see section 9.)
(ii) Let Y = Y₁×…×Y_d be such that every finite colouring of Y has a monochromatic box, let ν be an infinite cardinal, and suppose that Y₁, …, Y_d have at most ν countable subsets each. If |X| > ν, then every finite colouring of X×Y has a monochromatic box.

*Proof.* (i) Let c be the colouring and U a nonprincipal ultrafilter on ω. For ξ < ω₁ there is exactly one colour i(ξ) with N_ξ = {n : c(ξ,n) = i(ξ)} ∈ U. Fix i such that Ξ₀ = {ξ : i(ξ) = i} is uncountable. We choose ξ₀, n₀, ξ₁, n₁, … and uncountable sets Ξ₀ ⊇ Ξ₁ ⊇ … such that c(ξ,n_j) = i for all ξ ∈ Ξ_k and j < k. Given Ξ_k, choose ξ_k ∈ Ξ_k different from the earlier ξ_j. For ξ ∈ Ξ_k the set N_ξ ∩ N_{ξ₀} ∩ … ∩ N_{ξ_k} is in U, so it has an element n(ξ) larger than all earlier n_j. Uncountably many ξ ∈ Ξ_k have the same n(ξ); call it n_k and let Ξ_{k+1} be the set of these ξ. Then c(ξ_j,n_k) = i for all j and k: for j ≤ k by n_k ∈ N_{ξ_j}, and for j > k because ξ_j ∈ Ξ_j ⊆ Ξ_{k+1}.

(ii) Every box contains a box with countable sides. For x ∈ X choose a box B_x ⊆ Y with countable sides on which c(x,·) is constant, with value i_x. There are at most ν pairs (B_x,i_x), and |X| > ν, so some pair (B,i) belongs to infinitely many x. These x and B form a monochromatic box. ∎

**Proof of Theorem 1(a).** ω₁×ω has the property by (i), and ω₁ has ℵ₁^{ℵ₀} = 𝔠 countable subsets. By (ii) every finite colouring of 𝔠⁺×ω₁×ω has a monochromatic box; this is a theorem of ZFC. Under CH, 𝔠⁺ = ℵ₂. A box in ω₂×ω₁×ω is also a box in ω₂×ω₂×ω₂, so S₃ follows by restricting a colouring to ω₂×ω₁×ω. ∎

## 3. Positive results: Chang's conjecture

Chang's conjecture says that every structure for a countable language with universe ω₂ has an elementary substructure X with |X| = ℵ₁ and |X ∩ ω₁| = ℵ₀. By the usual coding it gives, for large enough θ and every a ∈ H(θ), an elementary submodel M of H(θ) with a ∈ M, |M ∩ ω₂| = ℵ₁ and M ∩ ω₁ countable. Then δ = M ∩ ω₁ is a countable ordinal. Todorčević (Canad. J. Math. 43 (1991), Lemma 3 of Section 3) deduced from it that every colouring ω₂×ω₂ → ω is constant on a box. The following proof extends his argument, which also uses δ as the pattern, to a third factor. Colours are natural numbers.

**Proof of Theorem 1(b), first part.** Let c be a finite colouring of ω₂×ω₁×ω and U a nonprincipal ultrafilter on ω. For (α,ξ) ∈ ω₂×ω₁ let i(α,ξ) be the colour with N(α,ξ) = {n : c(α,ξ,n) = i(α,ξ)} ∈ U. Take M as above with c, U ∈ M, and δ = M ∩ ω₁. There are a colour i and an uncountable S₀ ⊆ M ∩ ω₂ with i(α,δ) = i for all α ∈ S₀.

We construct finite sets a_k ⊆ S₀, x_k ⊆ δ, m_k ⊆ ω with k elements each, increasing with k, and uncountable sets S₀ ⊇ S₁ ⊇ …, such that for all α ∈ a_k ∪ S_k and ξ ∈ x_k ∪ {δ}

(1) i(α,ξ) = i, and (2) c(α,ξ,n) = i for all n ∈ m_k.

For k = 0 the finite sets are empty. Given stage k, choose α_k ∈ S_k outside a_k and put a_{k+1} = a_k ∪ {α_k}.

*Choice of ξ_k.* Let α ∈ S_k. The statement "there is ξ < ω₁, larger than all elements of x_k, such that i(α′,ξ) = i and c(α′,ξ,n) = i for all α′ ∈ a_{k+1} ∪ {α} and n ∈ m_k" is true, since ξ = δ is an example by (1) and (2). Its parameters α, a_{k+1}, x_k, m_k, c, U, i are in M. So there is such a ξ(α) in M ∩ ω₁ = δ. As δ is countable, there is an uncountable S′ ⊆ S_k on which ξ(α) has one value ξ_k. Put x_{k+1} = x_k ∪ {ξ_k}. Now (1), and (2) for n ∈ m_k, hold for α ∈ a_{k+1} ∪ S′ and ξ ∈ x_{k+1} ∪ {δ}.

*Choice of n_k.* For α ∈ S′ the intersection of the finitely many sets N(α′,ξ), α′ ∈ a_{k+1} ∪ {α}, ξ ∈ x_{k+1} ∪ {δ}, is in U, so it has an element n(α) larger than all elements of m_k. Let S_{k+1} ⊆ S′ be an uncountable set on which n(α) has one value n_k, and m_{k+1} = m_k ∪ {n_k}. Then (1) and (2) hold at stage k+1.

By (2) the colour is i on {α_k : k < ω}×{ξ_k : k < ω}×{n_k : k < ω}. ∎

**Second part.** Let P be a ccc poset, G generic, and 𝔄 a P-name for a structure for a countable language with universe ω₂. Take M ≺ H(θ) with P, 𝔄 ∈ M, |M ∩ ω₂| = ℵ₁ and M ∩ ω₁ countable. If a name in M denotes an ordinal, there is in M a countable set of ordinals that contains its value, by ccc; this countable set is a subset of M. So M[G] and M contain the same ordinals. Since M[G] ≺ H(θ)[G], the set M ∩ ω₂ is an elementary substructure of the interpretation of 𝔄, and it is as required, because P preserves ℵ₁. So Chang's conjecture holds in V[G]. Adding ℵ₂ or more Cohen reals to a model of Chang's conjecture gives a model of S₃ and T with 𝔠 ≥ ℵ₂. ∎

By a theorem of Silver, Chang's conjecture is consistent relative to an ω₁-Erdős cardinal (quoted from the literature).

## 4. Positive results: Cohen reals

This theorem and the idea of its proof were found by another run of Claude during the review of this text. The proof was then derived again and written out here.

**Proof of Theorem 3.** Assume CH in V. Let λ be a cardinal, P the set of finite partial functions from λ to 2 ordered by reverse inclusion, and G generic over V. In V[G] let c: ω₂×ω₁×ω → r be a colouring with r finite, and let U be a nonprincipal ultrafilter on ω. Extend c to ω₂×ω₁×(ω+1): c(α,ξ,ω) is the colour i with {n < ω : c(α,ξ,n) = i} ∈ U.

*Names.* Choose a name for c that every condition forces to be a function into r. In V there is a function x that assigns to each triple t ∈ ω₂×ω₁×(ω+1) a pair x(t) = (A_t,h_t), where A_t is a maximal antichain of P and h_t: A_t → r, such that c(t) = h_t(a) for the unique a ∈ A_t ∩ G. The antichains are countable. Say that s ∈ P *decides* x(t) = i if h_t(a) = i for every a ∈ A_t compatible with s. If s ∈ G decides x(t) = i, then c(t) = i. Extensions of s decide the same. Every condition has an extension that decides x(t) = i for some i: take a common extension with some a ∈ A_t. Finally, if p decides x(t) = i and D ⊆ λ contains the domains of all a ∈ A_t, then p↾D decides x(t) = i.

*Models.* All models, copies and maps σ_j below are chosen in V. Take χ regular with x, P ∈ H(χ), and θ regular with H(χ) ∈ H(θ). By CH there is N ≺ H(θ) with |N| = ℵ₁, with x, P, H(χ) ∈ N, and such that every countable subset of N is an element of N. Then ω₁ ⊆ N, every countable element of N is a subset of N, and every hereditarily countable set is in N, since it is coded by a subset of ω. Fix α\* ∈ ω₂ \ N. Take a countable M ≺ (H(χ),∈,N∩H(χ)) with x, P, α\* ∈ M, and put δ = M ∩ ω₁. Take a countable M′ ≺ H(χ) with M ∪ {M} ⊆ M′; then δ ∈ M′. Let R = M′ ∩ N. This is a countable subset of N, so R ∈ N. We have x, P ∈ R and M′ ∩ ω₁ ⊆ R.

*Copies of M′.* Let π: M′ → M̄ be the transitive collapse. Consider the property

(K) K is a countable elementary submodel of H(χ), R ⊆ K, the transitive collapse of K is M̄, and the collapsing map of K agrees with π on R.

Its parameters H(χ), R, M̄, π↾R are in N. We choose M_0, M_1, … ∈ N with (K) and M_j ∩ M_i ⊆ R for i < j. Given M_i for i < j, the set D = ∪_{i<j} M_i is a countable element of N, so D ⊆ N and D ∩ M′ ⊆ R. Hence M′ is an example for the statement "there is K with (K) and K ∩ D ⊆ R", which therefore holds in H(θ); by elementarity some such K is in N, and we call it M_j. As M_j ⊆ N, also M_j ∩ M′ ⊆ R.

Let σ_j: M′ → M_j be the isomorphism given by the two collapses, and α_j = σ_j(α\*). Write also M_\* = M′, σ_\* = identity, α_\* = α\*, and let j, l run over ω ∪ {\*}. Then:

(i) σ_j is the identity on R. So it fixes x, P and all ordinals ξ ≤ δ. By elementarity, for s ∈ P ∩ M′, ξ ≤ δ and n ≤ ω: s decides x(α\*,ξ,n) = i if and only if σ_j(s) decides x(α_j,ξ,n) = i. Here σ_j(s) has domain σ_j[dom s] and takes at σ_j(η) the value s(η).

(ii) M_j ∩ M_l ⊆ R for j ≠ l. The α_j are pairwise different: if α_j ∈ R, then σ_j(α_j) = α_j = σ_j(α\*), so α\* = α_j ∈ R ⊆ N, which is false; so α_j ∈ M_j \ R, and these sets are pairwise disjoint.

(iii) For ξ ≤ δ and n ≤ ω the antichain of x(α_j,ξ,n) is a countable element of M_j. So its elements belong to M_j, and their finite domains are subsets of M_j. Hence if p decides x(α_j,ξ,n) = i, then so does p↾M_j (the restriction of p to dom p ∩ M_j).

**Claim 1.** In V[G], for all finite E ⊆ δ+1, L ⊆ ω+1 and J ⊆ ω there is j ∈ ω \ J with c(α_j,ξ,n) = c(α\*,ξ,n) for all ξ ∈ E, n ∈ L.

*Proof.* Let p ∈ P. Extending p, we may assume that p decides x(α\*,ξ,n) = t(ξ,n) for all ξ ∈ E, n ∈ L. By (iii) s = p↾M′ decides the same. The sets M_j \ R are pairwise disjoint, so there is j ∈ ω \ J with dom p ∩ M_j ⊆ R. If η ∈ dom p ∩ dom σ_j(s), then η ∈ R, so η = σ_j(η), η ∈ dom s and σ_j(s)(η) = s(η) = p(η). So q = p ∪ σ_j(s) is a condition. By (i) it decides x(α_j,ξ,n) = t(ξ,n). As p was arbitrary, some such q is in G. ∎

**Claim 2.** In V[G], for all finite J ⊆ ω ∪ {\*}, L ⊆ ω+1 and B ⊆ δ there is ξ ∈ δ \ B with c(α_j,ξ,n) = c(α_j,δ,n) for all j ∈ J, n ∈ L.

*Proof.* Let p ∈ P. Extending p, we may assume that p decides x(α_j,δ,n) = t_j(n) for all j ∈ J, n ∈ L. By (iii) p↾M_j decides the same for j. Let s_j = σ_j⁻¹(p↾M_j) ∈ M′. By (i) s_j decides x(α\*,δ,n) = t_j(n). Let u_j = s_j↾M and v_j = s_j \ u_j. If η ∈ N is in the domains of v_j and v_l, then η ∈ R, so v_j(η) = p(η) = v_l(η). Hence the following statement is true in (H(χ),∈,N∩H(χ)), with ξ = δ and w_j = v_j as an example:

there are ξ ∈ ω₁ \ B and w_j ∈ P (j ∈ J) such that dom w_j ∩ dom u_j = ∅, w_j(η) = w_l(η) whenever η ∈ N ∩ dom w_j ∩ dom w_l, and u_j ∪ w_j decides x(α\*,ξ,n) = t_j(n) for all j ∈ J, n ∈ L.

Its parameters B, J, L, u_j, t_j, x, P, α\* are in M (B is a finite subset of δ ⊆ M, and dom u_j is a finite subset of M). So there are such ξ and w_j in M. Then ξ ∈ M ∩ ω₁ = δ. Let q = p ∪ ∪_{j∈J} σ_j(w_j).

q is a function. First, dom w_j ⊆ M is disjoint from dom u_j = dom s_j ∩ M, so it is disjoint from dom s_j; applying σ_j, dom σ_j(w_j) is disjoint from dom p ∩ M_j, and as dom σ_j(w_j) ⊆ M_j, it is disjoint from dom p. Second, let j ≠ l and let η be in the domains of σ_j(w_j) and σ_l(w_l). Then η ∈ R by (ii), so η is in the domains of w_j and w_l, σ_j(w_j)(η) = w_j(η) and σ_l(w_l)(η) = w_l(η), and these values agree because η ∈ N.

So q is a condition below p. It extends σ_j(u_j ∪ w_j), which by (i) decides x(α_j,ξ,n) = t_j(n), and it extends p, which decides x(α_j,δ,n) = t_j(n). As p was arbitrary, some such q is in G for some ξ ∈ δ \ B. ∎

*Conclusion.* Work in V[G] and let i = c(α\*,δ,ω). We construct finite sets A_k ⊆ {α_j : j < ω}, B_k ⊆ δ and N_k ⊆ ω with k elements each, increasing with k, such that

c(α,ξ,n) = i for all α ∈ A_k ∪ {α\*}, ξ ∈ B_k ∪ {δ}, n ∈ N_k ∪ {ω}.

For k = 0 this is the definition of i. Given stage k, Claim 1 with E = B_k ∪ {δ} and L = N_k ∪ {ω} gives a new α_j, which we add to A_k. Claim 2 for the enlarged set together with α\* and for the same L gives a new ξ < δ, which we add to B_k. Now c(α,ξ,ω) = i for the finitely many pairs (α,ξ) in question, so the set of n < ω with c(α,ξ,n) = i for all these pairs is in U, hence infinite, and we add one of its elements to N_k. The colour is i on ∪A_k × ∪B_k × ∪N_k.

So every finite colouring of ω₂×ω₁×ω has a monochromatic box in V[G], and S₃ and T hold. Hence κ₃ ≤ ℵ₂, and κ₃ ≥ ℵ₂ by Theorem 2(a). With λ Cohen reals, 𝔠 ≥ λ in V[G]. ∎

For λ = 0 this is another proof of Theorem 1(a). That the first factor is ω₂ is used only in the choice of α\* outside N, which contains ω₁.

## 5. From pairs to triples

For a cardinal κ and F: [κ]² → ω consider

(∗) F is unbounded on A×B whenever A, B ⊆ κ are infinite and A < B.

**Lemma 5.** Let g: [κ]² → ω be such that {ξ < α : g(ξ,α) = g(ξ,β)} is finite for all α < β < κ. Then g satisfies (∗).

*Proof.* Suppose that A < B are infinite and g ≤ n on A×B. Choose n+2 elements β₀, …, β_{n+1} of B. For j ≠ k only finitely many ξ ∈ A satisfy g(ξ,β_j) = g(ξ,β_k). So for some ξ ∈ A the n+2 values g(ξ,β_j) are different, but they lie in {0, …, n}. Contradiction. ∎

**Lemma 6.** If some F: [κ]² → ω satisfies (∗), then there is a colouring of κ×κ×κ with 12 colours and without monochromatic box.

*Proof.* For x = (x₁,x₂,x₃) with three different coordinates put

v₁(x) = F(x₂,x₃), v₂(x) = F(x₁,x₃), v₃(x) = F(x₁,x₂).

So v_i does not depend on x_i. Let τ(x) = (p,q,r) be the lexicographically first permutation of {1,2,3} with v_p(x) ≤ v_q(x) ≤ v_r(x). The colour of x is the pair of τ(x) and the answer to the question whether x_q < x_r. These are 6·2 = 12 colours; triples with two equal coordinates get one of them.

Suppose that A₁×A₂×A₃ is a monochromatic box. We may shrink the A_i to pairwise disjoint infinite sets. Let (p,q,r) be the constant value of τ. Since the second part of the colour is constant and A_q ∩ A_r = ∅, we have A_q < A_r or A_r < A_q. Fix a ∈ A_p and b ∈ A_q. For all b′ ∈ A_q and c ∈ A_r

F(b′,c) ≤ F(a,c) ≤ F(a,b).

The first inequality is v_p ≤ v_q for the triple with coordinates a, b′, c in the places p, q, r. The second is v_q ≤ v_r for the triple a, b, c. So F is bounded by F(a,b) on A_q×A_r, which contradicts (∗). ∎

**Lemma 7.** If some F: [κ]² → ω satisfies (∗), then there is a 2-colouring of κ×κ×ω without monochromatic box.

*Proof.* Let c(α,β,n) = 1 if α < β and F(α,β) ≤ n, or if α > β and F(α,β) > n; otherwise c(α,β,n) = 0. Let A×B×N be a monochromatic box; we may take A and B disjoint. If there are pairs (α,β), (α′,β′) ∈ A×B with α < β and α′ > β′, choose n ∈ N larger than F(α,β) and F(α′,β′). Then c(α,β,n) = 1 and c(α′,β′,n) = 0, a contradiction. So A < B or B < A, and on the whole box F(α,β) ≤ n always holds or never holds. If it always holds, F is bounded on A×B by any n ∈ N, against (∗). If it never holds, F(α,β) is larger than every element of the infinite set N, which is impossible. ∎

**Lemma 8.** If there is a colouring of κ^d with r colours without monochromatic box, then there is a colouring of (κ⁺)^{d+1} with (d+1)r colours without monochromatic box.

*Proof.* Let c be the colouring of κ^d, and for z < κ⁺ let e_z: z → κ be injective. For x ∈ (κ⁺)^{d+1} with pairwise different coordinates let x_m be the largest coordinate; the colour of x is the pair of m and c(e_{x_m}(x_j) : j ≠ m). The other x get any of these colours. Let A₁×…×A_{d+1} be a monochromatic box; we may take the A_j pairwise disjoint. Let m be the constant first part, and fix z ∈ A_m. Then A_j ⊆ z for j ≠ m, the sets e_z[A_j] are infinite, and c is constant on their product. Contradiction. ∎

## 6. The function on ω₂

**Theorem 9 (Todorčević 1991, pp. 841–843).** If Chang's conjecture fails, there is a ccc poset of finite functions that adds g: [ω₂]² → ω such that {ξ < α : g(ξ,α) = g(ξ,β)} is finite for all α < β < ω₂.

The statement is in the proof of Theorem 3 of *Remarks on Martin's axiom and the continuum hypothesis*. Irrgang (arXiv:0811.0891, Theorem 4.1) proves the same conclusion from a simplified (ω₁,1)-morass and attributes the version with □_{ω₁} to Todorčević. Todorčević's proof uses two auxiliary functions on [ω₂]². Here is a proof from a function with property Δ, which exists in L; Theorem 1(c) needs no more. The theorem in its full form is used only for Proposition 10. The method is the standard one.

*Input.* A function f that assigns to each pair {α,β} ∈ [ω₂]² a countable subset f(α,β) of ω₂, such that for every family (a_ν : ν < ω₁) of finite subsets of ω₂ there are ν ≠ μ with

(Δ) if τ ∈ a_ν ∩ a_μ, α ∈ a_ν \ a_μ, β ∈ a_μ \ a_ν and τ < α, τ < β, then τ ∈ f(α,β).

Koszmider (arXiv:1405.1193, Theorem 5.12, with λ = ω) proves that such a function exists if there is a neat simplified (ω₁,1)-morass, and by Jensen and Velleman such morasses exist if V = L. (Property Δ is from Baumgartner and Shelah, who added such a function by forcing.)

*The poset P.* Conditions are p = (a_p,F_p) with a_p ⊆ ω₂ finite and F_p: [a_p]² → ω, such that

(C) if ξ < α < β are in a_p and F_p(ξ,α) = F_p(ξ,β), then ξ ∈ f(α,β).

Let q ≤ p if a_p ⊆ a_q, F_p ⊆ F_q and

(P) if α < β are in a_p, ξ ∈ a_q \ a_p and ξ < α, then F_q(ξ,α) ≠ F_q(ξ,β).

This order is transitive: let r ≤ q ≤ p, α < β in a_p, ξ ∈ a_r \ a_p, ξ < α. If ξ ∈ a_q, use q ≤ p; if not, use r ≤ q.

*Density.* Let p ∈ P and η ∈ ω₂ \ a_p. Extend F_p to a_p ∪ {η} by giving the new pairs {η,α}, α ∈ a_p, pairwise different values larger than all values of F_p. Let ξ < α < β be in a_p ∪ {η}, one of them equal to η. If ξ = η, both pairs {ξ,α}, {ξ,β} are new; if α = η or β = η, exactly one of them is new. In each case the two values differ. Hence (C) and (P) hold, and the new condition is below p. So {q : η ∈ a_q} is dense, and a generic filter G gives g = ∪{F_p : p ∈ G}: [ω₂]² → ω. For α < β choose p ∈ G with α, β ∈ a_p. By (P) and the directedness of G, every ξ < α with g(ξ,α) = g(ξ,β) is in the finite set a_p.

*ccc.* Let p_ν = (a_ν,F_ν), ν < ω₁, be conditions. We pass to an uncountable subfamily, indexed again by ω₁, for which the a_ν form a Δ-system with root D. The set of all ξ ∈ f(α,β) with α, β ∈ D is countable and the sets a_ν \ D are pairwise disjoint, so after leaving out countably many ν we have

(3) (a_ν \ D) ∩ f(α,β) = ∅ for all α, β ∈ D, α ≠ β.

By a further thinning, F_ν restricted to [D]² does not depend on ν. Choose ν ≠ μ with (Δ). Write a = a_ν, b = a_μ, p = p_ν, p′ = p_μ. Define q by a_q = a ∪ b, F_q ⊇ F_p ∪ F_{p′}, and let the *mixed* pairs {α,β}, α ∈ a \ D, β ∈ b \ D, get pairwise different values larger than all values of F_p and F_{p′}. A mixed pair has a value different from that of every other pair.

(C) for q: let ξ < α < β be in a ∪ b with F_q(ξ,α) = F_q(ξ,β). Then neither {ξ,α} nor {ξ,β} is mixed. If ξ, α, β are all in a or all in b, use (C) for p or p′. Otherwise ξ ∈ D and one of α, β is in a \ D, the other in b \ D: indeed if ξ ∈ a \ D, then α, β ∈ a because the pairs are not mixed, and in the same way for b; so ξ ∈ D, and then α, β are not in a common set. By (Δ), ξ ∈ f(α,β).

q ≤ p: let α < β be in a, ξ ∈ a_q \ a = b \ D, ξ < α. If α or β is in a \ D, one of the pairs {ξ,α}, {ξ,β} is mixed and the values differ. If α, β ∈ D, then ξ ∉ f(α,β) by (3), so F_{p′}(ξ,α) ≠ F_{p′}(ξ,β) by (C) for p′. In the same way q ≤ p′. So p_ν and p_μ are compatible. ∎

**Proof of Theorem 1(c).** If ZFC is consistent, so is ZFC + V = L. In L there is a function f as above, so there is the ccc poset P just described; it has ℵ₂ elements. Let G be generic over L. In L[G] cardinals are those of L, and g satisfies (∗) for κ = ω₂ by Lemma 5. Lemma 6 gives the colouring of ω₂×ω₂×ω₂ with 12 colours and Lemma 7 the 2-colouring of ω₂×ω₂×ω. The restriction of the latter to ω₂×ω₁×ω shows that T fails. By part (a), CH fails. Counting nice names, 𝔠 ≤ (ℵ₂^{ℵ₀})^L = ℵ₂, so 𝔠 = ℵ₂. ∎

## 7. Proof of Theorem 2, and Martin's axiom

*(a)* κ₂ > ℵ₀: colour (m,n) ∈ ω×ω by whether m < n; in an infinite box A×B both m < n and m ≥ n occur. κ₂ ≤ ℵ₁ is Lemma 4(i). Starting from this colouring of ω² and applying Lemma 8 d−2 times we get a finite colouring of (ω_{d−2})^d without monochromatic box, so κ_d ≥ ℵ_{d−1}. For the upper bound, every finite colouring of 𝔠⁺×ω₁×ω has a monochromatic box by section 2. For k ≥ 1 the cardinal 𝔠^{+k} has exactly 𝔠^{+k} countable subsets, by induction on k and because 𝔠^{+k} is regular. So Lemma 4(ii) gives, step by step, a monochromatic box for every finite colouring of 𝔠^{+(d−2)}×…×𝔠⁺⁺×𝔠⁺×ω₁×ω, which is a subset of (𝔠^{+(d−2)})^d.

*(b)* Under CH, 𝔠^{+(d−2)} = ℵ_{d−1}, and the two bounds agree.

*(c)* In that model there is a finite colouring of ω₂³ without monochromatic box. Lemma 8, applied d−3 times, gives one of (ω_{d−1})^d, so κ_d ≥ ℵ_d. As 𝔠 = ℵ₂, also κ_d ≤ 𝔠^{+(d−2)} = ℵ_d. ∎

*Remark.* For d = 3 the lower bound in (a) is a colouring of ω₁×ω₁×ω₁ with 6 colours. It is weaker than the theorem of Prikry and Mills, which needs only 2 colours.

**Proposition 10.** Under MA_{ℵ₂} the statements S₃, T and Chang's conjecture are equivalent.

*Proof.* Chang's conjecture implies S₃ and T by Theorem 1(b). Suppose that Chang's conjecture fails, and let P be Todorčević's poset of Theorem 9. Its conditions are functions p: [D_p]² → ω with D_p ⊆ ω₂ finite such that

(w) if γ < α < β are in D_p and e(γ,α) > a(α,β), then p(γ,α) ≠ p(γ,β),

where e and a are fixed functions [ω₂]² → ω₁. The order is q ≤ p if q extends p and q(ξ,α) ≠ q(ξ,β) for all α < β in D_p and ξ ∈ D_q \ D_p with ξ < α. For η < ω₂ the set {p : η ∈ D_p} is dense: give the new pairs different values that p does not take, as in the density argument of section 6. By MA_{ℵ₂} there is a filter that meets these ℵ₂ dense sets. Its union is g: [ω₂]² → ω, and as in section 6 the sets {ξ < α : g(ξ,α) = g(ξ,β)} are finite. By Lemma 5 g satisfies (∗) for κ = ω₂. Lemma 6 shows that S₃ fails, and Lemma 7, restricted to ω₂×ω₁×ω, that T fails. ∎

This extends Theorem 3 of Todorčević's paper of 1991: under MA_{ℵ₂}, Chang's conjecture is equivalent to the statement that every ω₂×ω₂ → ω is constant on a box. The proposition does not hold without MA_{ℵ₂}: under CH the statements S₃ and T are true, and Chang's conjecture fails in L. Under MA_{ℵ₂} the three statements can be true and can be false: force MA with the usual ccc iteration over a model of Chang's conjecture, or over L. In the second case Chang's conjecture fails in the extension, because □_{ω₁} holds in L, is preserved by ccc forcing, and contradicts Chang's conjecture (quoted from the literature).

**Corollary 11.** Let d ≥ 3. If ZFC is consistent, it is consistent that 𝔠 = ℵ_{d−1} and that for all nonempty perfect Polish spaces X₁, …, X_d some finite colouring of X₁×…×X_d has no monochromatic product of infinite sets.

*Proof.* Nonempty perfect Polish spaces have cardinality 𝔠. So it is enough to have 𝔠 = ℵ_{d−1} and a finite colouring of (ω_{d−1})^d without monochromatic box; bijections X_i → ω_{d−1} carry it over. For d = 3 take the model of Theorem 1(c). For d ≥ 4 take the model of MA + 𝔠 = ℵ_{d−1} that the usual ccc iteration gives over L. There MA_{ℵ₂} holds and Chang's conjecture fails, so S₃ fails by Proposition 10, and Lemma 8, applied d−3 times, gives the colouring. ∎

The *Polish grid principle* PG_d of Lambie-Hanson and Zucker (arXiv:2209.04859) says that every finite colouring of a product of d perfect Polish spaces is constant on a product of somewhere dense sets. Such sets are infinite: a finite set that is dense in a nonempty open set U contains U, and then U has isolated points. So PG_d fails in the models of Corollary 11. Lambie-Hanson and Zucker proved that PG_d fails if 𝔠 ≤ ℵ_{d−2}. J. Lakerdas-Gayle asked whether 𝔠 > ℵ_{d−2} is consistent with the failure of PG_d: slides of the talk *Higher dimension partition principles in uncountable Hausdorff spaces*, workshop Infinite Structural Ramsey Theory, BIRS, 24 November 2025, page 6, second question, https://joeylakerdasgayle.github.io/files/BIRS%20Nov%202025%20Slides.pdf. The corollary gives a positive answer for every d ≥ 3. I do not know whether the question had been answered before; I could not read Lakerdas-Gayle's thesis (doi 10.14288/1.0450921). For d = 2, where 𝔠 > ℵ₀ always holds, Lambie-Hanson and Zucker leave open whether PG₂ is a theorem of ZFC, and the corollary says nothing.

## 8. What is not settled

- Whether it is consistent that some *2-colouring* of ω₂×ω₂×ω₂ has no monochromatic box. Problem 1128 itself is about two colours. The colouring of Lemma 6 has 12 colours.
- Whether κ₃ ≥ ℵ₄ is consistent. By Lemma 6 it would be enough to have a function on [ω₃]² with (∗). Property (∗) is formally stronger than not being constant on infinite rectangles. Todorčević asked whether there can be a function ω₃×ω₃ → ω that is not constant on any infinite rectangle (Irrgang, Question 6.2).
- The value of κ_d for d ≥ 4 after adding many Cohen reals to a model of GCH. It is ℵ_{d−1} or ℵ_d, by Theorem 2(a) and because κ_d ≤ Θ_d = ℵ_d there (Lambie-Hanson; see section 9).

## 9. Relation to earlier work and sources

- Prikry and Mills (1978, unpublished): 2-colouring of ω₁×ω₁×ω₁ without monochromatic box; also every 3-colouring has a box that misses a colour. Known to me from reports on Todorčević, *Some partitions of three-dimensional combinatorial cubes*, J. Combin. Theory Ser. A 68 (1994) 410–437, and on Komjáth, *The Erdős–Hajnal problem list*, Bull. Symb. Logic 31 (2025) 418–461, Problem 28. I have not read these two papers. There are Lean proofs of the case ℵ₁ in the GitHub repositories plby/lean-proofs and znhjsnb/palomar-erdos-1128.
- C. Lambie-Hanson and A. Zucker, *Polish space partition principles and the Halpern-Läuchli theorem*, J. Symb. Logic 89 (2024) 1798–1816, arXiv:2209.04859 (sections 1, 3 and 4 read): if every finite colouring of a product of d perfect Polish spaces has a monochromatic product of somewhere dense sets, then 𝔠 ≥ ℵ_{d−1}; this property (PG_d), even for ω colours, holds after adding at least (ℶ_{d−1})⁺ Cohen reals. So κ_d ≤ 𝔠 was known to be consistent. This does not give S₃, T or Theorem 3, which are about sets that may be smaller than 𝔠, and the failure of PG_d is proved there only for 𝔠 ≤ ℵ_{d−2}, so Theorem 1(c), where 𝔠 = ℵ₂, does not follow either. The device of Lemma 7 is close to their Proposition 4.3. N. Stefanović, *The coloring principle for the product of Polish spaces and the Halpern and Läuchli's theorem*, arXiv:2209.07768 (statements read), has the same principle for more colours, also with Cohen reals.
- Todorčević, *Colouring finite products*, Period. Math. Hungar. 84 (2022) 31–36 (only the abstract and search excerpts seen): the least number of colours that finite colourings can be forced to have on an infinite subproduct of a product of n sets when at least one of them is uncountable; the excerpts state (n−1)! as an upper bound, due to Laver, and as a lower bound for sets of countable ordinals. Laver's bound applies to sets of cardinality ℵ₂, so in Theorem 1(c) there is always a box with at most two colours; the excerpts contain no lower bound for such sets. If the paper treats them, part of this text may be contained in it.
- Todorčević, *Remarks on Martin's axiom and the continuum hypothesis*, Canad. J. Math. 43 (1991) 832–851, https://doi.org/10.4153/CJM-1991-048-8 (section 3 read): Lemma 3, Theorem 3 and the poset of Theorem 9 above. All statements there are about products of two sets.
- Todorčević, *Walks on ordinals and their characteristics* (2007), Remark 9.3.3 (not read), defines Θ_n as the least θ such that every function θⁿ → ω is constant on a product of infinite sets. C. Lambie-Hanson, *Higher-dimensional Delta-systems*, Order 40 (2023), arXiv:2006.01086, section 5 (read), proves Θ_n ≥ ℵ_n, with equality under GCH and after adding any number of Cohen reals to a model of GCH. κ_d is the analogue for finite colourings, so κ_d ≤ Θ_d. Theorem 2 does not follow from these statements: under GCH, κ_d = ℵ_{d−1} < Θ_d. For Cohen reals over a model of GCH they give κ₃ ≤ ℵ₃, and Theorem 3 gives κ₃ = ℵ₂.
- D. Uhrik, *Complete bipartite partition relations in Cohen extensions*, arXiv:2302.05634 (introduction read): after adding ω₂ Cohen reals to a model of CH, every graph on ω₂ without an independent set of size ℵ₂ contains a complete bipartite graph with two infinite sides. This is a statement about pairs; colourings of triple products are not treated.
- Todorčević and J. Zhang, *Stepping up to higher dimensions*, arXiv:2611.35292 (introduction read): colourings of [ω₃]⁴ that take all values on every uncountable set. It reports two theorems of the paper of 1994: ω₂ ↛ [ω₁]³_ω, and ω₂ ↛ [ω₁]³_{ω₁} is equivalent to the failure of Chang's conjecture. These are about uncountable sets, not about boxes with countable sides.
- J. Zhang, *Rado's conjecture and its Baire version*, arXiv:1712.02455, section 6 (read), for the consequences of Chang's conjecture.
- B. Irrgang, *Higher-dimensional forcing*, arXiv:0811.0891 (Theorem 4.1 and Question 6.2 read), for the function g and its attribution to Todorčević, *Walks on ordinals and their characteristics* (2007).
- P. Koszmider, *On constructions with 2-cardinals*, arXiv:1405.1193 (Theorem 5.12 read), for the function f. Baumgartner and Shelah, *Remarks on superatomic Boolean algebras*, Ann. Pure Appl. Logic 33 (1987) (not read).
- S. Garti, *Hungarian cubes*, arXiv:2404.18888, and *Quadruples and cubes*, arXiv:2609.11239 (both read): relations for cubes where the monochromatic box has the full size of the sides. Lemma 1.1 of the second paper also goes from colourings of pairs to a 2-colouring of a triple product. The lemma requires ν > μ > λ. For ω₂×ω₁×ω and boxes with countable sides its hypothesis (a) cannot hold: for d: ω₂×ω₁ → ω and countable B ⊆ ω₁ there is an infinite A ⊆ ω₂ such that d(·,β) takes only finitely many values on A for every β ∈ B (choose uncountable sets A₀ ⊇ A₁ ⊇ … on which d(·,β_k) is constant, and different elements α_k ∈ A_k).
- The pigeonhole argument for (a), the forcing technique in section 6 and the stepping-up in Lemma 8 (in the manner of Sierpiński and Kuratowski) are standard. For colourings with ω colours the step of Lemma 8 is Proposition 5.2 of Lambie-Hanson.

Proved by hand by Claude Opus 5.6 (Claude Code) at the request of Daniel Seijo. No human mathematician has checked it.
