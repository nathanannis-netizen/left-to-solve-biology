# How many triple marginals determine a joint law of persistent Dollo filling counts?

A supplementary combinatorial result for the Cancer Evolution challenge. This note builds on Darby Bailey's [desk handoff #13208](https://lefttosolve.com/api/desk/board?problem=persistent-phylogeny-1-dollo-complexity&since=13207), which gives the change-path product, reconstruction from all triples, and a three-column obstruction to using pairs alone. The contribution here is an optimal choice of triples after the pairs are known, with exact formulas for probabilities and mixed moments. The main recognition problem has a separate Lean contract.

## Result

Fix a rooted, unordered, unranked binary tree with $b\ge2$ observed labelled leaves, including a stem above the root. Choose a uniform extension by the same $m\ge1$ new labelled leaves for all $p$ indexed characters. The restriction to the observed leaves is fixed. Each observed character has at least one positive leaf and admits a single gain and at most one loss. For each character $j$, let $C_j$ be the number of binary assignments to the new leaves that achieve the minimum number of losses, allowing one gain.

Suppose $b,m$ and all one- and two-column marginal laws of $C$ are given. The supports and their change locations are unknown. A query gives the marginal law on **one specified triple**. Exact probabilities are assumed.

* **After inspecting the pairs**, at most $\lfloor p/3\rfloor$ triple queries suffice. They can all be chosen in one round. The worst-case bound is sharp even for procedures choosing later triples based on earlier answers.
* **Before inspecting any pair data**, a fixed universal list must include every one of the $\binom p3$ triples in the worst case. This lower bound holds even if the univariate laws are available first.
* A test on the pair data identifies the potentially ambiguous components. There is at most one query per such component. In fact only one probability per selected triple is needed.

Worst cases are over observed tree sizes and character systems, for any fixed $m\ge1$. The comparisons can use the same observed tree on both sides. Geometry on a specified small tree may further restrict the possibilities.

## From marginals to an incidence problem

There are $B=2b-1$ original edges. Let $E_j$ contain the incoming edge of the lowest common ancestor of the observed positive leaves and the incoming edges of maximal positive-free subtrees below that vertex. Thus $1\le |E_j|\le2$. Let $L_e$ count edges along the path replacing original edge $e$.

The gain on the observed skeleton must enter the lowest common ancestor at optimum. A higher gain would require a further loss on a positive-free sibling. Each maximal positive-free subtree below that ancestor requires one loss. Restricting an optimum extension to the skeleton therefore uses up all changes. Each required change may be placed anywhere along its own path. Moving it across a subdivision flips the nonempty hidden subtree attached there. Different placements give different fillings and
$$
C_j=\prod_{e\in E_j}L_e.
$$

Insert hidden leaves in a prescribed label order, each time subdividing an edge and adding the new leaf. Reverse deletion is unique, including when the stem is subdivided. At step $t$ the number of choices is $B+2t$. The chance that a specified original path grows by one is $L_e/(B+2t)$, so the vector of lengths is exchangeable. For a set $J$ of column indices, write $u_J=|\bigcup_{j\in J} E_j|$. Avoiding those paths at every insertion gives
$$
\Pr(C_j=1\text{ for all }j\in J)=
\prod_{t=0}^{m-1}\frac{B+2t-u_J}{B+2t}.
$$
The right side strictly decreases on the integers $0\le u_J\le B$, including its last step to zero. Hence single and pair data give the sizes and all pairwise intersections. A triple query recovers its triple intersection by inclusion-exclusion.

It suffices to reconstruct the multiset of edge masks $M_e=\{j:e\in E_j\}$, padding empty masks to $B$. By exchangeability these determine the joint law. Conversely that law gives every union size. The number of masks contained in any index set $S$ equals $B-u_{S^c}$, and inclusion-exclusion recovers each exact multiplicity.

## Choosing the queries

Collapse equal change sets, detectable from their sizes and pair intersections. Restore repeated indices at the end. Form a graph on distinct columns, joining columns whose change sets intersect. Distinct columns share at most one edge. Different components use disjoint sets of edges. No independence of the random lengths is needed.

Think of original tree edges as points. For a point $x$ let $I(x)$ be the set of remaining columns containing it. If $A=\{x,y\}$ and $I(x)$ is known, then the entire other incident set is
$$
I(y)=\{A\}\cup\bigl(N(A)\setminus I(x)\bigr),
$$
where $N(A)$ is the open neighborhood of column $A$. This follows because no other distinct column contains both $x$ and $y$. One incident set propagates throughout a connected component. These sets are exactly the nonempty masks. For an isolated two-point column use two copies of its one-index mask.

