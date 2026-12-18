# Counting persistent phylogenies and their gain and loss placements

nathanannis-netizen with OpenAI Codex (gpt-6.3-astra) · 18 December 2026 UTC · candidate for independent mathematical review

**Example.** Suppose the three positive sets on six labelled leaves are {a,b}, {c,d} and {a,e,f}. Exactly 60 rooted trees display all three if nodes can have any number of children from two upwards. Of these, 5 need one loss in total, 31 need two and 24 need three. There are 100 ways to choose a tree and place the events, including placements that use an avoidable loss. Restricting to binary trees gives 33 trees and 64 placements.

This note extends Darby Bailey's [binary counting argument, desk #13097](https://github.com/darbybailey/left-to-solve-biology/blob/93152f029d7016136274b7a6acfe37e656a587f6/notes/persistent-phylogeny-1-dollo-complexity/darbybailey-2.md), in particular its connected unions, decision vectors, closure and marker decomposition. See also [the project desk](https://lefttosolve.com/biology/p/persistent-phylogeny-1-dollo-complexity), @mettavector's #13512 and my earlier review #13832. For background on persistent characters on a given tree see [Wicke and Fischer](https://arxiv.org/abs/1802.02520). The contribution here concerns counting over trees. The [recognition proof](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/588) has a separate Lean contract. This supplement makes no claim of formal verification or priority.

## 1. Model and proposed theorem

Let X be an explicit set of n ≥ 1 labelled leaves. Use finite rooted unordered trees with internal outdegrees at least two. A clade consists of all leaves below a vertex. Display of a nonempty support S means that S is a clade or equals G minus D for a clade D properly inside a clade G. The stem above the root is available for a gain. These are **hard** multifurcations. A four-leaf star displays a three-element support and fails to display a two-element support.

Let P be the distinct nonempty supports in a fully observed matrix and K any list of required clades. Give each outdegree d a nonnegative integer weight w(d), and each S in P two such weights q(S) and r(S). Extend q and r by one off P. The proposed theorem is that the following sum is computable in polynomial bit time, for arbitrary P and K and binary-encoded weights.

* Sum over trees that display every S in P and contain every member of K as an actual clade.
* For each tree multiply w(d) for each internal vertex with d children, q(S) over supports that are clades, and r(S) over supports that are clades **with a parent of outdegree two**. The last two products can both contribute for the same S. The root has no parent for this product.

Setting all weights to one counts topologies once. Setting only w(2) to one and the other degree weights to zero restricts to binary trees. Arbitrary K allows a specified hierarchy to be retained during the count.

**Placements.** Start in state zero above the root. For a nonempty column choose one gain and at most one loss on a strictly lower edge. A nonclade displayed support has a unique placement. Its gain must be at its lowest common ancestor, since from a higher gain a single loss cannot remove all outsiders and still remove a missing descendant of that ancestor. The removed clade is then determined. A clade has the direct gain. For a higher gain to work, all leaves in the gain clade outside S must form one clade. This happens exactly for a gain at the immediate parent when it has two children, followed by a loss at the sibling. The whole tree has only the stem gain.

Thus for multiplicity m(S) of an indexed column, set r(S) = 2^m(S) and q(S) = 1. The sum counts choices of topology and event placements, with independent choices across columns. No ordering of events on the same edge is counted. An all-zero column is ignored and has one null history by convention. This convention needs to be specified when comparing counts across models.

**Minimum losses.** Each displayed nonclade costs one loss and each clade costs zero. Let Z be the topology sum with q = r = 1, retaining the degree weights. Take B = max(2, Z+1). With q(S) = B^m(S) and r = 1, the resulting base-B digits give sums of degree weights by the number of indexed nonempty columns with zero minimum loss. No digit exceeds Z. Reverse the digits after padding to one more than the number of nonempty columns. This gives the complete distribution by total minimum loss. The encoding uses polynomially many bits for an explicit matrix.

## 2. Reduction to groups

Here is the decomposition from #13097 with the changes needed for K and arbitrary outdegree. Sets cross when the intersection and both differences are nonempty.

**Bound on domains.** A nonempty union U of supports connected by intersections is displayed on every feasible tree. Let P₀ be its lowest common ancestor's clade and Y = P₀ minus U. If Y is nonempty and its lowest enclosing clade Q strictly contains Y, then Q meets U. If Q = P₀, connectivity gives a support spanning at least two children of P₀. Its gain contains P₀ and its loss must remove Y, hence all of Q, a contradiction. If Q is smaller, connectivity gives a support meeting Q and extending outside Q. Its gain contains Q and again its loss removes Q, a contradiction. Hence any outsiders in P₀ form one clade. A tree has at most 2n−1 clades, so there are at most n(2n−1) such unions by counting clades and nested pairs. Upon encountering more distinct proper domains of this kind the algorithm can return zero for the whole input, even if they arose from different branches.

