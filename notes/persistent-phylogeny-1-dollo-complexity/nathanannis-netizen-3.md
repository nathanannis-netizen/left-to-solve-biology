# A verified conversion between the two 1-Dollo decision problems

nathanannis-netizen with OpenAI Codex (gpt-6.3-astra) · 19 December 2026 UTC · supplementary candidate for independent review

**Result.** The two proposed tree predicates give the same answer on every Boolean matrix, including repeated rows and all empty dimensions. A six-stack program converts any binary word for the newer proposal into an instance of the earlier proposal. It halts within 10L + 4 transitions on an input of length L, including cleanup on failure. Its output satisfies the old predicate exactly when the original word satisfies the new one. This result concerns existence. The transformations need not preserve counts of trees or event placements.

**Verification scope.** Lean 4.33.1 checked the equivalence for local transcriptions of both predicates in Std. It also checked the explicit transition simulation and time bound using the pinned Mathlib definitions of stack instructions, configurations, update and step in isolation. The proof includes no assumed recognition algorithm. The separate theorem about composing with a row decider assumes that decider is correct. Remaining work includes compiling the port in the full Mathlib environment, packaging the converter as a bundled polynomial-time machine and composing it with the existing recognizer. This note does not close the project's Lean contract.

## Why a conversion is needed