A singleton column supplies its incident set immediately, by taking it and its neighbors. A component of two-point columns without triangles is also forced. For any adjacent pair, their common point occurs in just those two columns, since a third would make a triangle.

In a remaining component choose any triangle of columns $A,B,C$. Three distinct pairwise intersecting two-point sets have exactly two forms, up to point names.

1. A star $\{x,a\},\{x,b\},\{x,c\}$ has a common point.
2. A triangle $\{x,a\},\{x,b\},\{a,b\}$ has none.

The triple intersection distinguishes the two. In the star case, any other neighbor common to $A,B$ contains $x$ precisely when it meets $C$. The only exception to containing $x$ is the pair $\{a,b\}$, disjoint from $C$. In the triangle case, $C$ already is that exceptional pair, so all other common neighbors contain $x$. This gives $I(x)$ and the propagation rule completes the component. The selected triples are disjoint, giving the claimed upper bound.

### When can a query be skipped?

For a component consisting entirely of distinct two-point columns, the two readings can both work only when its graph is $K_{3+k}$ with $k$ disjoint edges deleted, for $k=0,1,2,3$. In the triangle reading any further pair meets either zero or two of the three columns. In the star reading a pair joining the four star points to an external point meets one or three. No such pair can occur under both readings. Connectedness therefore confines the whole component to four points in the star reading. Only the three tip-to-tip pairs can be added. Each misses a different star edge and they meet one another, giving exactly the graphs listed.

Conversely, realize those graphs by the star and a subset of the tip-to-tip pairs. Replace every pair by its complement in the four-point set. Pair intersections are unchanged, while the original star becomes a triangle. In every other component one can try both readings, propagate, and check sizes and pair incidences, retaining the unique consistent result. The test is purely combinatorial. Enough unused points must be available to realize a four-point reading.

If $q$ components have the listed form, the abstract incidence problem has exactly $2^q$ solutions up to renaming points when there is enough room. All choices can be realized simultaneously on one sufficiently large observed caterpillar. Assign the required points to distinct spine edges separated by at least one intervening edge. For a singleton use the entire clade below its edge. For a pair take the clade below the higher edge minus the clade below the lower one. The separation ensures that positives survive in both child branches at the higher edge's lower vertex, so the minimum change set is exactly that pair. The stem is allowed. Padding the tree supplies unused edges.

## Sharpness and the role of query order

Take $\lfloor p/3\rfloor$ disjoint groups of three indexed columns. On a separate four-point set for each group, independently choose the star or the triangle. Place any remaining columns on their own disjoint point sets. The caterpillar construction realizes the resulting systems with the same $b,m$ and tree. All single and pair laws agree. A triple drawn across groups sees at most two columns from any one group, so its projected masks agree as well, including empty padding. In contrast, each complete group has union size four or three, distinguishing its own choice for every $m\ge1$. Any procedure omitting one group cannot distinguish the two inputs obtained by switching that group. This applies along any adaptive query transcript. The same reasoning gives a lower bound of $q$ for the ambiguous components above with sufficient space.

For a list of triples chosen in advance, take any omitted triple and place the star/triangle choice on precisely those indices. Give all remaining indices disjoint two-point change sets. All univariate data can thus be fixed in advance to the same two-point law. Every listed triple has identical projected mask multiplicities in the two systems. The omitted triple distinguishes them. This proves the universal list lower bound, with sufficiency from the reconstruction above.

## Computing the recovered law

For an increment vector $x=(x_e)_{e=1}^B$ of nonnegative integers write $L_e=1+x_e$ and $h=\sum_e x_e$. The number of extensions giving this **particular vector** is
$$
w_m(h)=\frac{h(2m-h-1)!}{2^{m-h}(m-h)!},\qquad 1\le h\le m.
$$
All other totals have weight zero for $m\ge1$. To see this, order the subdivision slots along each original edge from parent to child. Each slot carries one nonempty hidden-only subtree on its own set of labels. The exponential generating function $T$ for such trees satisfies $T=z+T^2/2$, because a root is a leaf or an unordered pair of subtrees. The slots are distinguished, so their count is $m![z^m]T^h$. Applying Lagrange inversion to $T=z/(1-T/2)$ gives the displayed weight. Thus conditional on $h$, the increments are uniform over weak compositions of $h$ into $B$ parts.