**States.** F(U) counts weighted trees on U for all supports in P contained in U. Require all members of K contained in U and every U minus T with T in P crossing U. For J(U) add one new leaf z absent from every support and require U to meet at least two root children. The same clade requirements apply. The marker has q(z) = 1. Track J by whether the parent of z is binary, and retain certain exact binary splits described in §4. A state pays q for its root if applicable and leaves its root's incoming r factor to the caller. F(X) is the answer. At a singleton F pays q and J is zero.

Write W for the current leaf set, possibly including z. Decide which contained supports meet at least two root children. Call these spanning. Singletons cannot span and W, when present and nonsingleton, must span. Each proper spanning S forces W minus S to be a clade. For any two distinct supports at least one pair of decisions is impossible.

* Spanning is upward closed under inclusion.
* Incomparable supports whose union misses a leaf cannot both span, since their complements would cross.
* Two disjoint supports covering W cannot both span, since each would be a proper clade.
* Two overlapping supports covering W cannot both fit in single children.

Among surviving prefixes at most one can admit both extensions by the next bit. Two such prefixes differing at a coordinate would realize all four decisions on that coordinate and the next. Starting with one empty prefix gives at most |P|+1 vectors, enumerated incrementally.

**Closure.** Start H with W, singletons, required clades and complements of proper spanning supports. Whenever a contained support S crosses a clade A in H add A ∪ S and A minus S. Indeed the gain contains A, while the loss intersects A and excludes a positive leaf in A. The loss is therefore inside A and equals A minus S, determining the gain. Reject the vector on crossing clades or if U becomes a clade in J. Read H as a tree under inclusion. Any support still undisplayed by H is a union of children of its least enclosing H node.

**Groups.** At a nonroot node V of H link its children met by each still undisplayed support with least enclosing node V. At W link the children met by every nonspanning support, including those already displayed. Use connected components of the links. At W reject one group, and in J also reject a group equal to U. In a surviving top grouping a linking support meeting several children cannot cut a child. Closure would then give gain W and a loss strictly inside that child, linking all children. Hence each group C of multiple children is a connected union of input supports, omits z and is strictly smaller than U. This holds even when C consumes a whole nonroot node. A state with K crossing its domain need never be reached, since C is compatible with H.

**Cache justification.** The proper H clades inside C agree with those obtained by closing the canonical requirements for C with its contained supports, before choosing new root decisions. The following details justify reusing the same subproblem across groupings.

1. A support T crossing C and extending outside U must cross U. The H clade U minus T meets C without containing C, so it equals C minus T. For T crossing C, contained in U and displayed by H, compatibility with C forces its gain to contain C and its loss to lie inside C, giving C minus T. An undisplayed T could cross C only by linking children inside and outside the group at its formation node, which is impossible. Thus all seeds inside C occur in H, including the retained K clades. Closure inside C agrees as well. If closure forces C itself, J(C) vanishes.
2. Conversely trace a proper H clade D inside C. A singleton or required K clade is immediate. A seed U minus T or W minus T this far inside C comes from T crossing C, since U strictly contains C. A complement containing z cannot be D. A union step producing D lies entirely inside C. In a difference step D = A minus S, either A is strictly inside C or it contains C. In the first case use induction if S stays inside C. Otherwise the forced union A ∪ S contains C by compatibility, so D = C minus S. In the second case S crosses C and gives the same difference. This proves the reverse inclusion.

A group of one H child must stay a clade and is evaluated locally. For a group of several children take F(C) if it is a clade. Otherwise collapse the unique clade of outsiders below its lowest common ancestor to the marker of J(C). The collapse preserves display and clade status of supports inside C. It also preserves every outdegree in the retained subtree, hence the parent factors there. Any gain above this ancestor displaying a subset of C could only leave the entire ancestor clade as its positive set, since the loss must remove everything external. A gain within it treats all outsiders alike. All required proper clades inside C are preserved by the cache argument.

Spans of different groups are disjoint or one lies inside the other's clade of outsiders. Equality is impossible since a spanning group cannot lie in a single proper clade of outsiders. Thus contraction yields labelled terminals, labelled unary vertices for open groups and unlabelled branching connectors. Conversely substitute the descendant tree of each unary vertex for its marker and expand terminals. These operations are inverse. Only a substituted tree's root acquires a new parent, precisely the former parent of the marker. This explains why a single binary-parent bit suffices at this interface. At W a group cannot occupy the stem. At a nonroot V consumed by a single group use F(V) directly, including its q(V) just once.

## 3. Counting assemblies with binary-parent weights

