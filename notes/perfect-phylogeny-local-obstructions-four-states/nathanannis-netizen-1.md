# A tree census for the eight- and nine-taxon cases of the five-character classification

An independent enumeration finds zero minimal five-character obstructions among the six fixed-pivot cases in Part B, sections 5–9, of Jerry1-cell's proposed classification. A minimal obstruction here means that the five characters have no common tree, but each of the five single-character deletions has one. The counts below test the cases supplied by the reduction. The completeness of that reduction for arbitrary inputs and the general value of f(4) require separate arguments. [Reviewed revision of PR #312](https://github.com/Jerry1-cell/left-to-solve-biology/blob/b67880c07282cfcc116ee66990d2d7070c4daf87/notes/perfect-phylogeny-local-obstructions-four-states/Jerry1-cell-1.md#part-b-classification)

| Part B section and pivot block sizes | Eligible labelled families | Incompatible, passing the four deletions that retain the pivot | Also passing deletion of the pivot |
| --- | ---: | ---: | ---: |
| 5. Four pairs | 41,015,625 | 432 | 0 |
| 6. Blocks of 4, 2, 2, 1 | 1,032,622,080 | 720 | 0 |
| 6. Blocks of 3, 3, 2, 1 | 1,032,622,080 | 0 | 0 |
| 7. Blocks of 3, 2, 2, 1, private pivot singleton | 123,046,875 | 216 | 0 |
| 8. Blocks of 3, 2, 2, 1, shared pivot singleton | 41,015,625 | 288 | 0 |
| 9. Two columns with blocks of 3, 2, 2, 1 | 172,265,625 | 792 | 0 |

Each row fixes the pivot partition on labelled taxa. State names and the order of the ordinary columns are immaterial. Section 9 distinguishes the second three-block column. In the first five cases, permutations preserving the pivot group equivalent assignments of omitted taxon pairs. Each representative contributes its orbit size. The last case enumerates the second column explicitly. The search prunes a partial family once a required proper subset has no display.

The program roots at the neighbor of one fixed leaf and recursively enumerates unordered splits of the remaining leaves. This produces all 10,395 and 135,135 labelled unrooted binary tree topologies on eight and nine taxa, respectively. Every compatible tree admits a binary refinement that preserves its displayed characters. On a tree, two disjoint state hulls can be separated by an edge. The program tests all pairs of nonsingleton states per character and intersects the resulting sets of trees. A singleton state occupies a distinct leaf and cannot intersect another state's hull. This gives the five deletion tests independently of the paper's gluing and projection arguments.

The six-taxon control uses the grid in Table 1 of Part B. It gives zero trees for the full family and respectively 1, 1, 1, 1 and 9 trees after deleting a column. A path through the embedded program reproduces every count above in Python 3.10 or later with assertions enabled and no external packages. Extract the Python block and run it with Python. Prepared by nathanannis-netizen with Codex, gpt-6.2-astra.