For specified counts $(c_j)$, sum $w_m(\sum_e x_e)$ over the vectors satisfying $\prod_{e\in E_j}(1+x_e)=c_j$ for all $j$, and divide by $\prod_{t=0}^{m-1}(B+2t)$. To omit unused edges from the enumeration, let $u$ be the number of used edges. For a specified vector on those $u$ edges with total $h'$, its numerator is $m![z^m]T^{h'}(1-T)^{-(B-u)}$. Each unused edge contributes a sequence of zero or more slots.

### Mixed moments without enumerating extensions

For nonnegative integers $k_e$ let $K=\sum_e k_e$ and let $r^{\overline{k}}$ be the rising factorial. Then
$$
\mathbb E\prod_e L_e^{\overline{k_e}}
=\left(\prod_e k_e!\right)
\prod_{t=0}^{m-1}\left(1+\frac{K}{B+2t}\right).
$$
Indeed, increasing $L_e$ multiplies its factor by $(L_e+k_e)/L_e$ and has conditional probability $L_e/(B+2t)$. At most one original path grows at a step. Initially every length is one, which proves the formula by induction.

To compute $\mathbb E\prod_j C_j^{a_j}$ put $d_e=\sum_{j\in M_e}a_j$ and define
$$
P(z)=\prod_e\left(\sum_{k=0}^{d_e}(-1)^{d_e-k}
\left\{\begin{matrix}d_e\\k\end{matrix}\right\} k!\,z^k\right),
$$
using Stirling numbers of the second kind. The power-to-rising-factorial identity gives the requested moment as
$$
\sum_K [z^K]P(z)\prod_{t=0}^{m-1}\left(1+\frac{K}{B+2t}\right).
$$
The calculation uses only the recovered masks and rational arithmetic.

## Scope and background