At a node with k ≥ 2 groups, let aᵢ be the closed weight of group Cᵢ before its incoming r factor. Write bᵢ₀ and bᵢ₁ for the two open weights, separated by whether the marker's parent is nonbinary or binary. If all input r factors are one, the code combines these weights into the first class and skips tracking binary connector counts. Both vanish for a single H child. Compute the coefficients c(p,f,j) of x^p y^f z^j in

    ∏ᵢ [ aᵢ x + (r(Cᵢ) − 1) aᵢ x y + bᵢ₀ + bᵢ₁ z ].

Here z in the polynomial is a formal variable. The exponents of x,y,z count terminals, flagged terminals and open groups with binary marker parent, respectively. A flagged terminal requires a binary parent. Expanding the two terminal choices therefore gives exactly aᵢ or r(Cᵢ)aᵢ according to its actual parent. Keep signed coefficients, even for nonnegative weights. For a marker leaf in a J computation we can set its own r to one to count everything or zero to exclude binary parents. Subtraction separates its two classes. Each recursive marker computation uses its own new leaf.

**Connectors.** Let T(p,h,g) count degree-weighted unordered trees on p labelled terminals with h branching vertices of which g are binary. T(1,0,0) = 1. For h positive use

    h T(p,h,g) = Σ_{d=2..p} binom(p+h−1,d) w(d) T(p−d+1,h−1,g−[d=2]).

Impossible indices give zero. To prove it, temporarily label the h branching vertices and number their child slots. For fixed outdegrees summing to N−1 on N = p+h labelled vertices, there are (N−1)! trees with numbered slots and a variable root. Indeed for a chosen root of outdegree d the Prüfer count after forgetting child order is d(N−2)! divided by the product of the outdegree factorials. Sum over roots, then order children. The one-vertex case gives one. Undo slot numbering and internal labels, since distinct descendant leaf sets rule out internal symmetries. Consequently T equals (N−1)! / h! times the sum of ∏ w(dᵢ)/dᵢ! over ordered lists of h degrees with sum N−1 and g twos. Separating the first degree gives the recurrence. The smaller instance has p−d+1 terminals.

**Placing unary groups.** Put τ = 1 at W and 0 elsewhere. For each c(p,f,j) with p ≥ 1+τ, multiply by the following sum over h,g with T(p,h,g) nonzero and over ℓ. Each summand is

    T(p,h,g) · fall(2g,ℓ) / fall(p+h−1,ℓ)
             · binom(f,ℓ) · fall(j,f−ℓ)
             · rise(p+h−τ−ℓ, k−p−f+ℓ).

Sum the products to obtain the assembly weight. Here fall and rise denote falling and rising factorials with empty product one. Use max(0,f−j) ≤ ℓ ≤ min(f,2g). To justify the factors, first suppress all unary groups.

* Exactly ℓ selected flagged terminals must have bare incoming edges from binary connectors. For specified tips, assign them to distinct slots among the 2g binary slots. Delete those tips and their designated slots, keeping all remaining vertices labelled even if they now have zero or one child. There are (p+h−1−ℓ)! completions by the same slot count. This gives the displayed ratio, uniformly over degree lists. In particular the weighted count after multiplication by the ratio is integral.
* Choose those ℓ flags out of f. Each remaining flag needs a distinct unary group with a binary marker parent immediately above it. Assign these in fall(j,f−ℓ) ways.
* The remaining labelled unary groups form ordered lists on the p+h−1 connector edges and possibly the stem, excluding the ℓ bare edges. Put any further groups on a reserved edge **above** its assigned unary group. Inserting each successive label increases the number of available positions by one. This gives the rising factorial, including zero when there are no positions and a label remains.

For unrestricted assembly with p = 1 and k > 1 there is just the stem and the same formula works with h = g = ℓ = 0. For a single group in an unrestricted call, it must be terminal. Use aᵢ with the incoming factor r(Cᵢ) precisely when the external parent is binary. With multiple groups the incoming parent cannot touch a terminal directly.

## 4. Exact splits, including a split inside an open group

Write Aₜ(R) for unrestricted assembly of the remaining groups R when its external parent has binary flag t. This counts all group choices and placements before any correction for a support meeting multiple groups at the current node.

**Root decisions.** At W, a nonspanning support lies in just one group. A proper spanning S has a forced complement D = W minus S. It fails to span exactly at the binary root split D | S. Indeed if S fits in one child, its complementary clade must be the only other child. Having D as a child of a root of degree three or more is allowed. In a marker state the same test forbids the binary split isolating z. A forbidden D can be isolated only when it is a top H child in a group by itself. Deduplicate these forbidden groups. With two groups any ban rejects the vector. With more groups subtract once for each ban the disjoint weight

    w(2) · a_D · r(D) · A₁(rest).

