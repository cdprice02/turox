# turox

A chess engine. This glossary holds only terms turox uses in a way the chess
programming literature doesn't; standard chess vocabulary (perft, quiescence,
pseudo-legal, en passant, magic bitboards, SPRT) belongs to that literature,
not here.

## Language

**Naive reference**:
A second, deliberately slow implementation of some logic, kept alongside a
fast one purely so a property test can assert the two agree. Built by
copy-make or direct recomputation rather than any of the fast path's
precomputed structure (pin sets, magic tables, incremental state), so it
stays obviously correct by inspection even as the fast path gets cleverer.
Never deleted once the fast path lands; deleting it would remove the fast
path's only independent check.
Shares no *reasoning* with the thing it checks: not the walk, not the order of
cases, not the dispatch. It may share *magnitudes*, and for a tuned weight it
should: a number self-play chose has no independent truth to check against, so
a second copy of it only ever tests that someone updated both, and turns every
retune into a two-place edit. What a weight is worth is pinned separately, by
structure rather than by transcription.
_Avoid_: Oracle (used for the reference itself elsewhere in chess literature,
but ambiguous here with "TT/eval oracle"), slow path, reference implementation
(too generic; "naive" is the load-bearing word).

**Survivor**:
A mutant that no test anywhere in the workspace catches. Narrower than the
mutation-testing literature's usage in two ways. Every mutant is tested
against the whole workspace's suite, so a survivor in one crate is a gap the
other crates' tests do not close either. And a timeout is not a survivor: it
is counted beside survivors, since both mean the file owes a test, but a
mutant that hangs the suite has been neither caught nor missed.
A survivor that no input can distinguish from the original is an equivalent
mutant, the literature's term, and is not a gap. What separates the two is
whether some input makes the mutant and the original disagree, and whether
control flow lets that input reach the mutated line.
_Avoid_: Missed (the mutation tool's outcome label, fine when quoting its
output but not the name of the concept), live mutant.

**Session**:
The long-lived, stateful loop in `uci::session::run` that owns `Board`,
move history, and the transposition table for an entire game, across
every `go` command it receives. `Search` is deliberately rebuilt fresh
on every `go` and holds none of that state itself; the session creates
the transposition table and history once and threads them into each
`Search` call, so a transposition found during one `go` is still visible
during the next. See
`docs/adr/0001-transposition-table-owned-by-session-not-search.md`.
_Avoid_: engine loop, game loop (session is the codebase's own name for
this piece)

**Bounded path-dependence**:
The transposition table's accepted, tracked correctness gap: an entry is
keyed on board state alone, with no record of the path that reached it,
so the same position can score differently depending on whether a draw
(by repetition or the fifty-move clock) was reachable from an ancestor
along one path but not another. Wider than graph history interaction,
the term from the chess-programming literature that covers only the
repetition case; turox's term also covers the fifty-move clock sharing
an entry across two paths at different distances from the clock. Written
down as an ADR because the acceptance has an expiry date: the gap is
invisible at the engine's current strength and will stop being invisible
as search gets deeper and stronger. See
`docs/adr/0002-accept-bounded-path-dependence-in-the-transposition-table.md`.
_Avoid_: graph history interaction, GHI (narrower published term; covers
only the repetition half of what turox tracks under this name)

**Evaluation term**:
A signed centipawn contribution summed into the `Tapered` (mg/eg) accumulator
before `phase::interpolate` blends it into a single `Score`. Material, piece-
square tables, pawn structure, and king safety are evaluation terms.
_Avoid_: Scale factor (a different mechanism, applied after blending rather
than summed before it).

**Scale factor**:
A multiplier applied to the already-interpolated `Score`, not summed into the
tapered accumulator. Represents a material balance whose winnability the
piece-square tables can't express: PSTs judge where pieces stand, not whether
the position can be converted at all. A scale factor of zero marks a known
draw (a material balance that is a draw under the rules regardless of
placement, e.g. KNK); a fractional scale factor marks a heuristically
unwinnable-but-not-drawn balance (e.g. opposite-coloured bishops).
_Avoid_: Evaluation term, endgame term.

**Opening book**:
A precomputed table, keyed on `board::zobrist`'s hash, mapping a position to
one or more known-good moves, built offline by a generator from a database of
strong human games and shipped as a checked-in binary asset. Consulted by
`Session` before a `go` reaches `Search`, not inside `Search` itself: a book
hit is a bypass of search, not an input to it. Own format, not Polyglot,
specifically because it reuses this engine's existing Zobrist hash rather
than Polyglot's separate 781-number scheme and its own castling-move
encoding convention.
_Avoid_: Opening database (ambiguous with the source PGN data the generator
reads from, which is not itself the book).

**Book hit** / **out-of-book**:
A book hit is a position `Session` finds in the loaded opening book; it
answers instantly with a weighted-random choice among that position's
book moves and never invokes `Search`. Out-of-book is every other
position, which falls through to `Search` exactly as it does today.
_Avoid_: In book/in-book (adjective form reads ambiguously next to
"in-book position"; "book hit" is the noun this codebase uses for the
event).

**Move-identical**:
The property a refactor claims: two builds report the same node count *and*
the same principal variation at every depth of the fixed position set
`tools/treeshape/measure.py` searches. Node counts alone are not the property,
because an inverted or reordered comparison walks the same tree, counts the
same nodes, and returns a different move; the principal variation is what
makes a changed conclusion visible. Says nothing about speed, which is
measured separately and is allowed to differ: "move-identical but slower" is a
real and useful verdict.
_Avoid_: Behavior-preserving (reads as covering timing too, which this
deliberately excludes), equivalent, no-op.

**Attempt** / **iteration**:
An iteration is one depth of iterative deepening, the standard meaning. An
attempt is one search of the root at that depth with one window. An iteration is
usually exactly one attempt, and is more than one when the score came back
outside the window it was given and the root was searched again with a wider
one.
The two come apart in three places, which is why they are named separately.
What an iteration cost means every attempt it made, since that is the time the
clock actually lost, and the growth estimate that decides whether to start the
next iteration reads that total. What an iteration *found* comes only from the
attempt that landed inside its window: the score, the principal variation, and
the hint the next iteration orders by. And the move ordering tables are moved
only by a landed attempt, because a result that escaped its window is a fact
about the window rather than about any move.
_Avoid_: Re-search (taken, and at a different level: principal variation search
re-searches a single move whose null-window probe beat alpha, where this repeats
the whole root), pass, retry.

**Termination marker** / **Result tag**:
The two places a PGN game states its outcome: the marker (`1-0`, `0-1`,
`1/2-1/2`, `*`) that ends the movetext, and the `Result` tag in the header.
Exporters write them independently, so a file can carry both and have them
disagree, and `PgnGame` keeps both rather than trusting one. A missing marker
means the input ended or the next game began first; a missing or unrecognised
tag reads as unknown.
_Avoid_: Result (alone, since it names either), outcome.