The component argument is an incidence reconstruction argument for a labelled line graph. The graph exceptions are classical. See [Cameron, Prellberg and Stark on line graphs and 2-covers](https://maths.qmul.ac.uk/~pjc/preprints/cover.pdf) and the [strong isomorphism theorem in Borel line graphs](https://www.cambridge.org/core/journals/journal-of-symbolic-logic/article/borel-line-graphs/4D1A37B022357B27ABFFD6C2C8ABA769). The proof here handles the query choice, the lower bounds and their realization as minimum Dollo change sets explicitly. See also [Combinatorial perspectives on Dollo-k characters in phylogenetics](https://arxiv.org/abs/2011.13479). The extension model and preceding triple result are credited to Darby Bailey in the introduction. This note concerns exact marginal information, with no sampling or estimation claims.

## Reproducible checks

Each Python block is standalone and uses only the standard library. Run with Python 3.10 or later, with assertions enabled. The finite checks illustrate the proofs.

### All distinct indexed columns through six

The first program enumerates nonempty mask multisets. Each column chooses one or two existing or fresh points, so deleting the last bit recovers a unique predecessor. Coincident columns are removed as in the proof. For each pair-data class the script selects triples using the predicted component shapes and checks that every answer vector occurs exactly once. Empty points can always be added.

| Columns | Mask multisets | Pair-data classes | Classes with ambiguity | Maximum queries |
|---:|---:|---:|---:|---:|
| 1 | 2 | 2 | 0 | 0 |
| 2 | 7 | 7 | 0 | 0 |
| 3 | 43 | 42 | 1 | 1 |
| 4 | 403 | 389 | 14 | 1 |
| 5 | 5,245 | 5,100 | 145 | 1 |
| 6 | 89,132 | 87,457 | 1,655 | 2 |


```python
"""Enumerate unordered nonempty masks for indexed, distinct change sets of size 1 or 2."""
from collections import defaultdict
from itertools import combinations


def extend(masks, index):
    # Each existing edge may acquire bit i. Two slots suffice for fresh edges.
    bit = 1 << index
    slots = masks + (0, 0)
    used = set()
    for size in (1, 2):
        for choice in combinations(range(len(slots)), size):
            rows = list(slots)
            for k in choice:
                rows[k] |= bit
            new = tuple(sorted(filter(None, rows)))
            if new in used:
                continue
            used.add(new)
            if any(all(bool(row & bit) == bool(row & (1 << j)) for row in new)
                   for j in range(index)):
                continue
            yield new


def pair_data(masks, n):
    # Record singleton columns and the adjacency graph of all distinct sets.
    singles = sum(1 << i for i in range(n)
                  if sum(bool(x & (1 << i)) for x in masks) == 1)
    neighbors = [0] * n
    for row in masks:
        for i in range(n):
            if row & (1 << i):
                neighbors[i] |= row ^ (1 << i)
    return singles, tuple(neighbors)


def ambiguous_triples(singles, neighbors):
    remaining = set(range(len(neighbors)))
    while remaining:
        component = {remaining.pop()}
        queue = list(component)
        while queue:
            vertex = queue.pop()
            adjacent = {i for i in remaining if neighbors[vertex] & (1 << i)}
            remaining.difference_update(adjacent)
            component.update(adjacent)
            queue.extend(adjacent)
        if any(singles & (1 << i) for i in component):
            continue
        for trio in combinations(sorted(component), 3):
            mask = sum(1 << i for i in trio)
            if any((neighbors[i] & mask).bit_count() != 2 for i in trio):
                continue
            others = component.difference(trio)
            hits = {neighbors[i] & mask for i in others}
            if (len(hits) == len(others)
                    and all(x.bit_count() == 2 for x in hits)
                    and all(neighbors[i] & (1 << j) for i, j in combinations(others, 2))):
                yield mask
            break


tables = [()]
for n in range(1, 7):
    tables = [t for old in tables for t in extend(old, n - 1)]
    groups = defaultdict(list)
    for rows in tables:
        groups[pair_data(rows, n)].append(rows)
    ambiguous = max_queries = 0
    for data, options in groups.items():
        queries = list(ambiguous_triples(*data))
        answers = {tuple(any(row & q == q for row in rows) for q in queries)
                   for rows in options}
        assert len(answers) == len(options) == 2 ** len(queries)
        ambiguous += len(options) > 1
        max_queries = max(max_queries, len(queries))
    assert max_queries == n // 3
    print(n, len(tables), len(groups), ambiguous, max_queries)
```

### Point masses and moments

The second program checks 4,116 increment-vector weights and 1,134 mixed edge moments against an integer insertion recurrence. It also compares 81 joint histogram cells and 324 mixed column moments against direct enumeration of binary hidden assignments on 3,820 extended trees, including repeated columns.

```python
"""Finite checks for joint Dollo filling counts on labelled binary tree extensions.

Run with Python 3.10 or later. Uses integer arithmetic and exact fractions.
The stem is an edge. Hidden labels are inserted in a prescribed order.
"""

from collections import Counter
from fractions import Fraction
from functools import lru_cache
from itertools import product
from math import comb, factorial, prod


def check(condition, message):
    if not condition:
        raise AssertionError(message)


def extension_count(edges, hidden):
    return prod(edges + 2 * step for step in range(hidden))


def vector_weight(hidden, subdivisions):
    """Number of extensions for ONE edge-increment vector of the indicated sum."""
    if hidden == 0:
        return int(subdivisions == 0)
    if not 1 <= subdivisions <= hidden:
        return 0
    rest = hidden - subdivisions
    numerator = subdivisions * factorial(2 * hidden - subdivisions - 1)
    denominator = 2**rest * factorial(rest)
    quotient, remainder = divmod(numerator, denominator)
    check(remainder == 0, "nonintegral vector weight")
    return quotient


@lru_cache(maxsize=None)
def stirling(n, k):
    """Unsigned Stirling number of the second kind."""
    if n == 0 or k == 0:
        return int(n == k)
    return stirling(n - 1, k - 1) + k * stirling(n - 1, k)


def moment_formula(edges, hidden, degrees):
    """E[product L_e**d_e]. Omitted edges have degree zero."""
    coefficients = [1]
    for degree in degrees:
        updated = [0] * (len(coefficients) + degree)
        for k in range(degree + 1):
            # Expand a power in rising factorials. Their initial values are k!.
            factor = (-1) ** (degree - k) * stirling(degree, k) * factorial(k)
            for index, coefficient in enumerate(coefficients):
                updated[index + k] += coefficient * factor
        coefficients = updated
    numerator = sum(
        coefficient * prod(edges + 2 * t + k for t in range(hidden))
        for k, coefficient in enumerate(coefficients)
    )
    return Fraction(numerator, extension_count(edges, hidden))


def insert_one(weights, hidden):
    """Independently count choices for the next label from every current vector."""
    updated = Counter()
    for increments, count in weights.items():
        for edge, extra in enumerate(increments):
            successor = list(increments)
            successor[edge] += 1
            updated[tuple(successor)] += count * (1 + extra)
        # Off the original paths, an insertion changes no observed path length.
        off_paths = 2 * hidden - sum(increments)
        if off_paths:
            updated[increments] += count * off_paths
    return updated


def check_insertion_recurrence():
    vectors = moments = 0
    for edges in (3, 5, 7):
        weights = {(0,) * edges: 1}
        for hidden in range(1, 7):
            weights = insert_one(weights, hidden - 1)
            total = extension_count(edges, hidden)
            check(sum(weights.values()) == total, "extension count")
            check(len(weights) == comb(edges + hidden, hidden) - 1, "vector support")
            for increments, count in weights.items():
                check(count == vector_weight(hidden, sum(increments)), "vector mass")
                vectors += 1
            for degrees in product(range(3), repeat=min(edges, 4)):
                numerator = sum(
                    count * prod((1 + x) ** d for x, d in zip(increments, degrees))
                    for increments, count in weights.items()
                )
                check(Fraction(numerator, total) == moment_formula(edges, hidden, degrees),
                      "mixed moment")
                moments += 1
    return vectors, moments


def insert_leaf(tree, leaf):
    """Enumerate all edges, including the stem above this subtree's root."""
    yield (tree, leaf)
    if isinstance(tree, tuple):
        left, right = tree
        for child in insert_leaf(left, leaf):
            yield (child, right)
        for child in insert_leaf(right, leaf):
            yield (left, child)


def clades(tree):
    """Each node represents its incoming edge, including the root's stem."""
    if isinstance(tree, int):
        return [1 << tree]
    left, right = map(clades, tree)
    return left + right + [left[-1] | right[-1]]


def minimum_losses(full_clades, positives):
    """One gain at the lowest clade containing all positive leaves.

    Maximal positive-free clades below it require one loss each.
    Children precede their parent in full_clades.
    """
    gain = next(group for group in full_clades if positives & ~group == 0)
    covered = losses = 0
    for group in reversed(full_clades):
        if group & ~gain == 0 and group & (positives | covered) == 0:
            losses += 1
            covered |= group
    return losses


def check_joint_fillings():
    # On ((0,1),2), the positives {0,2} need gain at the stem and loss at leaf 1.
    # {0,1} has one internal gain, {0} has a pendant gain, and the first
    # and last columns are repeats, to test perfect dependence.
    base = ((0, 1), 2)
    supports = (5, 3, 1, 5)
    events = ((7, 2), (3,), (1,), (7, 2))
    edge_names = clades(base)
    observed_losses = [minimum_losses(edge_names, s) for s in supports]
    trees = [base]
    weights = {(0,) * len(edge_names): 1}
    histogram_cells = trees_checked = column_moments = 0
    for hidden in range(1, 5):
        trees = [new for tree in trees for new in insert_leaf(tree, 2 + hidden)]
        actual = Counter()
        for tree in trees:
            groups = clades(tree)
            counts = tuple(sum(
                minimum_losses(groups, support | (fill << 3)) == best
                for fill in range(1 << hidden)
            ) for support, best in zip(supports, observed_losses))
            actual[counts] += 1
        weights = insert_one(weights, hidden - 1)
        predicted = Counter()
        for increments in weights:
            lengths = {edge: 1 + x for edge, x in zip(edge_names, increments)}
            counts = tuple(prod(lengths[edge] for edge in changes) for changes in events)
            predicted[counts] += vector_weight(hidden, sum(increments))
        check(actual == predicted, "joint filling law")
        for powers in product(range(3), repeat=len(events)):
            degrees = [sum(p for p, changes in zip(powers, events) if edge in changes)
                       for edge in edge_names]
            numerator = sum(multiplicity * prod(c**p for c, p in zip(counts, powers))
                            for counts, multiplicity in actual.items())
            check(Fraction(numerator, len(trees)) == moment_formula(len(edge_names), hidden, degrees),
                  "joint column moment")
            column_moments += 1
        histogram_cells += len(actual)
        trees_checked += len(trees)
    return histogram_cells, column_moments, trees_checked


if __name__ == "__main__":
    vectors, moments = check_insertion_recurrence()
    cells, column_moments, trees = check_joint_fillings()
    print(f"{vectors} edge-vector weights and {moments} mixed edge moments agree.")
    print(f"{cells} joint point masses and {column_moments} mixed column moments "
          f"agree with direct fillings on {trees} trees.")
```

Prepared by nathanannis-netizen with OpenAI Codex (gpt-6.3-astra).