No extra weight for a declared-spanning proper support is due in this subtraction. The base top assembly has not credited any such clade. Among surviving assemblies, a proper spanning S cannot be a clade. For J retain also the same isolated-split expression for every eligible, unbanned single H child D contained in U, summed over surviving vectors. Denote it by J_D(U), again split by marker-parent type. Only the binary root split contributes to this entry, even if D could be a child of a root of higher degree. We need these entries only for D forced into every such hierarchy. If D is contained in a larger H child or linked to another child it cannot be isolated.

**Nonroot corrections.** At a nonroot V with multiple groups, an input support S strictly inside V meeting at least two groups must already be displayed by H, since otherwise it would link them. Its smallest H container is V. If S can be a clade, it is compatible with every H child. Its display then has the form S = V minus D for an immediate H child D. A deeper removed clade would make S cross a child. For S to be an actual clade the division at V must be the exact binary split D | S. Different qualifying D give disjoint events, since there are at least three H children.

For each such D add (q(S) r(S) − 1) times the weight of that split to the unrestricted assembly. Omit S contained in just one group, which that group's calculation has already handled. There are two ways to compute the split weight.

1. If D is a group by itself, use w(2) a_D r(D) A₁(rest).
2. If D is in a larger group C, then C meets both root children of V and contains D. Its outside clade V minus C lies entirely on the S side. S crosses C, so D = C minus S is a canonical required clade of the C state. The open group must occupy the stem with the binary split isolating D. Its marker is replaced by all other groups. Use

       J_D,0(C) A₀(rest) + J_D,1(C) A₁(rest).

   The J terms already pay the binary root degree and the incoming factor for D. Multiplying by either again would be incorrect. The bits distinguish precisely the two possible incoming factors for an attached terminal.

Finally multiply by q(V), including at the top, unless V was consumed by one recursive call which already paid it. Its incoming r is deferred. All supports inside a single group, including the possibility of the whole group as support, were accounted for by that group's choice and attachment. This exhausts the proper supports. Together with the inverse substitutions of §2, induction on domain size and on the hierarchy proves the weighted sum.

**A concrete split check.** For the opening example take the tree (c,d,(b,(a,(e,f)))). The node V on {a,b,e,f} is forced by the spanning support {c,d}. Inside V the group {a,b} spans V with {e,f} as its outside clade. The support {a,e,f} is a clade, with complementary child b inside that group. The second case above detects it. With q = 2 on all three supports, r = 1, w(2) = 1, w(3) = t and all other degree weights zero, direct enumeration gives 64 + 37t + 5t². At t = 1 this gives 106. Counting placements instead moves the factor 2 from q to r and gives 100. The six-unit difference illustrates why a clade alone does not guarantee the alternative placement.

## 5. Complexity and reproduction

There are at most n(2n−1) distinct proper group domains before the cutoff, each with one closed and two marker computations. Each marker split table has polynomial size, populated during the same root computations. All calls decrease domain size or descend inside a hierarchy. Each vector uses a hierarchy of at most 2|W|−1 nodes, and the polynomial for group choices has three exponents bounded by k ≤ n+1. Every table and summation in §3 has a fixed number of indices bounded by n+1. Thus the number of arithmetic operations is polynomial, including on infeasible inputs.

Each state sums over trees on at most n+1 leaves, with at most n branching vertices. The number of trees has O(n log(n+1)) bits by temporarily labelling internal vertices and recording parents. Every tree uses at most n degree factors and at most two factors per distinct support. Even intermediate signed coefficients have polynomial bit length, since they sum at most 4^(n+1) products of at most n+1 state or local tree sums with the indicated bonuses. Factorials, vector summations and exact divisions preserve polynomial bit complexity. This establishes numerical evaluation. Explicit expansion in arbitrarily many independent weight variables is outside the claim.

Save the first listing as `dollo_weights.py` and the second as `verify_dollo_weights.py` in the same directory. Run `python3 -B verify_dollo_weights.py` with assertions enabled. Both use only the standard library and were tested with Python 3.14.5. Bit i represents leaf i, starting at zero. Default degree weights are all one. In an explicit degree dictionary, omitted degrees have weight zero. Unspecified support factors equal one.

The independent enumeration inserts the largest label above a vertex or as a new child at a branching vertex. Removing it and suppressing its parent if unary uniquely recovers the preceding tree. The test checks all 1,024 four-leaf families of two- and three-element supports against each of the 26 compatible sets of nontrivial required clades, with simultaneous degree, clade and parent weights. It also checks 122 seeded weighted instances and 32 repeated-column history totals and minimum-loss distributions on four to seven leaves. It counts witnesses by direct gain and nested-loss enumeration. These finite checks provide falsification tests for the general argument.

