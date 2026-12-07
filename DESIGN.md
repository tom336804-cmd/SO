# Design notes

The engine represents each side separately.
Men and kings use one shared occupancy mask.

Captures are detected before quiet moves.
Every legal capture sequence is generated.

Move records contain start and landing squares.
They also contain the captured mask.

Search uses iterative deepening.
The depth limit is fixed before a move starts.
A node bank limits the complete trial.
No branch reads a wall clock.

Principal variation search supplies the first bound.

Forced captures extend the tactical horizon.
Single replies extend selected search lines.

Move ordering starts with the table move.
Captures are ranked by material removed.
Kings count higher than men in that order.
History and killer moves break remaining ties.

The evaluator is split into four phases.
The network is evaluated from both perspectives.

Delta coding reduces adjacent weight entropy.
Clipped products approximate the hidden units.

Material is the dominant evaluation term.
Square terms reward central control.
Back-rank men preserve defensive structure.
Late phases increase the value of promotion.

Contempt varies with the opponent level.
Unhandicapped games avoid passive draws.
Piece-odds games prefer safe drawing lines.

The trial node bank prevents clock overrun.
Budgets depend only on served game data.

The root move is checked against the served list.
An invalid search result cannot be sent.
The protocol keeps one HTTP connection.
The process exits when the environment reports done.
