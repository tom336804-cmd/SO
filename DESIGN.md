# Design notes

The engine represents each side separately.
Men and kings use one shared occupancy mask.
The board omits the four light-square ghost bits.
Move generation therefore works on dense masks.

Captures are detected before quiet moves.
Every legal capture sequence is generated.
A continuing jump must use the same piece.
Crowning ends that move immediately.

Move records contain start and landing squares.
They also contain the captured mask.
This makes root verification inexpensive.
The environment's legal list remains authoritative.

Search uses iterative deepening.
The depth limit is fixed before a move starts.
A node bank limits the complete trial.
No branch reads a wall clock.

Principal variation search supplies the first bound.
Null-window probes test later siblings.
Promising probes are searched again.
Transposition entries store depth and bounds.

Forced captures extend the tactical horizon.
Single replies extend selected search lines.
Mate scores are normalized by ply.
Transpositions therefore preserve exact scores.

Move ordering starts with the table move.
Captures are ranked by material removed.
Kings count higher than men in that order.
History and killer moves break remaining ties.

The evaluator is split into four phases.
Early, middle, late, and sparse states differ.
Each phase keeps a compact pair network.
The network is evaluated from both perspectives.

Signed bytes keep the packed model small.
Delta coding reduces adjacent weight entropy.
Clipped products approximate the hidden units.
Integer arithmetic makes replay deterministic.

Material is the dominant evaluation term.
Square terms reward central control.
Back-rank men preserve defensive structure.
Late phases increase the value of promotion.

Contempt varies with the opponent level.
Unhandicapped games avoid passive draws.
Piece-odds games prefer safe drawing lines.
The choice depends only on served game data.

The trial node bank prevents clock overrun.
Game count and remaining games set each move budget.
Budget reductions are deterministic.
No move depends on measured elapsed time.

The root move is checked against the served list.
An invalid search result cannot be sent.
The protocol keeps one HTTP connection.
The process exits when the environment reports done.