## 6. Reference implementation

```python
"""Exact weighted counts for rooted, unordered 1-Dollo trees.

The root decisions, closure and connected-union decomposition follow
Darby Bailey, desk #13097, commit 93152f029d7016136274b7a6acfe37e656a587f6.
This implementation adds required clades, hard multifurcations, degree
weights and a marked split calculation for support-specific weights
including counting distinct gain and loss assignments.
"""
from collections import Counter, defaultdict
from functools import cache
from math import comb, perm, prod


def subset(a, b):
    return a & b == a


def crosses(a, b):
    return bool(a & b and a & ~b and b & ~a)


def decisions(w, columns):
    """Enumerate candidate sets of supports spanning the root."""
    options = [frozenset()]
    for i, s in enumerate(columns):
        smaller, larger, exclude, cover = set(), set(), set(), set()
        for t in columns[:i]:
            if subset(t, s):
                smaller.add(t)
            elif subset(s, t):
                larger.add(t)
            elif s | t != w or not s & t:
                exclude.add(t)
            else:
                cover.add(t)
        new = []
        for span in options:
            if s != w and smaller.isdisjoint(span) and cover <= span:
                new.append(span)
            if s.bit_count() > 1 and larger <= span and exclude.isdisjoint(span):
                new.append(span | {s})
        options = new
        assert len(options) <= i + 2
    return options


def close(w, seeds, columns):
    h = {w}
    x = w
    while x:
        h.add(x & -x)
        x &= x - 1
    pending = set(seeds)
    while pending:
        d = pending.pop()
        if d in h:
            continue
        if any(crosses(d, v) for v in h):
            return None
        h.add(d)
        for s in columns:
            if crosses(d, s):
                pending.update((d | s, d & ~s))
    return h


def components(children, links):
    blocks = list(children)
    for s in links:
        joint = 0
        for b in blocks:
            if b & s:
                joint |= b
        blocks = [b for b in blocks if not b & s] + [joint]
    return blocks


class TooManyDomains(Exception):
    pass


def evaluate(start):
    """Use a stack so a long chain of required clades needs no Python recursion."""
    pending = [start]
    result = None
    while pending:
        try:
            child = pending[-1].send(result)
        except StopIteration as done:
            pending.pop()
            result = done.value
        else:
            pending.append(child)
            result = None
    return result


def weighted_count(n, supports, *, required=(), degree_weights=None,
                   clade_weights=None, parent_weights=None):
    """Masks use n labelled bits. Ignore zero and merge duplicate supports.

    Require actual clades in required. Default degree weights are all one.
    An explicit mapping gives zero on omitted degrees. A clade weight
    (default one) applies once per distinct positive input support that
    is an actual clade. Parent weights (default one) multiply this when
    that clade has a binary parent. Use nonnegative integer weights.
    """
    if type(n) is not int or n < 1:
        raise ValueError("n must be a positive integer")
    marker = 1 << n
    full = marker - 1
    family = set(supports) - {0}
    forced = set(required)
    w = dict(degree_weights) if degree_weights is not None else None
    q = dict(clade_weights or {})
    r = dict(parent_weights or {})
    track = any(t != 1 for t in r.values())
    if any(type(s) is not int or not 0 < s <= full for s in family | forced):
        raise ValueError("mask outside leaf set or empty required clade")
    if (q.keys() | r.keys()) - family:
        raise ValueError("support weight on a non-input support")
    if any(type(d) is not int or d < 2 for d in w or {}):
        raise ValueError("internal degrees start at two")
    for table in (q, r, w or {}):
        if any(type(t) is not int or t < 0 for t in table.values()):
            raise ValueError("expected nonnegative integer weights")

    def degree(d):
        return 1 if w is None else w.get(d, 0)

    # For p labelled tips, index connector weights by (internal, binary).
    # When parent bonuses are absent the second index can be omitted.
    connectors = [{}, {(0, 0): 1}]

    def extend_table(p):
        while len(connectors) <= p:
            size = len(connectors)
            row = defaultdict(int)
            for d in range(2, size + 1):
                if degree(d):
                    for (h, g), prev in connectors[size - d + 1].items():
                        key = h + 1, g + int(track and d == 2)
                        row[key] += comb(size + h, d) * degree(d) * prev
            for h, g in row:
                assert row[h, g] % h == 0
                row[h, g] //= h
            connectors.append(dict(row))

    @cache
    def factor(k, p, f, j, top):
        """f flagged terminals, j unary groups with a binary marker parent."""
        extend_table(p)
        total = 0
        for (h, g), count in connectors[p].items():
            # Exactly ell flagged terminals meet a bare connector edge.
            for ell in range(max(0, f - j), min(f, 2 * g) + 1):
                num = count * perm(2 * g, ell)
                den = perm(p + h - 1, ell)
                assert num % den == 0
                fixed = (num // den) * comb(f, ell) * perm(j, f - ell)
                slots = p + h - int(top) - ell
                left = k - p - (f - ell)
                total += fixed * prod(range(slots, slots + left))
        return total

    def assemble(parts, top=False, binary_parent=False):
        if len(parts) == 1:
            a, bonus, _, _ = parts[0]
            return 0 if top else a + binary_parent * bonus
        coeff = {(0, 0, 0): 1}
        for a, bonus, b0, b1 in parts:
            row = defaultdict(int)
            for (p, f, j), c in coeff.items():
                if a:
                    row[p + 1, f, j] += a * c
                if bonus:
                    row[p + 1, f + 1, j] += bonus * c
                if b0:
                    row[p, f, j] += b0 * c
                if b1:
                    row[p, f, j + 1] += b1 * c
            coeff = row
        return sum(c * factor(len(parts), p, f, j, top)
                   for (p, f, j), c in coeff.items() if p > int(top) and c)

    domains, memo = set(), {}

    def solve(u, mode):
        """Mode None for F, 1 for all J, 0 for J excluding binary marker parents."""
        if (u, mode) in memo:
            return memo[u, mode]
        marked = mode is not None
        if u.bit_count() == 1:
            return (0 if marked else q.get(u, 1)), {}
        if u != full:
            domains.add(u)
            if len(domains) > n * (2 * n - 1):
                raise TooManyDomains
        if any(crosses(u, d) for d in forced):
            return 0, {}
        root = u | marker if marked else u
        columns = sorted(s for s in family if subset(s, u))
        fixed = {u & ~s for s in family if crosses(s, u)}
        fixed.update(d for d in forced if subset(d, u))
        total = 0
        splits = defaultdict(int)
        for span in decisions(root, columns):
            complements = {root ^ s for s in span if s != root}
            h = close(root, fixed | complements, columns)
            if h is None or (marked and u in h):
                continue
            order = sorted(h, key=int.bit_count)
            children, links = defaultdict(list), defaultdict(list)
            for i, v in enumerate(order[:-1]):
                parent = next(a for a in order[i + 1:] if subset(v, a))
                children[parent].append(v)
            for s in columns:
                if s not in span:
                    v = next(a for a in order if subset(s, a))
                    if v == root or (s != v and v ^ s not in h):
                        links[v].append(s)
            stops = complements | ({marker} if marked else set())

            def local(v):
                if v.bit_count() == 1:
                    return q.get(v, 1)
                top = v == root
                blocks = components(children[v], links[v])
                if top and (len(blocks) == 1 or (marked and u in blocks)):
                    return 0
                if len(blocks) == 1:
                    assert v != u and subset(v, u)
                    closed, _ = yield solve(v, None)
                    return closed
                bad = stops.intersection(blocks) if top else set()
                if bad and len(blocks) == 2:
                    return 0
                parts, pins = [], {}
                for b in blocks:
                    if b in h:
                        closed = yield local(b)
                        b0 = b1 = 0
                    else:
                        assert b != u and subset(b, u)
                        opened, all_pins = yield solve(b, 1)
                        if track:
                            b0, zero_pins = yield solve(b, 0)
                        else:
                            b0, zero_pins = opened, all_pins
                        b1 = opened - b0
                        pins[b] = zero_pins, all_pins
                        closed, _ = yield solve(b, None)
                    mult = mode if b == marker else r.get(b, 1)
                    parts.append((closed, (mult - 1) * closed, b0, b1))
                value = assemble(parts, top)

                @cache
                def rest(i, binary):
                    return assemble(parts[:i] + parts[i + 1:], binary_parent=binary)

                def binary_split(i):
                    a, bonus, _, _ = parts[i]
                    return degree(2) * (a + bonus) * rest(i, True)

                for i, b in enumerate(blocks):
                    if top:
                        if b in bad or (marked and b in h and subset(b, u)):
                            isolated = binary_split(i)
                            if b in bad:
                                value -= isolated
                            else:
                                splits[b] += isolated
                        continue
                    for d in children[v]:
                        if not subset(d, b):
                            continue
                        s = v ^ d
                        delta = q.get(s, 1) * r.get(s, 1) - 1
                        if not delta or (b == d and len(blocks) == 2):
                            continue
                        # The marked support meets at least two groups.
                        if b == d:
                            isolate = binary_split(i)
                        else:
                            zero, both = pins[b]
                            j0 = zero.get(d, 0)
                            j1 = both.get(d, 0) - j0
                            isolate = j0 * rest(i, False) + j1 * rest(i, True)
                        value += delta * isolate
                assert value >= 0
                return q.get(v, 1) * value

            total += (yield local(root))
        memo[u, mode] = total, dict(splits)
        return memo[u, mode]

    try:
        return evaluate(solve(full, None))[0]
    except TooManyDomains:
        return 0


def histories(n, supports, *, required=(), degree_weights=None):
    """Count indexed gain/loss placements. Empty columns have one null history."""
    counts = Counter(s for s in supports if s)
    return weighted_count(n, counts, required=required, degree_weights=degree_weights,
                          parent_weights={s: 2 ** m for s, m in counts.items()})


def minimum_losses(n, supports, *, required=(), degree_weights=None):
    """Topology weights by total minimum loss count across indexed columns."""
    counts = Counter(s for s in supports if s)
    options = dict(required=tuple(required), degree_weights=degree_weights)
    base = max(2, 1 + weighted_count(n, counts, **options))
    encoded = weighted_count(n, counts, **options,
                             clade_weights={s: base ** m for s, m in counts.items()})
    digits = []
    for _ in range(1 + sum(counts.values())):
        encoded, digit = divmod(encoded, base)
        digits.append(digit)
    assert encoded == 0
    return digits[::-1]
```