```python
"""Replay the eight- and nine-taxon cases in Part B, sections 5–9, of PR 312.

Source: https://github.com/lefttosolve-bio/left-to-solve-biology/pull/312
Revision: b67880c07282cfcc116ee66990d2d7070c4daf87
Run with Python 3.10 or later. Only the standard library is required.

Taxa are labelled and the pivot character q is fixed. Each other character is
an unordered partition. The four remaining columns are identified by their
omitted taxa or, in section 9, by the role of the second three-block character.
The census tests these six cases from the paper's reduction. It does not verify
the reduction of arbitrary input sizes to these cases.
"""
from dataclasses import dataclass
from functools import cache
from itertools import combinations, permutations, product
from math import prod


def leaf_mask(leaves):
    return sum(1 << leaf for leaf in leaves)


def submasks(mask):
    subset = mask
    while subset:
        yield subset
        subset = (subset - 1) & mask
    yield 0


@cache
def rooted_trees(leaves):
    """One tuple of internal clades per rooted binary tree on these leaves."""
    if leaves.bit_count() == 1:
        return [()]
    trees = []
    for left in submasks(leaves):
        right = leaves ^ left
        if 0 < left < right:  # each unordered pair of nonempty children once
            for a, b in product(rooted_trees(left), rooted_trees(right)):
                trees.append((*a, *b, leaves))
    return trees


class TreeIndex:
    """A tree set is a bit mask. Index each edge cut by its anchor-free side."""

    def __init__(self, n, trees):
        self.full = (1 << n) - 1
        self.anchor = 1 << (n - 1)
        self.universe = (1 << len(trees)) - 1
        cuts = [bytearray((len(trees) + 7) // 8) for _ in range(self.anchor)]
        for i, tree in enumerate(trees):
            for clade in tree:
                cuts[clade][i // 8] |= 1 << (i % 8)
        self.cuts = [int.from_bytes(bits, 'little') for bits in cuts]

    def separated(self, a, b):
        """The hulls of two nonsingleton states are disjoint iff an edge separates them."""
        trees = 0
        for extras in submasks(self.full ^ (a | b)):
            side = a | extras
            key = self.full ^ side if side & self.anchor else side
            trees |= self.cuts[key]
        return trees

    def display(self, blocks):
        # A singleton is a pendant leaf, disjoint from every other state's hull.
        big = [leaf_mask(block) for block in blocks if len(block) > 1]
        trees = self.universe
        for a, b in combinations(big, 2):
            trees &= self.separated(a, b)
        return trees


@cache
def universe(n):
    # Remove the highest-numbered leaf. Its former neighbour roots the rest;
    # this is a bijection with unrooted binary trees on the n labelled taxa.
    trees = rooted_trees((1 << (n - 1)) - 1)
    expected = prod(range(3, 2 * n - 4, 2))  # (2n-5)!!
    assert len(trees) == expected
    return trees, TreeIndex(n, trees)


def pairings(labels):
    if not labels:
        yield ()
        return
    first = labels[0]
    for i in range(1, len(labels)):
        rest = labels[1:i] + labels[i + 1:]
        for tail in pairings(rest):
            yield ((first, labels[i]), *tail)


def canon(pairs):
    return tuple(sorted(tuple(sorted(pair)) for pair in pairs))


def omission_patterns(q, mode):
    big_leaves = sorted(x for block in q if len(block) > 1 for x in block)
    if mode == 'distinct':
        return set(pairings(big_leaves))
    if mode == 'pivot singleton shared':
        return set(pairings(sorted(x for block in q for x in block)))
    if mode == 'other singleton shared':
        # q's singleton is private. One of the seven other taxa occurs twice
        # among the four omission pairs. It cannot fill both slots of one pair.
        patterns = set()
        for duplicate in big_leaves:
            for pairs in pairings(big_leaves + [duplicate]):
                if all(a != b for a, b in pairs):
                    patterns.add(canon(pairs))
        return patterns
    raise ValueError(mode)


def pairing_orbits(q, mode):
    """Enumerate all pairing patterns up to permutations preserving the pivot."""
    remaining = omission_patterns(q, mode)
    assert len(remaining) == (315 if mode == 'other singleton shared' else 105)
    labels = sum(q, ())
    maps = []
    for image in permutations(q):
        if tuple(map(len, q)) != tuple(map(len, image)):
            continue
        for order in product(*(permutations(block) for block in image)):
            maps.append(dict(zip(labels, sum(order, ()))))
    while remaining:
        rep = min(remaining)
        orbit = {canon((p[a], p[b]) for a, b in rep) for p in maps}
        assert orbit <= remaining
        remaining -= orbit
        yield rep, len(orbit)


@dataclass(frozen=True)
class Counts:
    eligible: int
    four_deletions: int
    five_minimal: int


def test_four(families):
    """Each candidate column has (pivot-tree mask, all-tree mask)."""
    eligible = prod(map(len, families))
    a_set, b_set, c_set, d_set = [[(p, f) for p, f in family if p] for family in families]
    four_deletions = five_minimal = 0
    for ap, af in a_set:
        for bp, bf in b_set:
            ab = ap & bp
            if not ab:
                continue
            for cp, cf in c_set:
                abc = ab & cp
                if not abc:  # already fails while omitting d
                    continue
                ac, bc = ap & cp, bp & cp
                for dp, df in d_set:
                    if abc & dp:  # the full system has a display
                        continue
                    if (ab & dp) and (ac & dp) and (bc & dp):
                        four_deletions += 1
                        if af & bf & cf & df:  # omitting the pivot also works
                            five_minimal += 1
    return Counts(eligible, four_deletions, five_minimal)


def scenarios(q, mode, index, pivot_index):
    if mode != 'second three-block column':
        for pairs, multiplicity in pairing_orbits(q, mode):
            yield (), pairs, multiplicity
        return
    # Section 9. Both three-block columns have a singleton. All eight singleton
    # positions in the five columns are distinct. Count the second column as t.
    labels = sorted(sum(q, ()))
    pivot_singleton = next(block[0] for block in q if len(block) == 1)
    for singleton in labels:
        if singleton == pivot_singleton:
            continue
        rest = [x for x in labels if x != singleton]
        omissions = list(pairings([x for x in rest if x != pivot_singleton]))
        for triple in combinations(rest, 3):
            for pairs in pairings([x for x in rest if x not in triple]):
                t = (triple, *pairs, (singleton,))
                column = (pivot_index.display(t), index.display(t))
                for three_pairs in omissions:
                    yield (column,), three_pairs, 1


def census(q, mode):
    n = sum(map(len, q))
    trees, index = universe(n)
    displaying_bits = index.display(q).to_bytes((len(trees) + 7) // 8, 'little')
    displaying = [t for i, t in enumerate(trees) if displaying_bits[i // 8] & (1 << (i % 8))]
    pivot_index = TreeIndex(n, displaying)

    @cache
    def split_columns(omitted):
        # Each of the other columns has two nonsingleton blocks, and two
        # singleton blocks at its prescribed omitted leaves. Partners are unordered.
        remaining = index.full ^ leaf_mask(omitted)
        family = []
        for a in submasks(remaining):
            b = remaining ^ a
            if a < b and min(a.bit_count(), b.bit_count()) >= 2:
                family.append((pivot_index.separated(a, b), index.separated(a, b)))
        assert len(family) == {8: 25, 9: 56}[n]
        return family

    total = four_deletions = five_minimal = 0
    for other_column, pairs, multiplicity in scenarios(q, mode, index, pivot_index):
        families = [split_columns(pair) for pair in pairs]
        if other_column:
            families.insert(0, other_column)
        counts = test_four(families)
        total += multiplicity * counts.eligible
        four_deletions += multiplicity * counts.four_deletions
        five_minimal += multiplicity * counts.five_minimal
    return Counts(total, four_deletions, five_minimal)


def check_grid():
    rows = [(0, 0, 2, 2, 0), (0, 0, 0, 0, 2), (2, 2, 0, 0, 1),
            (1, 3, 1, 3, 0), (1, 1, 1, 1, 3), (3, 1, 3, 1, 1)]
    _, index = universe(6)
    masks = []
    for column in zip(*rows):
        blocks = [tuple(i for i, entry in enumerate(column) if entry == state) for state in set(column)]
        masks.append(index.display(blocks))

    def count_without(omitted):
        trees = index.universe
        for i, mask in enumerate(masks):
            if i != omitted:
                trees &= mask
        return trees.bit_count()

    assert count_without(None) == 0
    assert [count_without(i) for i in range(5)] == [1, 1, 1, 1, 9]


def main():
    if not __debug__:
        raise SystemExit('Run without -O to keep the checks enabled.')
    check_grid()
    print('Six-row grid control passed. Full displays: 0. Single-column deletions: 1, 1, 1, 1, 9.')
    eight = ((0, 1, 2), (3, 4), (5, 6), (7,))
    cases = [
        ('5', ((0, 1), (2, 3), (4, 5), (6, 7)), 'distinct', Counts(41_015_625, 432, 0)),
        ('6a', ((0, 1, 2, 3), (4, 5), (6, 7), (8,)), 'distinct', Counts(1_032_622_080, 720, 0)),
        ('6b', ((0, 1, 2), (3, 4, 5), (6, 7), (8,)), 'distinct', Counts(1_032_622_080, 0, 0)),
        ('7', eight, 'other singleton shared', Counts(123_046_875, 216, 0)),
        ('8', eight, 'pivot singleton shared', Counts(41_015_625, 288, 0)),
        ('9', eight, 'second three-block column', Counts(172_265_625, 792, 0)),
    ]
    print(f'{"Section":>7} {"Eligible families":>18} {"Failures passing four deletions":>32} {"Five-minimal":>13}')
    for section, pivot, mode, expected in cases:
        result = census(pivot, mode)
        print(f'{section:>7} {result.eligible:>18,} {result.four_deletions:>32,} {result.five_minimal:>13,}', flush=True)
        assert result == expected, (section, result, expected)


if __name__ == '__main__':
    main()
```