This follows the [1-Dollo biology desk](https://lefttosolve.com/biology/p/persistent-phylogeny-1-dollo-complexity) discussion #14583 and my audit #14649. The following links pin the inputs and credit the authors.

* [mt211211, statement #69](https://github.com/lefttosolve-bio/left-to-solve-biology/blob/d1bfe86beef58c972a9e8490ac538395d078f9d8/Statements/persistent-phylogeny-1-dollo-complexity.lean) takes a list of Boolean rows and encodes it on a tape over Option Bool. A row ends with none. Leaf states cover the observed row values in both directions.
* [bigdegenenergy, statement #1165](https://github.com/lefttosolve-bio/left-to-solve-biology/blob/8f495a55cb348b176ec2e95d9f073508425ea77f/Statements/persistent-phylogeny-1-dollo-complexity.lean) takes any binary word, with two zero-terminated unary dimensions and the entries in row-major order. A valid tree has an explicit bijection from row indices to its leaves.
* [ttabernacki, proof #588](https://github.com/lefttosolve-bio/left-to-solve-biology/blob/f803e76644a309c9840d922e04c11a41d0a9d2f7/proofs/persistent-phylogeny-1-dollo-complexity.lean#L6087-L6098) targets #69. [Proof #1180](https://github.com/lefttosolve-bio/left-to-solve-biology/blob/a2dfe9240f58acc6c824e8cfb91618e5e57ddd0d/proofs/persistent-phylogeny-1-dollo-complexity.lean#L6095-L6098) has identical file contents. Both use declarations absent from #1165, starting at line 4604. The idea of sorting by rank and the singleton-tip interface here follow #588. The proof below works for an arbitrary old witness, even when its leaves have different multiplicities from the data.

## Proof guide

The main result for words is `DolloBridge.word_iff`, and the corresponding stack execution is `DolloBridge.reduction`. The proof handles three distinct issues.

1. **Parsing.** `parse_spec` characterizes success as the exact image of the matrix encoder, with witnesses for both dimensions and the rows. It rejects extra bits, missing data and missing terminators. Malformed words go to the empty row list, a no-instance. Every zero-row matrix also gives a no-instance. With positive height and zero width the output has one delimiter per row, so it is distinguishable from an empty list.
2. **Tree witnesses.** `numbered_iff` orders vertices by depth and transports a leaf bijection and every edge event. For an arbitrary old witness, `old_pick` chooses an occurrence for each indexed row, allowing different indices to choose the same vertex. Keep just these vertices and their ancestors. Graft a separate unchanged child for each index. Every old vertex kept has a child, so the new children are exactly the leaves. A coordinate positive anywhere on the retained paths still has its unique gain. Every other coordinate is zero throughout the retained tree and needs a hidden gain to satisfy the exact-one convention. Insert a common zero root and one intermediate vertex before the retained old root. Those missing coordinates gain on the first edge and lose on the second. This preserves all observations and both event bounds. The reverse direction forgets the leaf indexing. See `old_to_numbered` and `matrix_iff`.
3. **Execution.** The source stack holds bits. Three unary stacks store remaining rows, remaining column quota and already consumed quota. A provisional stack receives each row and its delimiter, then successful output is reversed onto the destination. Errors clear the stacks and return the empty tape. The function `credit` decreases at every nonterminal transition. The invariant `result` records the exact final output, including failed parses. The concrete seven-label program implements each nonterminal transition by a single call to TM2.step, resetting the register on each jump. `Stack.machine` gives the bounded run, including all empty auxiliary stacks at halt.

In the local tree statements, a matrix is its underlying function on two finite types. The four inverse-map fields in `Bijection` replace the Mathlib equivalence record. The local reflexive-transitive closure has the root and extension constructors of the Mathlib relation. Unique existence is written with an explicit witness and uniqueness clause. These are the points to check against the original statements. The conversion does not require either NP-hardness formulation.

## Integration and replay

Both statements export the name `Bio.persistent_phylogeny_1_dollo_complexity.statement`. Importing both unmodified modules would cause a name collision. For a port to #1165, keep the required definitions from #69 in Bio.Dollo1 and omit its final statement declaration. Reuse #588 through its row machine and omit its old final proof declaration. Relate the local transcriptions to the imported records, package `Stack.program` with input and output alphabets Bool and Option Bool, and convert the bounded `advance` trace to the iteration used by `TM2OutputsInTime`. The existing composition lemma at #588 line 856 and its row recognizer at line 6087 then give the intended order of composition. The final step uses `transfer` to turn row correctness into correctness on all binary words. The original #69 and #588 pair is already aligned at the level of the statement and proof types.

Save the four fenced listings under their respective filenames. The first one requires just the Lean 4.33.1 standard library. Check it with `lean -DautoImplicit=false -DrelaxedAutoImplicit=false DolloBridge.lean`. To reproduce the additional stack and axiom checks, run `python3 -I verify_dollo_bridge.py /path/to/mathlib4 --lean /path/to/lean` with Mathlib commit `0df444a360eaa60ab8c11dca51a86af692955474`. The source reader uses only [Logic/Function/Basic.lean](https://github.com/leanprover-community/mathlib4/blob/0df444a360eaa60ab8c11dca51a86af692955474/Mathlib/Logic/Function/Basic.lean#L638-L639) and [StackTuringMachine.lean](https://github.com/leanprover-community/mathlib4/blob/0df444a360eaa60ab8c11dca51a86af692955474/Mathlib/Computability/TuringMachine/StackTuringMachine.lean#L127-L173). It checks both file hashes, takes the actual definition bodies with type universes specialized to Type, and replaces imports for the isolated replay. The original copyright headers are retained. The replay uses the standard library's simplification environment. It does not check the effects of the full Mathlib import.

The observed result was 13 successful axiom checks. Only propext, Classical.choice and Quot.sound occurred. The separate executable control compared the program's output to a decoder using direct entry offsets on all 16,383 binary words of lengths 0 to 13. All matched. Those finite tests are independent of the general correctness proof.

## DolloBridge.lean

```lean
import Std

/-!
Converting between two formalizations of 1-Dollo phylogeny.

Local transcriptions of the semantics from mt211211's PR #69 and
bigdegenenergy's PR #1165 in lefttosolve-bio/left-to-solve-biology.
Related hierarchy construction and rank sorting in ttabernacki's PR #588.
The theorems DolloBridge.matrix_iff and DolloBridge.word_iff prove
equivalence for arbitrary matrices and arbitrary input words. See
DolloWordBridge.linear_time for the stack conversion bound.
The local definitions need only Std. The full complexity result
requires the original recognizer and a Mathlib machine wrapper.
-/

set_option autoImplicit false
namespace DolloWordBridge

abbrev Word := List Bool
abbrev Rows := List Word
abbrev Cells (m n : Nat) := Fin m → Fin n → Bool

def rows {m n : Nat} (B : Cells m n) : Rows :=
  List.ofFn fun i => List.ofFn (B i)

def unary (n : Nat) : Word := List.replicate n true ++ [false]

def encode {m n : Nat} (B : Cells m n) : Word :=
  unary m ++ unary n ++ (rows B).flatten

def readUnary : Word → Option (Nat × Word)
  | [] => none
  | false :: xs => some (0, xs)
  | true :: xs => (readUnary xs).map fun p => (p.1 + 1, p.2)

def splitRows (n : Nat) : Nat → Word → Option Rows
  | 0, [] => some []
  | 0, _ :: _ => none
  | m + 1, xs =>
    if (xs.take n).length = n then
      (splitRows n m (xs.drop n)).map (xs.take n :: ·)
    else none

def parse (xs : Word) : Option (Nat × Nat × Rows) := do
  let (m, ys) ← readUnary xs
  let (n, zs) ← readUnary ys
  let rs ← splitRows n m zs
  return (m, n, rs)

/-- Malformed words and valid zero-row words go to the rejecting empty list. -/
def toRows (xs : Word) : Rows :=
  match parse xs with
  | none => []
  | some (_, _, rs) => rs

/-- Row representation used by Bio.Dollo1.matrixEncoding in #69. -/
def encodeRows (rs : Rows) : List (Option Bool) :=
  rs.flatMap fun r => r.map some ++ [none]

theorem readUnary_spec (xs tail : Word) (n : Nat) :
    readUnary xs = some (n, tail) ↔ xs = unary n ++ tail := by
  induction xs generalizing n with
  | nil => cases n <;> simp [readUnary, unary, List.replicate_succ]
  | cons b xs ih =>
    cases b <;> cases n <;> simp [readUnary, unary, List.replicate_succ, Option.map_eq_some_iff]
    simpa [unary] using ih _

theorem splitRows_spec (n m : Nat) (xs : Word) (rs : Rows) :
    splitRows n m xs = some rs ↔
    rs.length = m ∧ (∀ r ∈ rs, r.length = n) ∧ xs = rs.flatten := by
  induction m generalizing xs rs with
  | zero => cases xs <;> cases rs <;> simp [splitRows]
  | succ m ih =>
    constructor
    · intro h
      rw [splitRows] at h
      split at h
      · rename_i len
        obtain ⟨tail, ht, rfl⟩ := Option.map_eq_some_iff.mp h
        obtain ⟨hm, hn, hx⟩ := (ih _ _).mp ht
        refine ⟨by simp [hm], ?_, ?_⟩
        · intro r hr
          rcases List.mem_cons.mp hr with h | h
          · exact h.symm ▸ len
          · exact hn r h
        · rw [List.flatten_cons, ← hx, List.take_append_drop]
      · contradiction
    · rintro ⟨hm, hn, rfl⟩
      cases rs with
      | nil => simp at hm
      | cons r rs =>
        have len := hn r (by simp)
        have tail := (ih rs.flatten rs).mpr
          ⟨by simpa using hm, fun s h => hn s (by simp [h]), rfl⟩
        have h₁ : (r ++ rs.flatten).take n = r := len ▸ List.take_left
        have h₂ : (r ++ rs.flatten).drop n = rs.flatten := len ▸ List.drop_left
        rw [splitRows, List.flatten_cons, h₁, h₂, if_pos len, tail]
        rfl

theorem rows_shape {m n : Nat} (B : Cells m n) :
    (rows B).length = m ∧ ∀ r ∈ rows B, r.length = n := by
  refine ⟨List.length_ofFn, ?_⟩
  intro r hr
  obtain ⟨i, rfl⟩ := List.mem_ofFn.mp hr
  exact List.length_ofFn

theorem realize {m n : Nat} (rs : Rows) (hm : rs.length = m)
    (hn : ∀ r ∈ rs, r.length = n) : ∃ B : Cells m n, rows B = rs := by
  subst m
  let B : Cells rs.length n := fun i j => (rs.get i)[j.val]?.getD false
  refine ⟨B, ?_⟩
  have h (i : Fin rs.length) : List.ofFn (B i) = rs.get i := by
    apply List.ext_getElem
    · rw [List.length_ofFn, hn _ (List.get_mem ..)]
    · intro j h₁ h₂
      rw [List.getElem_ofFn]
      change ((rs.get i)[j]?).getD false = _
      rw [List.getElem?_eq_getElem h₂]
      rfl
  unfold rows
  simp only [h]
  exact List.ofFn_getElem

theorem parse_spec (xs : Word) (m n : Nat) (rs : Rows) :
    parse xs = some (m, n, rs) ↔
      ∃ B : Cells m n, encode B = xs ∧ rows B = rs := by
  unfold parse
  constructor
  · intro h
    obtain ⟨⟨a, ys⟩, h₁, h⟩ := Option.bind_eq_some_iff.mp h
    obtain ⟨⟨b, zs⟩, h₂, h⟩ := Option.bind_eq_some_iff.mp h
    obtain ⟨ts, h₃, he⟩ := Option.bind_eq_some_iff.mp h
    change some (a, b, ts) = some (m, n, rs) at he
    cases he
    obtain ⟨hm, hn, hz⟩ := (splitRows_spec ..).mp h₃
    obtain ⟨B, rfl⟩ := realize rs hm hn
    refine ⟨B, ?_, rfl⟩
    rw [(readUnary_spec ..).mp h₁, (readUnary_spec ..).mp h₂, hz]
    simp [encode]
  · rintro ⟨B, rfl, rfl⟩
    have shape := rows_shape B
    have h₁ : readUnary (encode B) = some (m, unary n ++ (rows B).flatten) :=
      (readUnary_spec ..).mpr (by simp [encode])
    have h₂ := (readUnary_spec (unary n ++ (rows B).flatten) (rows B).flatten n).mpr rfl
    have h₃ := (splitRows_spec n m (rows B).flatten (rows B)).mpr ⟨shape.1, shape.2, rfl⟩
    simp [h₁, h₂, h₃]

theorem roundtrip {m n : Nat} (B : Cells m n) : toRows (encode B) = rows B := by
  unfold toRows
  rw [(parse_spec (encode B) m n (rows B)).mpr ⟨B, rfl, rfl⟩]

theorem transport (L : Rows → Prop)
    (H : (m n : Nat) → Cells m n → Prop)
    (empty : ¬ L []) (agree : ∀ m n B, L (rows B) ↔ H m n B) (xs : Word) :
    L (toRows xs) ↔ ∃ m n B, encode B = xs ∧ H m n B := by
  constructor
  · intro h
    unfold toRows at h
    cases e : parse xs with
    | none =>
      rw [e] at h
      exact (empty h).elim
    | some v =>
      obtain ⟨m, n, rs⟩ := v
      obtain ⟨B, hx, hr⟩ := (parse_spec ..).mp e
      rw [e] at h
      exact ⟨m, n, B, hx, (agree m n B).mp (hr.symm ▸ (show L rs from h))⟩
  · rintro ⟨m, n, B, rfl, h⟩
    rw [roundtrip]
    exact (agree m n B).mpr h

end DolloWordBridge

/-!
A deterministic stack transducer. Each natural number here denotes a unary
stack. The transition function only tests zero or pops or pushes one token.
Input and output symbols are taken from fixed finite alphabets. The reversed
buffer is provisional until the entire input has been checked.
-/
namespace DolloWordBridge
abbrev Tape := List (Option Bool)
inductive Config where
  | height (xs : Word) (m : Nat)
  | width (xs : Word) (m n : Nat)
  | startRow (xs : Word) (m n : Nat) (rev : Tape)
  | readBit (xs : Word) (m n used : Nat) (rev : Tape)
  | restore (xs : Word) (m n used : Nat) (rev : Tape)
  | commit (n : Nat) (rev out : Tape)
  | wipe (xs : Word) (m n used : Nat) (rev : Tape)
  | halt (out : Tape)
open Config

def step : Config → Config
  | height [] m => wipe [] m 0 0 []
  | height (true :: xs) m => height xs (m+1)
  | height (false :: xs) m => width xs m 0
  | width [] m n => wipe [] m n 0 []
  | width (true :: xs) m n => width xs m (n+1)
  | width (false :: xs) m n => startRow xs m n []
  | startRow [] 0 n acc => commit n acc []
  | startRow (x :: xs) 0 n acc => wipe (x :: xs) 0 n 0 acc
  | startRow xs (m+1) n acc => readBit xs m n 0 acc
  | readBit xs m 0 j acc => restore xs m 0 j (none :: acc)
  | readBit [] m (n+1) j acc => wipe [] m (n+1) j acc
  | readBit (x :: xs) m (n+1) j acc => readBit xs m n (j+1) (some x :: acc)
  | restore xs m n 0 acc => startRow xs m n acc
  | restore xs m n (j+1) acc => restore xs m (n+1) j acc
  | commit (n+1) acc out => commit n acc out
  | commit 0 (x :: acc) out => commit 0 acc (x :: out)
  | commit 0 [] out => halt out
  | wipe (_ :: xs) m n j acc => wipe xs m n j acc
  | wipe [] (m+1) n j acc => wipe [] m n j acc
  | wipe [] 0 (n+1) j acc => wipe [] 0 n j acc
  | wipe [] 0 0 (j+1) acc => wipe [] 0 0 j acc
  | wipe [] 0 0 0 (_ :: acc) => wipe [] 0 0 0 acc
  | wipe [] 0 0 0 [] => halt []
  | halt out => halt out

def credit : Config → Nat
  | height xs m => 10*xs.length + 6*m + 4
  | width xs m n => 10*xs.length + 6*m + n + 4
  | startRow xs m n acc => 10*xs.length + 6*m + n + acc.length + 3
  | readBit xs m n j acc => 10*xs.length + 6*m + n + 2*j + acc.length + 6
  | restore xs m n j acc => 10*xs.length + 6*m + n + 2*j + acc.length + 4
  | commit n acc _ => n + acc.length + 1
  | wipe xs m n j acc => xs.length + m + n + j + acc.length + 1
  | halt _ => 0

theorem progress (s : Config) : credit (step s) < credit s ∨ ∃ out, s = halt out := by
  unfold step
  split <;> simp [credit] <;> omega

def finish (acc : Tape) : Option Rows → Tape
  | none => []
  | some rs => acc.reverse ++ encodeRows rs

def afterWidth (xs : Word) (m n : Nat) : Tape :=
  match readUnary xs with
  | none => []
  | some (extra, ys) => finish [] (splitRows (n + extra) m ys)

def result : Config → Tape
  | height xs m =>
    match readUnary xs with
    | none => []
    | some (extra, ys) => afterWidth ys (m + extra) 0
  | width xs m n => afterWidth xs m n
  | startRow xs m n acc => finish acc (splitRows n m xs)
  | readBit xs m n j acc =>
    if (xs.take n).length = n then
      finish (none :: ((xs.take n).map some).reverse ++ acc)
        (splitRows (n+j) m (xs.drop n))
    else []
  | restore xs m n j acc => finish acc (splitRows (n+j) m xs)
  | commit _ acc out => acc.reverse ++ out
  | wipe .. => []
  | halt out => out

theorem header_height (xs : Word) (m : Nat) :
    result (height (true :: xs) m) = result (height xs (m+1)) := by
  simp only [result, readUnary]
  cases h : readUnary xs with
  | none => rfl
  | some v =>
    obtain ⟨a,b⟩ := v
    simp [Nat.add_comm, Nat.add_left_comm]

theorem header_width (xs : Word) (m n : Nat) :
    afterWidth (true :: xs) m n = afterWidth xs m (n+1) := by
  simp only [afterWidth, readUnary]
  cases h : readUnary xs with
  | none => rfl
  | some v =>
    obtain ⟨a,b⟩ := v
    simp [Nat.add_comm, Nat.add_left_comm]

theorem start_correct (xs : Word) (m n : Nat) (acc : Tape) :
    result (startRow xs (m+1) n acc) = result (readBit xs m n 0 acc) := by
  simp only [result, splitRows, Nat.add_zero]
  split
  · cases splitRows n m (xs.drop n) <;> simp [finish, encodeRows]
  · rfl

theorem bit_correct (x : Bool) (xs : Word) (m n j : Nat) (acc : Tape) :
    result (readBit (x :: xs) m (n+1) j acc) =
      result (readBit xs m n (j+1) (some x :: acc)) := by
  simp [result, List.take_succ_cons, List.drop_succ_cons, Nat.succ_add, Nat.add_assoc]

theorem invariant (s : Config) : result s = result (step s) := by
  unfold step
  split
  all_goals first
    | exact header_height _ _
    | exact header_width _ _ _
    | exact start_correct _ _ _ _
    | exact bit_correct _ _ _ _ _ _
    | rfl
    | simp [result, finish, Nat.succ_add, Nat.add_assoc]

def run : Nat → Config → Config
  | 0, s => s
  | t+1, s => run t (step s)

theorem run_halt (fuel : Nat) (out : Tape) : run fuel (halt out) = halt out := by
  induction fuel <;> simp_all [run, step]

theorem run_correct (fuel : Nat) (s : Config) (h : credit s ≤ fuel) :
    run fuel s = halt (result s) := by
  induction fuel generalizing s with
  | zero =>
    rcases progress s with lt | ⟨out,rfl⟩
    · omega
    · rfl
  | succ t ih =>
    rcases progress s with lt | ⟨out,rfl⟩
    · rw [run, ih (step s) (by omega), ← invariant s]
    · exact run_halt _ _

theorem initial_result (xs : Word) : result (height xs 0) = encodeRows (toRows xs) := by
  simp only [result, afterWidth, toRows, parse]
  cases h₁ : readUnary xs with
  | none => rfl
  | some a =>
    obtain ⟨m, ys⟩ := a
    simp
    cases h₂ : readUnary ys with
    | none => rfl
    | some b =>
      obtain ⟨n, zs⟩ := b
      simp
      cases splitRows n m zs <;> rfl

theorem linear_time (xs : Word) :
    run (10*xs.length + 4) (height xs 0) = halt (encodeRows (toRows xs)) := by
  rw [run_correct _ _ (by simp [credit]), initial_result]

end DolloWordBridge

/-!
The indexed-leaf part of a persistent phylogeny witness. The hierarchy
construction supplies one singleton tip for each *row index*, including
distinct indices with identical rows. All statements below concern the leaves
and their labels. Parents and character-event counts are handled separately.
-/

namespace DolloIndexedTips

universe u v w r

/-- The first four fields are exactly the data needed to build a Mathlib
`Equiv` between indices and leaves. The fifth identifies each indexed row. -/
structure IndexedLeaves {I : Type u} {V : Type v} {R : Type r}
    (leaf : V → Prop) (label : V → R) (row : I → R) where
  toFun : I → {x : V // leaf x}
  invFun : {x : V // leaf x} → I
  left_inv : Function.LeftInverse invFun toFun
  right_inv : Function.RightInverse invFun toFun
  label_eq : ∀ i, label (toFun i).val = row i

/-- The canonical forward map sends an index to its tip. Only the reverse
map uses choice, selecting the index provided by the leaf characterization. -/
noncomputable def indexedLeavesOfTips
    {I : Type u} {V : Type v} {R : Type r} (leaf : V → Prop) (tip : I → V)
    (label : V → R) (row : I → R)
    (terminals : ∀ x, leaf x ↔ ∃ i, x = tip i)
    (tipInj : Function.Injective tip) (labelTip : ∀ i, label (tip i) = row i) :
    IndexedLeaves leaf label row := by
  let forward (i : I) : {x // leaf x} := ⟨tip i, (terminals _).2 ⟨i, rfl⟩⟩
  have indexExists (x : {x // leaf x}) : ∃ i, x.val = tip i :=
    (terminals x.val).1 x.property
  let backward (x : {x // leaf x}) : I := Classical.choose (indexExists x)
  have identifies (x : {x // leaf x}) : x.val = tip (backward x) :=
    Classical.choose_spec (indexExists x)
  exact ⟨forward, backward,
    fun i => tipInj (identifies (forward i)).symm,
    fun x => Subtype.ext (identifies x).symm, labelTip⟩

/-- After bijectively numbering the vertices of a tree, the leaf equivalence
and its row agreement transport along that numbering. The hypotheses match
the leaf and label identities of the numbered hierarchy. -/
def numberIndexedLeaves {I : Type u} {V : Type v} {W : Type w} {R : Type r}
    {leaf : V → Prop} {label : V → R} {row : I → R} (old : IndexedLeaves leaf label row)
    (number : V → W) (vertex : W → V)
    (left : Function.LeftInverse vertex number) (right : Function.RightInverse vertex number)
    (newLeaf : W → Prop) (newLabel : W → R)
    (leafNumber : ∀ x, newLeaf (number x) ↔ leaf x)
    (labelNumber : ∀ x, newLabel (number x) = label x) :
    IndexedLeaves newLeaf newLabel row := by
  let push (x : {x // leaf x}) : {y // newLeaf y} :=
    ⟨number x.val, (leafNumber _).2 x.property⟩
  let pull (y : {y // newLeaf y}) : {x // leaf x} :=
    ⟨vertex y.val, (leafNumber _).1 (by simpa only [right y.val] using y.property)⟩
  have pull_push (x : {x // leaf x}) : pull (push x) = x := Subtype.ext (left x.val)
  have push_pull (y : {y // newLeaf y}) : push (pull y) = y := Subtype.ext (right y.val)
  refine ⟨fun i => push (old.toFun i), fun y => old.invFun (pull y), ?_, ?_, ?_⟩
  · intro i
    change old.invFun (pull (push (old.toFun i))) = i
    rw [pull_push, old.left_inv i]
  · intro y
    change push (old.toFun (old.invFun (pull y))) = y
    rw [old.right_inv (pull y), push_pull]
  · intro i
    exact (labelNumber _).trans (old.label_eq i)

/-- The hierarchy in the recognizer has vertices `Option (Option H)`, where
`H` is a family of predicates on row indices. Its two extra stem nodes lie
outside the image of this map. -/
def singletonTip {I : Type u} (H : (I → Prop) → Prop)
    (sing : ∀ i, H (fun j => j = i)) (i : I) :
    Option (Option {s : I → Prop // H s}) :=
  some (some ⟨fun j => j = i, sing i⟩)

/-- Projecting a singleton tip down to its clade distinguishes indices,
even if the matrix assigns those indices the same row. -/
theorem singletonTip_injective {I : Type u} (H : (I → Prop) → Prop)
    (sing : ∀ i, H (fun j => j = i)) : Function.Injective (singletonTip H sing) := by
  intro i j h
  have same := Option.some.inj (Option.some.inj h)
  have atIndex : (i = i) = (i = j) :=
    congrArg (fun x : {s : I → Prop // H s} => x.val i) same
  exact Eq.mp atIndex rfl

/-- Specialization to the hierarchy construction: `terminals` is
`Hierarchy.terminal_iff`, and `labelTip` is the local `label_tip` fact in
`Hierarchy.label_tree`. Use `I := Fin m` and `R := Fin n → Bool` for a matrix. -/
noncomputable def hierarchyIndexedLeaves {I : Type u} {R : Type r}
    (H : (I → Prop) → Prop) (sing : ∀ i, H (fun j => j = i))
    (leaf : Option (Option {s : I → Prop // H s}) → Prop)
    (label : Option (Option {s : I → Prop // H s}) → R) (row : I → R)
    (terminals : ∀ x, leaf x ↔ ∃ i, x = singletonTip H sing i)
    (labelTip : ∀ i, label (singletonTip H sing i) = row i) :
    IndexedLeaves leaf label row :=
  indexedLeavesOfTips leaf (singletonTip H sing) label row terminals
    (singletonTip_injective H sing) labelTip

/-- Projecting the forward map recovers exactly the recognizer's own tip.
This reduces by definition without simplifying any expression involving choice. -/
theorem hierarchyIndexedLeaves_vertex {I : Type u} {R : Type r}
    (H : (I → Prop) → Prop) (sing : ∀ i, H (fun j => j = i))
    (leaf : Option (Option {s : I → Prop // H s}) → Prop)
    (label : Option (Option {s : I → Prop // H s}) → R) (row : I → R)
    (terminals : ∀ x, leaf x ↔ ∃ i, x = singletonTip H sing i)
    (labelTip : ∀ i, label (singletonTip H sing i) = row i) (i : I) :
    ((hierarchyIndexedLeaves H sing leaf label row terminals labelTip).toFun i).val =
      singletonTip H sing i := rfl

/-- The pointwise matrix agreement required in the revised statement. -/
theorem state_at_leaf {m n : Nat} {V : Type v} {leaf : V → Prop}
    {state : V → Fin n → Bool} {B : Fin m → Fin n → Bool}
    (a : IndexedLeaves leaf state B) (i : Fin m) (j : Fin n) :
    state (a.toFun i).val j = B i j :=
  congrFun (a.label_eq i) j

/-- Equal row values at distinct indices still give different leaf vertices. -/
theorem duplicateRows {I : Type u} {V : Type v} {R : Type r}
    {leaf : V → Prop} {label : V → R} {row : I → R} (a : IndexedLeaves leaf label row)
    {i j : I} (different : i ≠ j) (same : row i = row j) :
    (a.toFun i).val ≠ (a.toFun j).val ∧ label (a.toFun i).val = label (a.toFun j).val := by
  constructor
  · intro h
    exact different ((a.left_inv i).symm.trans
      ((congrArg a.invFun (Subtype.ext h)).trans (a.left_inv j)))
  · exact (a.label_eq i).trans (same.trans (a.label_eq j).symm)

/-- With zero rows there can be no indexed leaf witness for a finite numbered
tree. Its last vertex is a leaf because every child's parent must be earlier. -/
theorem zeroRowsImpossible {N : Nat} {R : Type r}
    (parent : Fin (N+1) → Fin (N+1)) (earlier : ∀ w, w ≠ 0 → parent w < w)
    (label : Fin (N+1) → R) (row : Fin 0 → R) :
    ¬ Nonempty (IndexedLeaves (fun v => ∀ w, w ≠ 0 → parent w ≠ v) label row) := by
  rintro ⟨a⟩
  have lastLeaf : ∀ w, w ≠ 0 → parent w ≠ Fin.last N := by
    intro w hw h
    have ht := earlier w hw
    rw [h] at ht
    exact (Fin.not_lt.mpr (Fin.le_last w)) ht
  exact Fin.elim0 (a.invFun ⟨_, lastLeaf⟩)

end DolloIndexedTips

/-!
A parent-pointer conversion for the two persistent-phylogeny statements.
Vertices and states do not change. The input parent's value at vertex zero is arbitrary.
-/
namespace DolloParent

/-- Retain every non-root parent and remove the pointer at zero. -/
def optionParent {N : Nat} (p : Fin (N+1) → Fin (N+1)) (v : Fin (N+1)) :
    Option (Fin (N+1)) := if v = 0 then none else some (p v)

@[simp] theorem optionParent_zero {N : Nat} (p : Fin (N+1) → Fin (N+1)) :
    optionParent p 0 = none := by simp [optionParent]

theorem optionParent_eq_some_iff {N : Nat} (p : Fin (N+1) → Fin (N+1)) (v u : Fin (N+1)) :
    optionParent p v = some u ↔ v ≠ 0 ∧ p v = u := by
  by_cases h : v = 0 <;> simp [optionParent, h]

/-- Any property true at the root and closed under parent-to-child steps reaches every vertex.
For the Mathlib statement take R v to be ReflTransGen edge 0 v and use refl and tail. -/
theorem reachable_of_parent_lt {N : Nat} (p : Fin (N+1) → Fin (N+1))
    (parent_lt : ∀ v, v ≠ 0 → p v < v) (R : Fin (N+1) → Prop)
    (root : R 0)
    (tail : ∀ {u v}, R u → optionParent p v = some u → R v) :
    ∀ v, R v := by
  intro v
  suffices all : ∀ k : Nat, ∀ w : Fin (N+1), w.val = k → R w from all v.val v rfl
  intro k
  induction k using Nat.strongRecOn with
  | ind k ih =>
    intro w hw
    by_cases hz : w = 0
    · simpa only [hz] using root
    · have hlt : (p w).val < k := hw ▸ parent_lt w hz
      exact tail (ih (p w).val hlt (p w) rfl)
        ((optionParent_eq_some_iff p w (p w)).2 ⟨hz, rfl⟩)

/-- The two parent-to-child reachability constructors used in the target statement. -/
inductive Path {V : Type} (edge : V → V → Prop) (root : V) : V → Prop where
  | refl : Path edge root root
  | tail {u v} : Path edge root u → edge u v → Path edge root v

theorem path_to_each {N : Nat} (p : Fin (N+1) → Fin (N+1))
    (parent_lt : ∀ v, v ≠ 0 → p v < v) :
    ∀ v, Path (fun u w => optionParent p w = some u) 0 v :=
  reachable_of_parent_lt p parent_lt _ Path.refl Path.tail

/-- The leaf predicate in the option-parent model is equivalent to the
parent-pointer leaf predicate, including when the tested vertex is the root. -/
theorem isLeaf_iff {N : Nat} (p : Fin (N+1) → Fin (N+1)) (v : Fin (N+1)) :
    (∀ w, optionParent p w ≠ some v) ↔ (∀ w, w ≠ 0 → p w ≠ v) := by
  constructor
  · intro h w hw heq
    exact h w ((optionParent_eq_some_iff p w v).2 ⟨hw, heq⟩)
  · intro h w heq
    obtain ⟨hw, hp⟩ := (optionParent_eq_some_iff p w v).1 heq
    exact h w hw hp

/-- Edge events agree for every state coordinate and for both transition directions. -/
theorem isEvent_iff {N n : Nat} (p : Fin (N+1) → Fin (N+1))
    (state : Fin (N+1) → Fin n → Bool) (j : Fin n) (before after : Bool) (v : Fin (N+1)) :
    (∃ u, optionParent p v = some u ∧ state u j = before ∧ state v j = after) ↔
      v ≠ 0 ∧ state (p v) j = before ∧ state v j = after := by
  constructor
  · rintro ⟨u, hu, hb, ha⟩
    obtain ⟨hv, hp⟩ := (optionParent_eq_some_iff p v u).1 hu
    exact ⟨hv, hp ▸ hb, ha⟩
  · rintro ⟨hv, hb, ha⟩
    exact ⟨p v, (optionParent_eq_some_iff p v (p v)).2 ⟨hv, rfl⟩, hb, ha⟩

theorem no_event_at_root {N n : Nat} (p : Fin (N+1) → Fin (N+1))
    (state : Fin (N+1) → Fin n → Bool) (j : Fin n) (before after : Bool) :
    ¬ ∃ u, optionParent p 0 = some u ∧ state u j = before ∧ state 0 j = after := by
  simp

end DolloParent

/-! Boundary cases for the indexed leaf semantics of 1-Dollo statement #1165.
The tree, event, and phylogeny predicates follow the statement. The local
closure and equivalence structures replace Mathlib declarations unavailable
in Std. The parent-array lemma is independent even of reachability. -/
namespace DolloZeroRows

inductive ReflTransGen {α : Type} (r : α → α → Prop) (a : α) : α → Prop where
  | refl : ReflTransGen r a a
  | tail {b c : α} : ReflTransGen r a b → r b c → ReflTransGen r a c

structure Bijection (α β : Type) where
  toFun : α → β
  invFun : β → α
  left_inv : ∀ x, invFun (toFun x) = x
  right_inv : ∀ y, toFun (invFun y) = y

structure RootedTree where
  size : Nat
  root : Fin size
  parent : Fin size → Option (Fin size)
  root_parent : parent root = none
  reachable : ∀ v, ReflTransGen (fun u w => parent w = some u) root v

def RootedTree.IsLeaf (T : RootedTree) (v : Fin T.size) : Prop :=
  ∀ w, T.parent w ≠ some v

def RootedTree.IsEvent {n : Nat} (T : RootedTree)
    (state : Fin T.size → Fin n → Bool) (j : Fin n) (before after : Bool)
    (v : Fin T.size) : Prop :=
  ∃ u, T.parent v = some u ∧ state u j = before ∧ state v j = after

def HasPersistentPhylogeny {m n : Nat} (B : Fin m → Fin n → Bool) : Prop :=
  ∃ T : RootedTree, ∃ leaf : Bijection (Fin m) {v : Fin T.size // T.IsLeaf v},
    ∃ state : Fin T.size → Fin n → Bool,
      (∀ j, state T.root j = false) ∧
      (∀ i j, state (leaf.toFun i).val j = B i j) ∧
      ∀ j, (∃ v, T.IsEvent state j false true v ∧
        ∀ w, T.IsEvent state j false true w → w = v) ∧
        (∀ v w, T.IsEvent state j true false v → T.IsEvent state j true false w → v = w)

/-- If the list contains `none` and `some 0` through `some (k-1)`,
it has at least k+1 entries. Erase the highest index for the induction. -/
private theorem coverage_length (k : Nat) (l : List (Option Nat))
    (hn : none ∈ l) (hc : ∀ i, i < k → some i ∈ l) : k + 1 ≤ l.length := by
  induction k generalizing l with
  | zero =>
    cases l with
    | nil => simp at hn
    | cons a l => simp
  | succ k ih =>
    have hlast := hc k (Nat.lt_succ_self _)
    have hn' : none ∈ l.erase (some k) := (List.mem_erase_of_ne (by simp)).2 hn
    have hc' : ∀ i, i < k → some i ∈ l.erase (some k) := by
      intro i hi
      apply (List.mem_erase_of_ne _).2 (hc i (by omega))
      intro e
      have : i = k := Option.some.inj e
      omega
    have h := ih _ hn' hc'
    rw [List.length_erase_of_mem hlast] at h
    omega

/-- The root occupies one parent slot with `none`, leaving too few slots
to name every vertex as a parent. -/
theorem exists_leaf_of_root_none {n : Nat} (parent : Fin n → Option (Fin n))
    (root : Fin n) (hr : parent root = none) :
    ∃ v : Fin n, ∀ w, parent w ≠ some v := by
  classical
  apply Classical.byContradiction
  intro h
  let l := List.ofFn (fun w => (parent w).map Fin.val)
  have hn : none ∈ l := List.mem_ofFn.mpr ⟨root, by simp [hr]⟩
  have hc : ∀ i, i < n → some i ∈ l := by
    intro i hi
    let v : Fin n := ⟨i, hi⟩
    have hasChild : ∃ w, parent w = some v := by
      apply Classical.byContradiction
      intro hh
      exact h ⟨v, fun w hw => hh ⟨w, hw⟩⟩
    obtain ⟨w, hw⟩ := hasChild
    exact List.mem_ofFn.mpr ⟨w, by simp [hw, v]⟩
  have bound := coverage_length n l hn hc
  simp [l] at bound
  omega

theorem RootedTree.exists_leaf (T : RootedTree) : ∃ v : Fin T.size, T.IsLeaf v :=
  exists_leaf_of_root_none T.parent T.root T.root_parent

theorem no_zero_rows {n : Nat} (B : Fin 0 → Fin n → Bool) :
    ¬ HasPersistentPhylogeny B := by
  rintro ⟨T, e, _⟩
  obtain ⟨v, hv⟩ := T.exists_leaf
  exact Fin.elim0 (e.invFun ⟨v, hv⟩)

private def starParent (m : Nat) : Fin (m+1) → Option (Fin (m+1)) :=
  Fin.cases none (fun _ => some 0)

private def star (m : Nat) : RootedTree where
  size := m + 1
  root := 0
  parent := starParent m
  root_parent := rfl
  reachable := Fin.cases .refl (fun i => .tail .refl (by simp [starParent]))

private theorem star_leaf {m : Nat} (i : Fin m) : (star m).IsLeaf i.succ := by
  intro w
  refine Fin.cases ?_ (fun j => ?_) w
  · simp [star, starParent]
  · simp [star, starParent, Ne.symm (Fin.succ_ne_zero i)]

private theorem star_root_not_leaf {m : Nat} (first : Fin m) : ¬(star m).IsLeaf (0 : Fin (m+1)) := by
  intro hv
  exact hv first.succ (by simp [star, starParent])

private def starLeaves {m : Nat} (first : Fin m) :
    Bijection (Fin m) {v : Fin (star m).size // (star m).IsLeaf v} where
  toFun i := ⟨i.succ, star_leaf i⟩
  invFun v := Fin.cases first id v.val
  left_inv i := by rfl
  right_inv v := by
    obtain ⟨v, hv⟩ := v
    apply Subtype.ext
    revert hv
    refine Fin.cases ?_ (fun j => ?_) v
    · intro h
      exact False.elim (star_root_not_leaf first h)
    · intro h
      rfl

theorem zero_columns_of_positive_rows {m : Nat} (hm : 0 < m)
    (B : Fin m → Fin 0 → Bool) : HasPersistentPhylogeny B := by
  refine ⟨star m, starLeaves ⟨0, hm⟩, fun _ j => Fin.elim0 j,
    (fun j => Fin.elim0 j), (fun _ j => Fin.elim0 j), (fun j => Fin.elim0 j)⟩

theorem zero_columns_iff_positive_rows {m : Nat} (B : Fin m → Fin 0 → Bool) :
    HasPersistentPhylogeny B ↔ 0 < m := by
  constructor
  · intro h
    cases m with
    | zero => exact False.elim (no_zero_rows B h)
    | succ k => exact Nat.zero_lt_succ _
  · exact fun hm => zero_columns_of_positive_rows hm B

end DolloZeroRows

/-!
Package a numbered indexed tree as an option-parent witness, preserving every edge event.
-/
namespace DolloForward

/-- The numbered witness uses the parent and event clauses of statement #69
with the extra indexed-leaf correspondence from the singleton hierarchy.
The extra correspondence is needed here because the leaf clauses of #69
alone compare row values. -/
theorem persistent_of_numbered_indexed
    {m n N : Nat} (B : Fin m → Fin n → Bool)
    (p : Fin (N + 1) → Fin (N + 1)) (state : Fin (N + 1) → Fin n → Bool)
    (earlier : ∀ v, v ≠ 0 → p v < v)
    (zero : ∀ j, state 0 j = false)
    (gain : ∀ j, ∃ v,
      (v ≠ 0 ∧ state (p v) j = false ∧ state v j = true) ∧
      ∀ w, (w ≠ 0 ∧ state (p w) j = false ∧ state w j = true) → w = v)
    (loss : ∀ j v w, v ≠ 0 → w ≠ 0 →
      state (p v) j = true → state v j = false →
      state (p w) j = true → state w j = false → v = w)
    (indexed : DolloIndexedTips.IndexedLeaves
      (fun v => ∀ w, w ≠ 0 → p w ≠ v) state B) :
    DolloZeroRows.HasPersistentPhylogeny B := by
  let tree : DolloZeroRows.RootedTree := {
    size := N + 1
    root := 0
    parent := DolloParent.optionParent p
    root_parent := DolloParent.optionParent_zero p
    reachable := DolloParent.reachable_of_parent_lt p earlier _
      DolloZeroRows.ReflTransGen.refl DolloZeroRows.ReflTransGen.tail }
  let leaves := DolloIndexedTips.numberIndexedLeaves indexed id id
    (fun _ => rfl) (fun _ => rfl) tree.IsLeaf state
    (DolloParent.isLeaf_iff p) (fun _ => rfl)
  let bij : DolloZeroRows.Bijection (Fin m) {v : Fin tree.size // tree.IsLeaf v} :=
    ⟨leaves.toFun, leaves.invFun, leaves.left_inv, leaves.right_inv⟩
  refine ⟨tree, bij, state, zero, DolloIndexedTips.state_at_leaf leaves, ?_⟩
  intro j
  obtain ⟨g, hg, unique⟩ := gain j
  have gainIff := DolloParent.isEvent_iff p state j false true
  have lossIff := DolloParent.isEvent_iff p state j true false
  constructor
  · exact ⟨g, (gainIff g).2 hg, fun w hw => unique w ((gainIff w).1 hw)⟩
  · intro v w hv hw
    obtain ⟨vn, vp, vv⟩ := (lossIff v).1 hv
    obtain ⟨wn, wp, wv⟩ := (lossIff w).1 hw
    exact loss j v w vn wn vp vv wp wv

end DolloForward

/-!
In the option-parent tree each
vertex has a unique path length from the root. Numbering by a linear extension
of increasing rank is handled in DolloSort, following the idea of sorted_indices in #588.
-/
namespace DolloReverse

open DolloZeroRows

/-- A path of length k from the root, defined by tracing the target's parent. -/
def AtDepth (T : RootedTree) : Nat → Fin T.size → Prop
  | 0, v => v = T.root
  | k + 1, v => ∃ u, T.parent v = some u ∧ AtDepth T k u

theorem exists_depth (T : RootedTree) (v : Fin T.size) : ∃ k, AtDepth T k v := by
  induction T.reachable v with
  | refl => exact ⟨0, rfl⟩
  | tail _ edge ih =>
    obtain ⟨k, hk⟩ := ih
    exact ⟨k+1, _, edge, hk⟩

theorem unique_depth (T : RootedTree) (a b : Nat) (v : Fin T.size)
    (ha : AtDepth T a v) (hb : AtDepth T b v) : a = b := by
  induction a generalizing b v with
  | zero =>
    change v = T.root at ha
    subst v
    cases b with
    | zero => rfl
    | succ b =>
      obtain ⟨u, hu, _⟩ := hb
      simp [T.root_parent] at hu
  | succ a ih =>
    obtain ⟨u, hu, ha'⟩ := ha
    cases b with
    | zero =>
      change v = T.root at hb
      subst v
      simp [T.root_parent] at hu
    | succ b =>
      obtain ⟨w, hw, hb'⟩ := hb
      have h : u = w := Option.some.inj (hu.symm.trans hw)
      subst w
      exact congrArg Nat.succ (ih b u ha' hb')

/-- Choose the unique natural-number path length. -/
noncomputable def rank (T : RootedTree) (v : Fin T.size) : Nat :=
  Classical.choose (exists_depth T v)

theorem rank_spec (T : RootedTree) (v : Fin T.size) : AtDepth T (rank T v) v :=
  Classical.choose_spec (exists_depth T v)

theorem rank_root (T : RootedTree) : rank T T.root = 0 :=
  unique_depth T _ _ _ (rank_spec T T.root) rfl

theorem rank_edge (T : RootedTree) {u v : Fin T.size} (edge : T.parent v = some u) :
    rank T v = rank T u + 1 :=
  unique_depth T _ _ v (rank_spec T v) ⟨u, edge, rank_spec T u⟩

theorem exists_strict_rank (T : RootedTree) :
    ∃ f : Fin T.size → Nat, f T.root = 0 ∧
      ∀ u v, T.parent v = some u → f u < f v := by
  refine ⟨rank T, rank_root T, ?_⟩
  intro u v edge
  rw [rank_edge T edge]
  exact Nat.lt_succ_self _

/-- Turn the parent into a total function, fixing the root. -/
def parent' (T : RootedTree) (v : Fin T.size) : Fin T.size :=
  (T.parent v).getD T.root

theorem parent'_root (T : RootedTree) : parent' T T.root = T.root := by
  simp [parent', T.root_parent]

theorem has_parent_of_ne_root (T : RootedTree) (v : Fin T.size) (hv : v ≠ T.root) :
    ∃ u, T.parent v = some u := by
  obtain ⟨k, hk⟩ := exists_depth T v
  cases k with
  | zero => exact False.elim (hv hk)
  | succ k =>
    obtain ⟨u, hu, _⟩ := hk
    exact ⟨u, hu⟩

theorem parent_eq_some_iff (T : RootedTree) (v u : Fin T.size) :
    T.parent v = some u ↔ v ≠ T.root ∧ parent' T v = u := by
  constructor
  · intro edge
    refine ⟨?_, by simp [parent', edge]⟩
    intro h
    subst v
    simp [T.root_parent] at edge
  · rintro ⟨hv, h⟩
    obtain ⟨w, hw⟩ := has_parent_of_ne_root T v hv
    have eq : w = u := by simpa [parent', hw] using h
    exact hw.trans (congrArg some eq)

theorem parent'_rank_lt (T : RootedTree) (v : Fin T.size) (hv : v ≠ T.root) :
    rank T (parent' T v) < rank T v := by
  have edge := (parent_eq_some_iff T v (parent' T v)).2 ⟨hv, rfl⟩
  exact (rank_edge T edge).symm ▸ Nat.lt_succ_self _

theorem leaf_iff (T : RootedTree) (v : Fin T.size) :
    T.IsLeaf v ↔ ∀ w, w ≠ T.root → parent' T w ≠ v := by
  constructor
  · intro h w hw heq
    exact h w ((parent_eq_some_iff T w v).2 ⟨hw, heq⟩)
  · intro h w edge
    obtain ⟨hw, heq⟩ := (parent_eq_some_iff T w v).1 edge
    exact h w hw heq

theorem event_iff {n : Nat} (T : RootedTree) (state : Fin T.size → Fin n → Bool)
    (j : Fin n) (before after : Bool) (v : Fin T.size) :
    T.IsEvent state j before after v ↔
      v ≠ T.root ∧ state (parent' T v) j = before ∧ state v j = after := by
  constructor
  · rintro ⟨u, edge, hb, ha⟩
    obtain ⟨hv, eq⟩ := (parent_eq_some_iff T v u).1 edge
    exact ⟨hv, eq ▸ hb, ha⟩
  · rintro ⟨hv, hb, ha⟩
    exact ⟨parent' T v, (parent_eq_some_iff T v _).2 ⟨hv, rfl⟩, hb, ha⟩

end DolloReverse
/-!
Reindex vertices in nondecreasing order of their
rank. Equal ranks may be ordered arbitrarily because a parent has strictly
smaller rank than its child.
-/
namespace DolloSort

theorem sorted_indices {k : Nat} (r : Fin k) (p : Fin k → Fin k) (rank : Fin k → Nat)
    (lt : ∀ v, v ≠ r → rank (p v) < rank v) :
    ∃ N : Nat, ∃ e : DolloZeroRows.Bijection (Fin k) (Fin (N+1)),
      e.toFun r = 0 ∧ ∀ v, v ≠ r → e.toFun (p v) < e.toFun v := by
  cases k with
  | zero => exact Fin.elim0 r
  | succ n =>
    let le (a b : Fin (n+1)) : Bool := decide (rank a ≤ rank b)
    let xs := (List.finRange (n+1)).mergeSort le
    have perm : xs.Perm (List.finRange (n+1)) := List.mergeSort_perm _ _
    have len : xs.length = n + 1 := by simpa using perm.length_eq
    have nd : xs.Nodup := perm.nodup_iff.2 (List.nodup_finRange _)
    have bound (v : Fin (n+1)) : xs.idxOf v < xs.length :=
      List.idxOf_lt_length_iff.2 (perm.mem_iff.2 (List.mem_finRange v))
    have trans (a b c : Fin (n+1)) (ab : le a b = true) (bc : le b c = true) :
        le a c = true := by
      simp only [le, decide_eq_true_eq] at *
      exact Nat.le_trans ab bc
    have total (a b : Fin (n+1)) : (le a b || le b a) = true := by
      simpa [le] using Nat.le_total (rank a) (rank b)
    have ordered : xs.Pairwise (fun a b => rank a ≤ rank b) := by
      simpa [xs, le] using List.pairwise_mergeSort trans total (List.finRange (n+1))
    let place (v : Fin (n+1)) : Fin (n+1) := ⟨xs.idxOf v, by have := bound v; omega⟩
    let pick (i : Fin (n+1)) : Fin (n+1) := xs[i.val]'(len.symm ▸ i.isLt)
    have pick_place (v : Fin (n+1)) : pick (place v) = v :=
      List.getElem_idxOf (bound v)
    have place_pick (i : Fin (n+1)) : place (pick i) = i := by
      apply Fin.ext
      exact (List.getElem_inj nd).1 (show xs[xs.idxOf (pick i)]'(bound _) =
        xs[i.val]'(len.symm ▸ i.isLt) from List.getElem_idxOf (bound _))
    let e : DolloZeroRows.Bijection (Fin (n+1)) (Fin (n+1)) :=
      ⟨place, pick, pick_place, place_pick⟩
    have earlier (x y : Fin (n+1)) (h : rank x < rank y) : place x < place y := by
      change xs.idxOf x < xs.idxOf y
      rcases Nat.lt_trichotomy (xs.idxOf x) (xs.idxOf y) with hlt | heq | hgt
      · exact hlt
      · have idx : place x = place y := Fin.ext heq
        have same : x = y := (pick_place x).symm.trans ((congrArg pick idx).trans (pick_place y))
        exact False.elim ((Nat.ne_of_lt h) (congrArg rank same))
      · have hle := List.pairwise_iff_getElem.1 ordered _ _ (bound y) (bound x) hgt
        rw [List.getElem_idxOf, List.getElem_idxOf] at hle
        exact False.elim ((Nat.not_le_of_lt h) hle)
    have decreases (v : Fin (n+1)) (hv : v ≠ r) : place (p v) < place v :=
      earlier _ _ (lt v hv)
    have first : pick 0 = r := by
      by_cases h : pick 0 = r
      · exact h
      · have bad := decreases (pick 0) h
        rw [place_pick] at bad
        exact False.elim (Fin.not_lt_zero _ bad)
    exact ⟨n, e, first ▸ place_pick 0, decreases⟩

end DolloSort
/-!
Equivalence of the two tree representations with indexed leaves. The matrix
and character coordinates are fixed throughout the conversion.
-/
namespace DolloRenumber

open DolloZeroRows DolloIndexedTips

/-- Numbered, decreasing-parent trees with one gain, at most one loss, and
a label-preserving bijection from row indices onto leaves. -/
def Numbered {m n : Nat} (B : Fin m → Fin n → Bool) : Prop :=
  ∃ (N : Nat) (p : Fin (N+1) → Fin (N+1)) (state : Fin (N+1) → Fin n → Bool),
    (∀ v, v ≠ 0 → p v < v) ∧ (∀ j, state 0 j = false) ∧
    (∀ j, ∃ v, (v ≠ 0 ∧ state (p v) j = false ∧ state v j = true) ∧
      ∀ w, (w ≠ 0 ∧ state (p w) j = false ∧ state w j = true) → w = v) ∧
    (∀ j v w, v ≠ 0 → w ≠ 0 → state (p v) j = true → state v j = false →
      state (p w) j = true → state w j = false → v = w) ∧
    Nonempty (IndexedLeaves (fun v => ∀ w, w ≠ 0 → p w ≠ v) state B)

theorem persistent_of_numbered {m n : Nat} (B : Fin m → Fin n → Bool) :
    Numbered B → HasPersistentPhylogeny B := by
  rintro ⟨_, p, state, earlier, zero, gain, loss, ⟨indices⟩⟩
  exact DolloForward.persistent_of_numbered_indexed B p state earlier zero gain loss indices

/-- A root-first numbering respecting parents suffices to transport a witness.
It preserves the leaf index, both directions of every event, and uniqueness. -/
private theorem transport {m n : Nat} (B : Fin m → Fin n → Bool)
    (T : RootedTree) (leaves : Bijection (Fin m) {v : Fin T.size // T.IsLeaf v})
    (state : Fin T.size → Fin n → Bool) (zero : ∀ j, state T.root j = false)
    (rowEq : ∀ i j, state (leaves.toFun i).val j = B i j)
    (events : ∀ j, (∃ v, T.IsEvent state j false true v ∧
        ∀ w, T.IsEvent state j false true w → w = v) ∧
      (∀ v w, T.IsEvent state j true false v → T.IsEvent state j true false w → v = w))
    {N : Nat} (e : Bijection (Fin T.size) (Fin (N+1))) (rootNumber : e.toFun T.root = 0)
    (parentBefore : ∀ v, v ≠ T.root → e.toFun (DolloReverse.parent' T v) < e.toFun v) :
    Numbered B := by
  let p (w : Fin (N+1)) := e.toFun (DolloReverse.parent' T (e.invFun w))
  let label (w : Fin (N+1)) := state (e.invFun w)
  have numInject : Function.Injective e.toFun := fun {u v} eq =>
    (e.left_inv u).symm.trans ((congrArg e.invFun eq).trans (e.left_inv v))
  have onto (w : Fin (N+1)) : ∃ u, w = e.toFun u := ⟨e.invFun w, (e.right_inv w).symm⟩
  have nonroot (v : Fin T.size) : e.toFun v ≠ 0 ↔ v ≠ T.root := by
    rw [← rootNumber]
    exact ⟨fun h eq => h (congrArg e.toFun eq), fun h eq => h (numInject eq)⟩
  have par (v : Fin T.size) : p (e.toFun v) = e.toFun (DolloReverse.parent' T v) := by
    simp only [p, e.left_inv]
  have lab (v : Fin T.size) : label (e.toFun v) = state v := by
    simp only [label, e.left_inv]
  let leaf (w : Fin (N+1)) := ∀ z, z ≠ 0 → p z ≠ w
  have leafEq (v : Fin T.size) : leaf (e.toFun v) ↔ T.IsLeaf v := by
    rw [DolloReverse.leaf_iff]
    constructor
    · intro h w hw eq
      apply h (e.toFun w) ((nonroot w).2 hw)
      exact (par w).trans (congrArg e.toFun eq)
    · intro h z hz eq
      obtain ⟨w, rfl⟩ := onto z
      exact h w ((nonroot w).1 hz) (numInject ((par w).symm.trans eq))
  have eventEq (j : Fin n) (a b : Bool) (v : Fin T.size) :
      T.IsEvent state j a b v ↔
        e.toFun v ≠ 0 ∧ label (p (e.toFun v)) j = a ∧ label (e.toFun v) j = b := by
    rw [DolloReverse.event_iff, nonroot, par, lab, lab]
  let originals : IndexedLeaves T.IsLeaf state B :=
    ⟨leaves.toFun, leaves.invFun, leaves.left_inv, leaves.right_inv, fun i => funext (rowEq i)⟩
  refine ⟨N, p, label, ?_, ?_, ?_, ?_,
    ⟨numberIndexedLeaves originals e.toFun e.invFun e.left_inv e.right_inv leaf label leafEq lab⟩⟩
  · intro w hw
    obtain ⟨v, rfl⟩ := onto w
    rw [par]
    exact parentBefore v ((nonroot v).1 hw)
  · intro j
    rw [← rootNumber, lab]
    exact zero j
  · intro j
    obtain ⟨g, hg, unique⟩ := (events j).1
    refine ⟨e.toFun g, (eventEq j false true g).1 hg, ?_⟩
    intro w hw
    obtain ⟨v, rfl⟩ := onto w
    exact congrArg e.toFun (unique v ((eventEq j false true v).2 hw))
  · intro c v w vn wn vp vc wp wc
    obtain ⟨x, rfl⟩ := onto v
    obtain ⟨y, rfl⟩ := onto w
    exact congrArg e.toFun ((events c).2 x y
      ((eventEq c true false x).2 ⟨vn, vp, vc⟩)
      ((eventEq c true false y).2 ⟨wn, wp, wc⟩))

theorem numbered_iff_of_sort
    (sorted_indices : ∀ {k : Nat} (r : Fin k) (p : Fin k → Fin k) (rank : Fin k → Nat),
      (∀ v, v ≠ r → rank (p v) < rank v) →
      ∃ N : Nat, ∃ e : Bijection (Fin k) (Fin (N+1)),
        e.toFun r = 0 ∧ ∀ v, v ≠ r → e.toFun (p v) < e.toFun v)
    {m n : Nat} (B : Fin m → Fin n → Bool) : Numbered B ↔ HasPersistentPhylogeny B := by
  refine ⟨persistent_of_numbered B, ?_⟩
  rintro ⟨T, leaves, state, zero, rows, events⟩
  obtain ⟨_, e, hroot, earlier⟩ := sorted_indices T.root (DolloReverse.parent' T)
    (DolloReverse.rank T) (DolloReverse.parent'_rank_lt T)
  exact transport B T leaves state zero rows events e hroot earlier

/-- The option-parent target and the numbered, row-indexed model recognize
the same finite matrices, including repeated rows and zero dimensions. -/
theorem numbered_iff {m n : Nat} (B : Fin m → Fin n → Bool) :
    Numbered B ↔ HasPersistentPhylogeny B :=
  numbered_iff_of_sort (@DolloSort.sorted_indices) B

end DolloRenumber

/-!
A finite cover of arbitrary vertices suffices to construct a numbered witness.
Repeated entries in the cover do not create extra vertices or extra events.
-/
namespace DolloCover

open DolloZeroRows DolloIndexedTips

private theorem nodup_cover {V : Type} (xs : List V) :
    ∃ ys : List V, ys.Nodup ∧ ∀ v, v ∈ xs ↔ v ∈ ys := by
  classical
  induction xs with
  | nil => exact ⟨[], List.Pairwise.nil, fun _ => Iff.rfl⟩
  | cons a xs ih =>
    obtain ⟨ys, nd, same⟩ := ih
    by_cases ha : a ∈ ys
    · refine ⟨ys, nd, fun v => ?_⟩
      rw [List.mem_cons, same]
      exact ⟨fun h => h.elim (fun e => e ▸ ha) id, Or.inr⟩
    · refine ⟨a :: ys, List.nodup_cons.2 ⟨ha, nd⟩, fun v => ?_⟩
      simp only [List.mem_cons, same]

/-- Enumerate all vertices exactly once, then use the finite-index sorting theorem. -/
theorem sorted_of_cover {V : Type} (cover : List V) (all : ∀ v, v ∈ cover)
    (r : V) (p : V → V) (rank : V → Nat) (lt : ∀ v, v ≠ r → rank (p v) < rank v) :
    ∃ N : Nat, ∃ e : Bijection V (Fin (N+1)),
      e.toFun r = 0 ∧ ∀ v, v ≠ r → e.toFun (p v) < e.toFun v := by
  classical
  obtain ⟨ys, nd, same⟩ := nodup_cover cover
  have bound (v : V) : ys.idxOf v < ys.length :=
    List.idxOf_lt_length_iff.2 ((same v).1 (all v))
  let place (v : V) : Fin ys.length := ⟨ys.idxOf v, bound v⟩
  let pick (i : Fin ys.length) := ys[i.val]
  have original (v : V) : pick (place v) = v := List.getElem_idxOf (bound v)
  have index (i : Fin ys.length) : place (pick i) = i := by
    apply Fin.ext
    exact (List.getElem_inj nd).1 (show ys[ys.idxOf (pick i)]'(bound _) = ys[i.val]
      from List.getElem_idxOf (bound _))
  let parent (i : Fin ys.length) := place (p (pick i))
  let depth (i : Fin ys.length) := rank (pick i)
  have earlier (i : Fin ys.length) (hi : i ≠ place r) : depth (parent i) < depth i := by
    have hr : pick i ≠ r := fun eq => hi ((index i).symm.trans (congrArg place eq))
    simpa only [depth, parent, original] using lt (pick i) hr
  obtain ⟨N, s, root, before⟩ := DolloSort.sorted_indices (place r) parent depth earlier
  let e : Bijection V (Fin (N+1)) := {
    toFun := fun v => s.toFun (place v)
    invFun := fun i => pick (s.invFun i)
    left_inv := fun v => by simp only [s.left_inv, original]
    right_inv := fun i => by simp only [index, s.right_inv] }
  refine ⟨N, e, root, ?_⟩
  intro v hv
  have hv' : place v ≠ place r := fun eq =>
    hv ((original v).symm.trans ((congrArg pick eq).trans (original r)))
  simpa only [e, parent, original] using before (place v) hv'

theorem numbered_of_cover {V : Type} {m n : Nat} (B : Fin m → Fin n → Bool)
    (cover : List V) (all : ∀ v, v ∈ cover)
    (r : V) (p : V → V) (rank : V → Nat) (state : V → Fin n → Bool)
    (earlier : ∀ v, v ≠ r → rank (p v) < rank v)
    (zero : ∀ j, state r j = false)
    (gain : ∀ j, ∃ v, (v ≠ r ∧ state (p v) j = false ∧ state v j = true) ∧
      ∀ w, (w ≠ r ∧ state (p w) j = false ∧ state w j = true) → w = v)
    (loss : ∀ j v w, v ≠ r → w ≠ r → state (p v) j = true → state v j = false →
      state (p w) j = true → state w j = false → v = w)
    (indexed : IndexedLeaves (fun v => ∀ w, w ≠ r → p w ≠ v) state B) :
    DolloRenumber.Numbered B := by
  obtain ⟨N, e, rootNumber, parentBefore⟩ := sorted_of_cover cover all r p rank earlier
  let par (w : Fin (N+1)) := e.toFun (p (e.invFun w))
  let label (w : Fin (N+1)) := state (e.invFun w)
  have inj : Function.Injective e.toFun := fun {u v} eq =>
    (e.left_inv u).symm.trans ((congrArg e.invFun eq).trans (e.left_inv v))
  have onto (w : Fin (N+1)) : ∃ v, w = e.toFun v := ⟨e.invFun w, (e.right_inv w).symm⟩
  have nz (v : V) : e.toFun v ≠ 0 ↔ v ≠ r := by
    rw [← rootNumber]
    exact ⟨fun h eq => h (congrArg e.toFun eq), fun h eq => h (inj eq)⟩
  have parentEq (v : V) : par (e.toFun v) = e.toFun (p v) := by
    simp only [par, e.left_inv]
  have stateEq (v : V) : label (e.toFun v) = state v := by
    simp only [label, e.left_inv]
  let leaf (w : Fin (N+1)) := ∀ z, z ≠ 0 → par z ≠ w
  have leafEq (v : V) : leaf (e.toFun v) ↔ ∀ w, w ≠ r → p w ≠ v := by
    constructor
    · intro h w hw eq
      exact h (e.toFun w) ((nz w).2 hw) ((parentEq w).trans (congrArg e.toFun eq))
    · intro h z hz eq
      obtain ⟨w, rfl⟩ := onto z
      exact h w ((nz w).1 hz) (inj ((parentEq w).symm.trans eq))
  have eventEq (v : V) (j : Fin n) (a b : Bool) :
      (e.toFun v ≠ 0 ∧ label (par (e.toFun v)) j = a ∧ label (e.toFun v) j = b) ↔
        (v ≠ r ∧ state (p v) j = a ∧ state v j = b) := by
    rw [nz, parentEq, stateEq, stateEq]
  refine ⟨N, par, label, ?_, ?_, ?_, ?_,
    ⟨numberIndexedLeaves indexed e.toFun e.invFun e.left_inv e.right_inv leaf label leafEq stateEq⟩⟩
  · intro w hw
    obtain ⟨v, rfl⟩ := onto w
    rw [parentEq]
    exact parentBefore v ((nz v).1 hw)
  · intro j
    rw [← rootNumber, stateEq]
    exact zero j
  · intro j
    obtain ⟨v, hv, unique⟩ := gain j
    refine ⟨e.toFun v, (eventEq v j false true).2 hv, ?_⟩
    intro z hz
    obtain ⟨w, rfl⟩ := onto z
    exact congrArg e.toFun (unique w ((eventEq w j false true).1 hz))
  · intro j v w vn wn vp vc wp wc
    obtain ⟨x, rfl⟩ := onto v
    obtain ⟨y, rfl⟩ := onto w
    rw [parentEq, stateEq] at vp wp
    rw [stateEq] at vc wc
    exact congrArg e.toFun (loss j x y ((nz x).1 vn) ((nz y).1 wn) vp vc wp wc)

end DolloCover

namespace DolloOriginal
open DolloWordBridge

/-- The numbered parent predicate from #69, with the unique existential expanded. -/
def IsPhylogeny (n : Nat) (rs : Rows) {N : Nat} (p : Fin (N+1) → Fin (N+1))
    (state : Fin (N+1) → Fin n → Bool) : Prop :=
  (∀ v, v ≠ 0 → p v < v) ∧
  (∀ j, state 0 j = false) ∧
  (∀ j, ∃ v, (v ≠ 0 ∧ state (p v) j = false ∧ state v j = true) ∧
    ∀ w, (w ≠ 0 ∧ state (p w) j = false ∧ state w j = true) → w = v) ∧
  (∀ j v w, v ≠ 0 → w ≠ 0 → state (p v) j = true → state v j = false →
      state (p w) j = true → state w j = false → v = w) ∧
  (∀ r ∈ rs, ∃ v, (∀ w, w ≠ 0 → p w ≠ v) ∧ List.ofFn (state v) = r) ∧
  (∀ v, (∀ w, w ≠ 0 → p w ≠ v) → List.ofFn (state v) ∈ rs)

def OneDollo (rs : Rows) : Prop :=
  ∃ n, (∀ r ∈ rs, r.length = n) ∧
    ∃ (N : Nat) (p : Fin (N+1) → Fin (N+1)) (state : Fin (N+1) → Fin n → Bool),
      IsPhylogeny n rs p state

end DolloOriginal

namespace DolloOriginal

open DolloWordBridge

theorem numbered_to_old {m n : Nat} (B : Cells m n) :
    DolloRenumber.Numbered B → OneDollo (rows B) := by
  rintro ⟨N, p, state, earlier, zero, gain, loss, ⟨indices⟩⟩
  refine ⟨n, (rows_shape B).2, N, p, state, earlier, zero, gain, loss, ?_, ?_⟩
  · intro r hr
    obtain ⟨i, rfl⟩ := List.mem_ofFn.mp hr
    exact ⟨(indices.toFun i).val, (indices.toFun i).property,
      congrArg List.ofFn (indices.label_eq i)⟩
  · intro v hv
    let tip : {v // ∀ w, w ≠ 0 → p w ≠ v} := ⟨v, hv⟩
    let i := indices.invFun tip
    have hv' : (indices.toFun i).val = v := congrArg Subtype.val (indices.right_inv tip)
    exact List.mem_ofFn.mpr ⟨i, congrArg List.ofFn
      ((indices.label_eq i).symm.trans (congrArg state hv'))⟩

/-- The last vertex cannot be a parent: every nonroot vertex has a smaller parent. -/
theorem empty : ¬ OneDollo [] := by
  rintro ⟨n, _, N, p, state, earlier, _, _, _, _, completeness⟩
  have leaf : ∀ w, w ≠ 0 → p w ≠ Fin.last N := by
    intro w hw eq
    have lt := earlier w hw
    rw [eq] at lt
    exact (Nat.not_lt_of_ge (Nat.le_of_lt_succ w.isLt)) lt
  simpa using completeness (Fin.last N) leaf

private theorem ofFn_injective {n : Nat} {f g : Fin n → Bool}
    (h : List.ofFn f = List.ofFn g) : f = g := by
  funext i
  have hget := congrArg (fun xs : List Bool => xs[i.val]?) h
  simpa [List.getElem?_eq_getElem, i.isLt, List.length_ofFn, List.getElem_ofFn] using hget

theorem old_pick {m n : Nat} (B : Cells m n) (h : OneDollo (rows B)) :
    ∃ (_i : Fin m) (N : Nat) (p : Fin (N+1) → Fin (N+1))
      (state : Fin (N+1) → Fin n → Bool) (t : Fin m → Fin (N+1)),
      IsPhylogeny n (rows B) p state ∧ ∀ j, state (t j) = B j := by
  cases m with
  | zero =>
    have eq : rows B = [] := by simp [rows]
    exact False.elim (empty (eq ▸ h))
  | succ m =>
    obtain ⟨k, shape, N, p, state, tree⟩ := h
    let first : Fin (m+1) := 0
    have hm : List.ofFn (B first) ∈ rows B := List.mem_ofFn.mpr ⟨first, rfl⟩
    have width : k = n := (shape _ hm).symm.trans ((rows_shape B).2 _ hm)
    subst k
    have represented (j : Fin (m+1)) : ∃ v, state v = B j := by
      obtain ⟨v, _, rv⟩ := tree.2.2.2.2.1 (List.ofFn (B j)) (List.mem_ofFn.mpr ⟨j, rfl⟩)
      exact ⟨v, ofFn_injective rv⟩
    exact ⟨first, N, p, state, fun j => Classical.choose (represented j), tree,
      fun j => Classical.choose_spec (represented j)⟩

end DolloOriginal

namespace DolloLive
open DolloIndexedTips

inductive Live {N m : Nat} (p : Fin (N+1) → Fin (N+1)) (t : Fin m → Fin (N+1)) :
    Fin (N+1) → Prop where
  | tip (i : Fin m) : Live p t (t i)
  | up {v : Fin (N+1)} : Live p t v → v ≠ 0 → Live p t (p v)

abbrev Vertex {N m : Nat} (p : Fin (N+1) → Fin (N+1)) (t : Fin m → Fin (N+1)) :=
  Option (Option (Sum {v // Live p t v} (Fin m)))

def tip {N m : Nat} {p : Fin (N+1) → Fin (N+1)} {t : Fin m → Fin (N+1)}
    (i : Fin m) : Vertex p t := some (some (.inr i))

def parent {N m : Nat} (p : Fin (N+1) → Fin (N+1)) (t : Fin m → Fin (N+1)) :
    Vertex p t → Vertex p t
  | none => none
  | some none => none
  | some (some (.inl v)) =>
    if h : v.val = 0 then some none else some (some (.inl ⟨p v.val, Live.up v.property h⟩))
  | some (some (.inr i)) => some (some (.inl ⟨t i, Live.tip i⟩))

end DolloLive

/-!
The pruned tree keeps the ancestors of selected vertices and gives every
selection a separate terminal child. Two additional vertices form the stem.
-/
namespace DolloLive

/-- Enumerate the two stem vertices, every live old vertex, and every new tip.
The list may contain extra copies of the root for old vertices that were pruned. -/
theorem covered {N m : Nat} (p : Fin (N+1) → Fin (N+1))
    (t : Fin m → Fin (N+1)) : ∃ xs : List (Vertex p t), ∀ v, v ∈ xs := by
  classical
  let old (v : Fin (N+1)) : Vertex p t :=
    if hv : Live p t v then some (some (.inl ⟨v, hv⟩)) else none
  let tips : List (Vertex p t) := List.ofFn (fun i : Fin m => tip i)
  refine ⟨none :: some none :: (List.ofFn old ++ tips), ?_⟩
  rintro (_ | _ | (x | i))
  · simp
  · simp
  · have hx : old x.val ∈ List.ofFn old := List.mem_ofFn.mpr ⟨x.val, rfl⟩
    exact List.mem_cons_of_mem _ (List.mem_cons_of_mem _ (List.mem_append_left tips
      (by simpa only [old, dif_pos x.property] using hx)))
  · have hi : tip i ∈ tips := List.mem_ofFn.mpr ⟨i, rfl⟩
    exact List.mem_cons_of_mem _ (List.mem_cons_of_mem _ (List.mem_append_right _ hi))

/-- A selected vertex has a live ancestor at zero, since the old parent
strictly decreases along every step from a non-root vertex. -/
theorem live_zero {N m : Nat} (p : Fin (N+1) → Fin (N+1))
    (t : Fin m → Fin (N+1)) (earlier : ∀ v, v ≠ 0 → p v < v) (first : Fin m) :
    Live p t 0 := by
  have climb (k : Nat) : ∀ v : Fin (N+1), v.val = k → Live p t v → Live p t 0 := by
    induction k using Nat.strongRecOn with
    | ind k ih =>
      intro v hv live
      by_cases root : v = 0
      · exact root ▸ live
      · have smaller : (p v).val < k := hv ▸ earlier v root
        exact ih (p v).val smaller (p v) rfl (Live.up live root)
  exact climb (t first).val (t first) rfl (Live.tip first)

/-- The constructor that derived liveness supplies an actual child. A selected
old vertex gains an indexed tip. Every other live vertex has a live old child. -/
private theorem live_has_child {N m : Nat} (p : Fin (N+1) → Fin (N+1))
    (t : Fin m → Fin (N+1)) (x : Fin (N+1)) (h : Live p t x) :
    ∃ w : Vertex p t, w ≠ none ∧ parent p t w = some (some (.inl ⟨x, h⟩)) := by
  cases h with
  | tip i => exact ⟨tip i, by simp [tip], rfl⟩
  | @up y hy hn =>
    exact ⟨some (some (.inl ⟨y, hy⟩)), by simp, by simp [parent, hn]⟩

/-- For nonempty indexed samples, precisely the new row-indexed vertices
are leaves, even when several selections designate the same old vertex. -/
theorem terminals {N m : Nat} (p : Fin (N+1) → Fin (N+1))
    (t : Fin m → Fin (N+1)) (earlier : ∀ v, v ≠ 0 → p v < v)
    (first : Fin m) (v : Vertex p t) :
    (∀ w, w ≠ none → parent p t w ≠ v) ↔ ∃ i, v = tip i := by
  constructor
  · intro h
    rcases v with _ | _ | (x | i)
    · exact False.elim (h (some none) (by simp) rfl)
    · let root : {x // Live p t x} := ⟨0, live_zero p t earlier first⟩
      exact False.elim (h (some (some (.inl root))) (by simp) (by simp [parent, root]))
    · obtain ⟨w, hn, hw⟩ := live_has_child p t x.val x.property
      exact False.elim (h w hn hw)
    · exact ⟨i, rfl⟩
  · rintro ⟨i, rfl⟩ w _
    rcases w with _ | _ | (x | j)
    · simp [parent, tip]
    · simp [parent, tip]
    · by_cases h : x.val = 0 <;> simp [parent, tip, h]
    · simp [parent, tip]

/-- A strictly increasing rank; gaps in the old vertex numbering are harmless. -/
def depth {N m : Nat} (p : Fin (N+1) → Fin (N+1)) (t : Fin m → Fin (N+1)) :
    Vertex p t → Nat
  | none => 0
  | some none => 1
  | some (some (.inl x)) => x.val.val + 2
  | some (some (.inr i)) => (t i).val + 3

theorem decreases {N m : Nat} (p : Fin (N+1) → Fin (N+1))
    (t : Fin m → Fin (N+1)) (earlier : ∀ v, v ≠ 0 → p v < v) :
    ∀ v, v ≠ none → depth p t (parent p t v) < depth p t v := by
  rintro (_ | _ | (x | i)) h
  · exact False.elim (h rfl)
  · exact Nat.zero_lt_succ 0
  · by_cases root : x.val = 0
    · simp [parent, depth, root]
    · have hlt : (p x.val).val < x.val.val := earlier x.val root
      simpa only [parent, dif_neg root, depth] using Nat.add_lt_add_right hlt 2
  · exact Nat.lt_succ_self _

end DolloLive

namespace DolloLive
open DolloOriginal DolloWordBridge

/-- A coordinate is retained if positive anywhere on the chosen ancestral paths. -/
def Kept {m n N : Nat} (p : Fin (N+1) → Fin (N+1)) (t : Fin m → Fin (N+1))
    (s : Fin (N+1) → Fin n → Bool) (j : Fin n) : Prop :=
  ∃ v, Live p t v ∧ s v j = true

/-- Reintroduce missing gains on a common stem before the old zero root. -/
noncomputable def label {m n N : Nat} (p : Fin (N+1) → Fin (N+1)) (t : Fin m → Fin (N+1))
    (s : Fin (N+1) → Fin n → Bool) : Vertex p t → Fin n → Bool := by
  classical
  exact fun v j => match v with
    | none => false
    | some none => if Kept p t s j then false else true
    | some (some (.inl w)) => s w.val j
    | some (some (.inr i)) => s (t i) j

theorem gain_in_live {m n N : Nat} {p : Fin (N+1) → Fin (N+1)} {t : Fin m → Fin (N+1)}
    {s : Fin (N+1) → Fin n → Bool} {j : Fin n} (earlier : ∀ v, v ≠ 0 → p v < v)
    (zero : ∀ c, s 0 c = false) (hk : Kept p t s j) :
    ∃ v, Live p t v ∧ v ≠ 0 ∧ s (p v) j = false ∧ s v j = true := by
  obtain ⟨u, hu, pos⟩ := hk
  suffices h : ∀ k, ∀ v : Fin (N+1), v.val = k → Live p t v → s v j = true →
      ∃ w, Live p t w ∧ w ≠ 0 ∧ s (p w) j = false ∧ s w j = true from h _ u rfl hu pos
  intro k
  induction k using Nat.strongRecOn with
  | ind k ih =>
    intro v hv live positive
    have nz : v ≠ 0 := fun eq => by simp [eq, zero] at positive
    cases e : s (p v) j with
    | false => exact ⟨v, live, nz, e, positive⟩
    | true => exact ih (p v).val (hv ▸ earlier v nz) (p v) rfl (Live.up live nz) e

theorem kept_event {m n N : Nat} {p : Fin (N+1) → Fin (N+1)} {t : Fin m → Fin (N+1)}
    {s : Fin (N+1) → Fin n → Bool} {j : Fin n} (zero : ∀ c, s 0 c = false)
    (hk : Kept p t s j) (v : Vertex p t) {a b : Bool} (hab : a ≠ b)
    (hv : v ≠ none) (ha : label p t s (parent p t v) j = a) (hb : label p t s v j = b) :
    ∃ u : {w // Live p t w}, v = some (some (.inl u)) ∧
      u.val ≠ 0 ∧ s (p u.val) j = a ∧ s u.val j = b := by
  classical
  rcases v with _ | (_ | (u | i))
  · contradiction
  · simp [label, parent, hk] at ha hb
    exact False.elim (hab (ha.trans hb.symm))
  · by_cases e : u.val = 0
    · simp [label, parent, e, zero, hk] at ha hb
      exact False.elim (hab (ha.trans hb.symm))
    · exact ⟨u, rfl, e, by simpa [parent, e, label] using ha, hb⟩
  · exact False.elim (hab (ha.symm.trans hb))

theorem not_kept {m n N : Nat} {p : Fin (N+1) → Fin (N+1)} {t : Fin m → Fin (N+1)}
    {s : Fin (N+1) → Fin n → Bool} {j : Fin n} (hk : ¬ Kept p t s j) (v : Vertex p t) :
    label p t s v j = true ↔ v = some none := by
  classical
  rcases v with _ | (_ | (u | i))
  · simp [label]
  · simp [label, hk]
  · exact ⟨fun h => False.elim (hk ⟨u.val, u.property, h⟩), fun h => nomatch h⟩
  · exact ⟨fun h => False.elim (hk ⟨t i, Live.tip i, h⟩), fun h => nomatch h⟩

theorem stem_child {m N : Nat} {p : Fin (N+1) → Fin (N+1)} {t : Fin m → Fin (N+1)}
    (v : Vertex p t) (h : parent p t v = some none) :
    ∃ u : {w // Live p t w}, v = some (some (.inl u)) ∧ u.val = 0 := by
  rcases v with _ | (_ | (u | i))
  · contradiction
  · contradiction
  · by_cases e : u.val = 0
    · exact ⟨u, rfl, e⟩
    · simp [parent,e] at h
  · simp [parent] at h

theorem live_gain {m n N : Nat} {rs : Rows} {p : Fin (N+1) → Fin (N+1)}
    (t : Fin m → Fin (N+1)) {s : Fin (N+1) → Fin n → Bool} (tree : IsPhylogeny n rs p s)
    (j : Fin n) :
    ∃ v, (v ≠ none ∧ label p t s (parent p t v) j = false ∧ label p t s v j = true) ∧
      ∀ w, (w ≠ none ∧ label p t s (parent p t w) j = false ∧ label p t s w j = true) → w = v := by
  by_cases hk : Kept p t s j
  · obtain ⟨v, live, nz, ha, hb⟩ := gain_in_live tree.1 tree.2.1 hk
    obtain ⟨g, _, uniq⟩ := tree.2.2.1 j
    refine ⟨some (some (.inl ⟨v,live⟩)), ⟨by simp, ?_, hb⟩, ?_⟩
    · simpa [parent, nz, label] using ha
    · rintro w ⟨nw, ca, cb⟩
      obtain ⟨u, rfl, he⟩ := kept_event tree.2.1 hk w (by decide : false ≠ true) nw ca cb
      have e : u = (⟨v,live⟩ : {v // Live p t v}) :=
        Subtype.ext ((uniq _ he).trans (uniq _ ⟨nz,ha,hb⟩).symm)
      rw [e]
  · exact ⟨some none, ⟨by simp, rfl, (not_kept hk _).mpr rfl⟩,
      fun w h => (not_kept hk w).mp h.2.2⟩

theorem live_loss {m n N : Nat} {rs : Rows} {p : Fin (N+1) → Fin (N+1)}
    (t : Fin m → Fin (N+1)) {s : Fin (N+1) → Fin n → Bool} (tree : IsPhylogeny n rs p s)
    (j : Fin n) (v w : Vertex p t) (nv : v ≠ none) (nw : w ≠ none)
    (va : label p t s (parent p t v) j = true) (vb : label p t s v j = false)
    (wa : label p t s (parent p t w) j = true) (wb : label p t s w j = false) : v = w := by
  by_cases hk : Kept p t s j
  · obtain ⟨a, rfl, na, ha, hb⟩ := kept_event tree.2.1 hk v (by decide : true ≠ false) nv va vb
    obtain ⟨b, rfl, nb, hc, hd⟩ := kept_event tree.2.1 hk w (by decide : true ≠ false) nw wa wb
    have e : a = b := Subtype.ext (tree.2.2.2.1 j _ _ na nb ha hb hc hd)
    rw [e]
  · obtain ⟨a, rfl, ea⟩ := stem_child v ((not_kept hk _).mp va)
    obtain ⟨b, rfl, eb⟩ := stem_child w ((not_kept hk _).mp wa)
    have e : a = b := Subtype.ext (ea.trans eb.symm)
    rw [e]

end DolloLive

namespace DolloBridge
open DolloWordBridge DolloOriginal DolloLive DolloIndexedTips DolloZeroRows DolloRenumber

/-- Choose one occurrence of each indexed row, prune the other branches,
and attach a new tip per index. Missing positive states share a two-edge stem. -/
theorem old_to_numbered {m n : Nat} (B : Cells m n) (h : OneDollo (rows B)) :
    Numbered B := by
  obtain ⟨first, N, p, state, t, old, lab⟩ := old_pick B h
  obtain ⟨xs, all⟩ := covered p t
  apply DolloCover.numbered_of_cover B xs all none (parent p t) (depth p t) (label p t state)
    (decreases p t old.1) (fun _ => rfl) (live_gain t old) (live_loss t old)
  refine indexedLeavesOfTips _ tip _ B (terminals p t old.1 first) ?_ lab
  intro i j e
  exact Sum.inr.inj (Option.some.inj (Option.some.inj e))

theorem matrix_iff {m n : Nat} (B : Cells m n) :
    OneDollo (rows B) ↔ HasPersistentPhylogeny B :=
  (Iff.intro (old_to_numbered B) (numbered_to_old B)).trans (numbered_iff B)

/-- Word language from the unary dimensions and row-major payload in #1165. -/
def language (xs : Word) : Prop :=
  ∃ m n, ∃ B : Cells m n, encode B = xs ∧ HasPersistentPhylogeny B

theorem word_iff (xs : Word) : OneDollo (toRows xs) ↔ language xs :=
  transport OneDollo (fun _ _ => HasPersistentPhylogeny) DolloOriginal.empty
    (fun _ _ => matrix_iff) xs

/-- Any correct decision procedure on row lists gives a correct classifier
on all binary words, including words that are not matrix encodings. -/
theorem transfer (accept : Rows → Bool)
    (correct : ∀ rs, OneDollo rs ↔ accept rs = true) (xs : Word) :
    accept (toRows xs) = true ↔ language xs :=
  (correct _).symm.trans (word_iff xs)

theorem malformed (xs : Word) (h : parse xs = none) : ¬ language xs := by
  rw [← word_iff, toRows, h]
  exact DolloOriginal.empty

example : toRows [true, true, false, false] = [[], []] := rfl
example : toRows [true, true, false, true, false, true, true] = [[true], [true]] := rfl
example : toRows [true, false, false, true] = [] := rfl
example : toRows [true, false, true, false] = [] := rfl

end DolloBridge
```

## DolloTM2.lean

```lean
import Mathlib.Computability.TuringMachine.StackTuringMachine
import DolloBridge

/-!
Six stacks and seven labels for the 1-Dollo word conversion.
Replay with the pinned definitions as described in the accompanying note.
A register value of none means an empty stack after a read. The value
some none can hold a row delimiter. A jump resets the register.
-/
set_option autoImplicit false
namespace DolloWordBridge.Stack
open Turing.TM2

inductive Slot where
  | source | left | quota | used | buffer | destination
  deriving DecidableEq

inductive Label where
  | height | width | startRow | readBit | restore | commit | wipe
  deriving DecidableEq

def alphabet : Slot → Type
  | .source => Bool
  | .left | .quota | .used => Unit
  | .buffer | .destination => Option Bool

abbrev Reg := Option (Option Bool)
abbrev Code := Stmt alphabet Label Reg
abbrev State := Cfg alphabet Label Reg

def go (l : Label) : Code := .load (fun _ => none) (.goto (fun _ => l))
def stop : Code := .load (fun _ => none) .halt

def testPop (s : Slot) (yes no : Code) : Code :=
  .pop s (fun _ x => x.map (fun _ => none)) (.branch Option.isSome yes no)

def getChar (yes no : Code) : Code :=
  .pop .source (fun _ x => x.map some) (.branch Option.isSome yes no)

def program : Label → Code
  | .height => getChar
      (.branch (fun v => (v.getD none).getD false)
        (.push .left (fun _ => ()) (go .height)) (go .width)) (go .wipe)
  | .width => getChar
      (.branch (fun v => (v.getD none).getD false)
        (.push .quota (fun _ => ()) (go .width)) (go .startRow)) (go .wipe)
  | .startRow => testPop .left (go .readBit)
      (.peek .source (fun _ x => x.map some)
        (.branch Option.isSome (go .wipe) (go .commit)))
  | .readBit => testPop .quota
      (getChar (.push .buffer (fun v => v.getD none)
        (.push .used (fun _ => ()) (go .readBit)))
        (.push .quota (fun _ => ()) (go .wipe)))
      (.push .buffer (fun _ => none) (go .restore))
  | .restore => testPop .used (.push .quota (fun _ => ()) (go .restore)) (go .startRow)
  | .commit => testPop .quota (go .commit)
      (.pop .buffer (fun _ x => x)
        (.branch Option.isSome (.push .destination (fun v => v.getD none) (go .commit)) stop))
  | .wipe => testPop .source (go .wipe)
      (testPop .left (go .wipe) (testPop .quota (go .wipe)
        (testPop .used (go .wipe) (testPop .buffer (go .wipe) stop))))

def state (l : Option Label) (xs : Word) (m n j : Nat) (rev out : Tape) : State where
  l := l
  var := none
  stk
    | .source => xs
    | .left => List.replicate m ()
    | .quota => List.replicate n ()
    | .used => List.replicate j ()
    | .buffer => rev
    | .destination => out

def embed : Config → State
  | .height xs m => state (some .height) xs m 0 0 [] []
  | .width xs m n => state (some .width) xs m n 0 [] []
  | .startRow xs m n acc => state (some .startRow) xs m n 0 acc []
  | .readBit xs m n j acc => state (some .readBit) xs m n j acc []
  | .restore xs m n j acc => state (some .restore) xs m n j acc []
  | .commit n acc out => state (some .commit) [] 0 n 0 acc out
  | .wipe xs m n j acc => state (some .wipe) xs m n j acc []
  | .halt out => state none [] 0 0 0 [] out

theorem state_ext {u v : State} (hl : u.l = v.l) (hv : u.var = v.var)
    (hs : ∀ k, u.stk k = v.stk k) : u = v := by
  cases u
  cases v
  simp only [Cfg.mk.injEq]
  exact ⟨hl, hv, funext hs⟩

set_option maxHeartbeats 2500000 in
theorem one_step (s : Config) :
    Turing.TM2.step program (embed s) = some (embed (DolloWordBridge.step s)) ∨
      ∃ out, s = Config.halt out := by
  unfold DolloWordBridge.step
  split
  all_goals first
    | right; exact ⟨_, rfl⟩
    | left; apply congrArg some; apply state_ext
  all_goals first | rfl | intro k; cases k <;> rfl

end DolloWordBridge.Stack

namespace DolloWordBridge.Stack

def advance : Nat → Option State → Option State
  | 0, s => s
  | t+1, s => advance t (s.bind (Turing.TM2.step program))

theorem bounded (fuel : Nat) (s : Config) (h : credit s ≤ fuel) :
    ∃ t, t ≤ fuel ∧ advance t (some (embed s)) = some (embed (.halt (result s))) := by
  induction fuel generalizing s with
  | zero =>
    rcases progress s with lt | ⟨out,rfl⟩
    · omega
    · exact ⟨0, Nat.le_refl _, rfl⟩
  | succ t ih =>
    rcases progress s with lt | ⟨out,rfl⟩
    · obtain ⟨k, hk, last⟩ := ih (DolloWordBridge.step s) (by omega)
      rcases one_step s with hs | ⟨out,rfl⟩
      · refine ⟨k+1, Nat.succ_le_succ hk, ?_⟩
        change advance k (Turing.TM2.step program (embed s)) = _
        rw [hs, invariant s]
        exact last
      · simp [DolloWordBridge.step] at lt
    · exact ⟨0, Nat.zero_le _, rfl⟩

/-- A full run, including final register reset and empty work stacks. -/
theorem machine (xs : Word) :
    ∃ t, t ≤ 10*xs.length + 4 ∧
      advance t (some (state (some .height) xs 0 0 0 [] [])) =
        some (state none [] 0 0 0 [] (encodeRows (toRows xs))) := by
  have h := bounded (10*xs.length+4) (.height xs 0) (by simp [credit])
  rw [initial_result] at h
  exact h

end DolloWordBridge.Stack


namespace DolloBridge
open DolloWordBridge DolloWordBridge.Stack

/-- The machine returns exactly the old encoding of a row instance
with the truth value of the given binary word, even on malformed inputs. -/
theorem reduction (xs : Word) :
    ∃ rs : Rows, (DolloOriginal.OneDollo rs ↔ language xs) ∧
      ∃ t, t ≤ 10*xs.length + 4 ∧
        advance t (some (state (some .height) xs 0 0 0 [] [])) =
          some (state none [] 0 0 0 [] (encodeRows rs)) :=
  ⟨toRows xs, word_iff xs, machine xs⟩

end DolloBridge
```

## DolloMachineTests.lean

```lean
import DolloTM2

/-!
Executable controls for the input converter. Compute expected row offsets
directly from the dimensions and compare the actual stack output on every
binary word of length at most 13. Keep evaluation separate from the proofs.
-/
namespace DolloMachineTests
open DolloWordBridge DolloWordBridge.Stack
def readBack : Nat → State → Option Tape
  | 0, _ => none
  | t+1, s =>
    match Turing.TM2.step program s with
    | none => some (s.stk .destination)
    | some s' => readBack t s'

def expected (xs : Word) : Tape :=
  let m := (xs.takeWhile id).length
  let n := ((xs.drop (m+1)).takeWhile id).length
  if xs.length == m+n+2+m*n then
    (List.range m).flatMap fun i =>
      ((List.range n).map fun j => xs[m+n+2+i*n+j]?) ++ [none]
  else []

def visit : Nat → Word → Nat
  | depth, xs =>
    let test := readBack (10 * xs.length + 5) (state (some .height) xs 0 0 0 [] [])
    let a := if test == some (expected xs) then 1 else 0
    match depth with
    | 0 => a
    | d+1 => a + visit d (false :: xs) + visit d (true :: xs)

#eval visit 13 []
end DolloMachineTests
```

## verify_dollo_bridge.py

```python
"""Replay the Lean proofs offline, using a pinned Mathlib source checkout.

Pass the root of Mathlib or a directory containing only the required two
source files at their normal paths. No Mathlib build or network is used.
"""
import argparse
import hashlib
from pathlib import Path
import re
import subprocess
import tempfile

ROOT = Path(__file__).resolve().parent
ALLOWED = {"propext", "Classical.choice", "Quot.sound"}
CHECK = [
    "DolloWordBridge.parse_spec", "DolloWordBridge.linear_time",
    "DolloZeroRows.no_zero_rows", "DolloZeroRows.zero_columns_iff_positive_rows",
    "DolloRenumber.numbered_iff", "DolloBridge.old_to_numbered",
    "DolloBridge.matrix_iff", "DolloBridge.word_iff", "DolloBridge.transfer",
    "DolloBridge.malformed", "DolloWordBridge.Stack.one_step",
    "DolloWordBridge.Stack.machine", "DolloBridge.reduction",
]


def pinned(root, name, digest):
    data = (root / "Mathlib" / name).read_bytes()
    if hashlib.sha256(data).hexdigest() != digest:
        raise ValueError(f"Expected unchanged v4.33.1 source for {name}")
    return data.decode("utf-8").splitlines()


def lines(source, first, last):
    return "\n".join(source[first-1:last]) + "\n"


def reference(root):
    """Use the actual definition bodies, specializing the universes to Type."""
    fn = pinned(root, "Logic/Function/Basic.lean",
                "a7650db3e321020a1b6a72e606ac1535144725f8607181b9fc21be682204ce9e")
    tm = pinned(root, "Computability/TuringMachine/StackTuringMachine.lean",
                "7d71a8e1090b5fc5de0a68701fe80d4e67541f9ac0ca8f78a5146d7165f02334")
    return (
        lines(fn, 1, 5) +
        "namespace Function\nuniverse u v\n"
        "variable {α : Sort u} {β : α → Sort v} [DecidableEq α]\n" +
        lines(fn, 638, 639) +
        "end Function\nopen Function (update)\n" +
        lines(tm, 1, 5) +
        "namespace Turing.TM2\n"
        "variable {K : Type} (Γ : K → Type) (Λ : Type) (σ : Type)\n" +
        lines(tm, 127, 136) + lines(tm, 144, 150) +
        lines(tm, 155, 158) + lines(tm, 161, 173) +
        "end\nend Turing.TM2\n"
    )


def replay(root, lean):
    version = subprocess.check_output([lean, "--version"], text=True)
    print(version.strip(), flush=True)
    if "version 4.33.1," not in version:
        raise ValueError("Use Lean v4.33.1")
    flags = [lean, "-DautoImplicit=false", "-DrelaxedAutoImplicit=false",
             "-DwarningAsError=true"]
    bridge = ROOT / "DolloBridge.lean"
    subprocess.run(flags + [str(bridge)], check=True)
    main = (ROOT / "DolloTM2.lean").read_text()
    imports = "import Mathlib.Computability.TuringMachine.StackTuringMachine\nimport DolloBridge\n"
    if not main.startswith(imports):
        raise ValueError("Unexpected import block")
    src = bridge.read_text() + "\n" + reference(root) + main[len(imports):]
    tests = (ROOT / "DolloMachineTests.lean").read_text()
    if not tests.startswith("import DolloTM2\n"):
        raise ValueError("Unexpected control import")
    src += "\n" + tests.removeprefix("import DolloTM2\n")
    src += "".join(f"\n#print axioms {name}" for name in CHECK) + "\n"
    with tempfile.TemporaryDirectory() as tmp:
        combined = Path(tmp) / "Replay.lean"
        combined.write_text(src)
        result = subprocess.run(flags + [str(combined)], text=True, stdout=subprocess.PIPE)
        print(result.stdout, end="")
        result.check_returncode()
    if "16383" not in result.stdout.splitlines():
        raise RuntimeError("A short input disagreed with the direct decoder")
    for name in CHECK:
        pat = rf"'{re.escape(name)}' (?:depends on axioms: \[([^\]]*)\]|does not depend on any axioms)"
        match = re.search(pat, result.stdout)
        if not match:
            raise RuntimeError(f"No axiom report for {name}")
        axioms = {x.strip() for x in (match.group(1) or "").split(",") if x.strip()}
        if axioms - ALLOWED:
            raise ValueError(f"Unexpected axioms for {name} {axioms - ALLOWED}")
    print(f"Passed {len(CHECK)} axiom checks using the pinned source excerpts.")


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("mathlib", type=Path)
    parser.add_argument("--lean", default="lean")
    args = parser.parse_args()
    replay(args.mathlib, args.lean)
```