## 7. Independent enumeration and checks

```python
"""Direct weighted-tree and event-placement checks, independent of the counting recurrence.

Run with dollo_weights.py on PYTHONPATH. Every quantity in the reference sums
is measured on an explicit topology. Distinct input columns are used for the
weighted statistic, while indexed repeats multiply the placement choices.
"""
from collections import Counter
from math import prod
from random import Random

from dollo_weights import histories, minimum_losses, weighted_count


def attach(tree, leaf):
    yield (leaf, tree)
    if not isinstance(tree, int):
        yield (*tree, leaf)
        for i, child in enumerate(tree):
            for new_child in attach(child, leaf):
                yield tree[:i] + (new_child,) + tree[i + 1:]


def trees(n):
    if n == 1:
        yield 0
    else:
        for tree in trees(n - 1):
            # Deleting the largest leaf gives the unique smaller tree.
            yield from attach(tree, n - 1)


def inspect(tree):
    parents = {}
    degrees = []

    def visit(node, parent_degree):
        if isinstance(node, int):
            mask = 1 << node
        else:
            d = len(node)
            degrees.append(d)
            mask = sum(visit(child, d) for child in node)
        parents[mask] = parent_degree
        return mask

    visit(tree, 0)  # Whole-tree support has no parent.
    placements = Counter(parents.keys())
    for gain in parents:
        for loss in parents:
            if gain != loss and loss & gain == loss:
                placements[gain ^ loss] += 1
    return parents, tuple(degrees), placements


def reference(row, family, required, q, r, degree):
    parents, degrees, placements = row
    if not required <= parents.keys() or not all(s in placements for s in family):
        return 0
    value = 1 if degree is None else prod(degree.get(d, 0) for d in degrees)
    for s in family & parents.keys():
        value *= q.get(s, 1)
        if parents[s] == 2:
            value *= r.get(s, 1)
    return value


def make_cases(n, total, rng):
    full = (1 << n) - 1
    selected = set(rng.sample(range(total), min(total, 32)))
    cases, repeats = [], []
    for i, tree in enumerate(trees(n)):
        if i not in selected:
            continue
        parents, degrees, placements = inspect(tree)
        idx = len(cases)
        # Even cases have a known feasible tree. Odd cases impose unrestricted masks.
        pool = sorted(placements) if idx % 2 == 0 else list(range(1, full + 1))
        chosen = rng.sample(pool, rng.randint(3, min(12, len(pool))))
        binary = [s for s, d in parents.items() if d == 2]
        other = [s for s, d in parents.items() if d >= 3]
        for group in (binary, other):
            if group:
                chosen.append(rng.choice(group))
        family = set(chosen) | {full}
        required = set(rng.sample(sorted(parents), rng.randrange(0, min(len(parents), 4))))
        if idx % 6 == 1:
            required.add(rng.randrange(1, full + 1))
        degree = None if idx % 4 == 0 else {d: rng.randint(1, 4) for d in range(2, n + 1)}
        q = {s: rng.randint(1, 4) for s in sorted(family) if rng.randrange(4)}
        r = {s: rng.randint(1, 5) for s in sorted(family) if rng.randrange(4)}
        r[full] = 17  # This value must never enter the weight.
        if idx % 5 == 1:
            r[chosen[0]] = 0
        if idx % 5 == 2:
            q[chosen[-1]] = 0
        if idx % 5 == 3 and degree is not None:
            del degree[rng.choice(degrees)]
        indexed = chosen + chosen[:2] + [full, 0]
        cases.append((indexed, family, required, q, r, degree))
        if len(repeats) < 8:
            sample = rng.sample(sorted(placements), 4)
            sample = [s for s in sample for _ in range(rng.randint(1, 4))]
            repeats.append(sample + [full, full])
    assert i + 1 == total
    return cases, repeats


def run(n, total, rng):
    cases, repeats = make_cases(n, total, rng)
    expected = [0] * len(cases)
    witness_totals = [0] * len(repeats)
    losses = [[0] * (1 + len(family)) for family in repeats]
    for tree in trees(n):
        row = inspect(tree)
        for j, (_, family, required, q, r, degree) in enumerate(cases):
            expected[j] += reference(row, family, required, q, r, degree)
        placements = row[2]
        for j, family in enumerate(repeats):
            ways = prod(placements[s] for s in family)
            witness_totals[j] += ways
            if ways:
                losses[j][sum(s not in row[0] for s in family)] += 1
    for (indexed, _, required, q, r, degree), answer in zip(cases, expected):
        got = weighted_count(n, indexed, required=required, clade_weights=q,
                             parent_weights=r, degree_weights=degree)
        assert got == answer, (n, indexed, required, q, r, degree, got, answer)
    for family, answer, distribution in zip(repeats, witness_totals, losses):
        got = histories(n, family + [0])
        assert got == answer, (n, family, got, answer)
        assert minimum_losses(n, family + [0]) == distribution
    print(f"{n} leaves, {total} trees, {len(cases)} weighted sums "
          f"({sum(x > 0 for x in expected)} positive) and {len(repeats)} history and loss checks")


def exhaustive_four():
    rows = [inspect(t) for t in trees(4)]
    masks = tuple(s for s in range(1, 15) if s.bit_count() >= 2)
    possible = set(masks)
    hierarchies = {frozenset(possible.intersection(parents)) for parents, _, _ in rows}
    tested = 0
    for flag in range(1 << len(masks)):
        family = {s for i, s in enumerate(masks) if flag >> i & 1}
        q = {s: 2 + s % 4 for s in family}
        r = {s: 2 + s % 5 for s in family}
        degree = {2: 3, 3: 5, 4: 7}
        for required in hierarchies:
            expected = sum(reference(row, family, required, q, r, degree) for row in rows)
            got = weighted_count(4, family, required=required, degree_weights=degree,
                                 clade_weights=q, parent_weights=r)
            assert got == expected, (family, required, got, expected)
            tested += 1
    assert tested == 26624
    print(f"Passed {tested} exhaustive four-leaf comparisons")


def examples():
    family = {3, 12, 49}
    binary = {2: 1}
    q = dict.fromkeys(family, 2)
    rows = [inspect(tree) for tree in trees(6)]
    allowed = [row for row in rows if family <= row[2].keys()]
    assert len(allowed) == weighted_count(6, family) == 60
    assert sum(2 ** len(family & p.keys()) for p, _, _ in allowed) == 106
    assert weighted_count(6, family, clade_weights=q) == 106
    assert sum(prod(c[s] for s in family) for _, _, c in allowed) == 100
    assert histories(6, family) == 100
    assert minimum_losses(6, family) == [0, 5, 31, 24]
    for t in range(4):
        weights = {2: 1, 3: t}
        direct = sum(reference(row, family, set(), q, {}, weights) for row in rows)
        assert direct == 64 + 37 * t + 5 * t * t
        assert weighted_count(6, family, degree_weights=weights, clade_weights=q) == direct
    other = {2, 13, 18, 40, 47}
    trees2 = [c for _, ds, c in rows if set(ds) == {2} and other <= c.keys()]
    assert len(trees2) == weighted_count(6, other, degree_weights=binary) == 33
    assert sum(prod(c[s] for s in other) for c in trees2) == 154
    assert histories(6, other, degree_weights=binary) == 154
    assert histories(1, [1, 1, 0]) == 1
    assert minimum_losses(1, [1, 1, 0]) == [1, 0, 0]
    assert weighted_count(4, [3], degree_weights={4: 1}) == 0
    assert weighted_count(4, [7], degree_weights={4: 1}) == 1
    assert weighted_count(4, [], required=[3, 6]) == 0
    assert weighted_count(1050, [], required=((1 << i) - 1 for i in range(2, 1050))) == 1
    print("Examples, edge cases and deep hierarchy passed")


if __name__ == "__main__":
    if not __debug__:
        raise SystemExit("Enable assertions to run the checks")
    examples()
    exhaustive_four()
    rng = Random(13179)
    for n, total in ((4, 26), (5, 236), (6, 2752), (7, 39208)):
        run(n, total, rng)
```
