_Full UCI protocol description at http://wbec-ridderkerk.nl/html/UCIProtocol.html_

# Standard commands

## `quit`

Quit the program as soon as possible.

## `uci`

Tell the engine to use the UCI (universal chess interface).  
This will be sent once, by a GUI, as a first command after the program boots to tell the engine to switch to UCI mode.  
After receiving the `uci` command the engine will identify itself with the `id` command and send the `option` commands to tell the GUI which engine settings the engine supports.  
After that, the engine will send `uciok` to acknowledge the UCI mode.  
If no `uciok` is sent within a certain time period, the engine task will be killed by the GUI.

<details>
  <summary>Example</summary>

  ```text
  > uci
  id name Pikafish 2023-03-05
  id author the Pikafish developers (see AUTHORS file)
  
  option name Debug Log File type string default
  option name Threads type spin default 1 min 1 max 1024
  option name Hash type spin default 16 min 1 max 33554432
  option name Clear Hash type button
  option name Ponder type check default false
  option name MultiPV type spin default 1 min 1 max 500
  option name Skill Level type spin default 20 min 0 max 20
  option name Move Overhead type spin default 10 min 0 max 5000
  option name Slow Mover type spin default 100 min 10 max 1000
  option name nodestime type spin default 0 min 0 max 10000
  option name Sixty Move Rule type check default true
  option name Mate Threat Depth type spin default 1 min 0 max 10
  option name Repetition Fold type combo default RootThreeFold var TwoFold var RootThreeFold var ThreeFold
  option name Repetition Rule type combo default AsianRule var AsianRule var ChineseRule
  option name UCI_LimitStrength type check default false
  option name UCI_Elo type spin default 1350 min 1350 max 2850
  option name UCI_WDLCentipawn type check default true
  option name UCI_ShowWDL type check default false
  option name EvalFile type string default pikafish.nnue
  uciok
  ```
</details>

## `setoption`

Usage: `setoption name <id> [value <x>]`  

This is sent to the engine when the user wants to change the internal parameters of the engine. For the `button` type no value is needed.  
One string will be sent for each parameter and this will only be sent when the engine is waiting.  

Examples:
```
> setoption name Threads value 6
> setoption name EvalFile value pikafish.nnue
> setoption name UCI_ShowWDL value true
> setoption name Clear Hash
```

List of options:

  * `Debug Log File` `type string default`  
    Write all communication to and from the engine into a text file.

  * `Threads` `type spin default 1 min 1 max 1024`  
    The number of CPU threads used for searching a position. For best performance, set this equal to the number of CPU cores available.

  * `Hash` `type spin default 16 min 1 max 33554432`  
    The size of the hash table in MB. It is recommended to set Hash after setting Threads.

  * `Clear Hash` `type button`  
    Clear the hash table.

  * `Ponder` `type check default false`  
    Let Stockfish ponder its next move while the opponent is thinking.

  * `MultiPV` `type spin default 1 min 1 max 500`  
    Output the N best lines (principal variations, PVs) when searching.
    Leave at 1 for the best performance.

  * `Skill Level` `type spin default 20 min 0 max 20`  
    Lower the `Skill Level` in order to make Pikafish play weaker (see also `UCI_LimitStrength`).
    Internally, MultiPV is enabled, and with a certain probability depending on the `Skill Level`, a weaker move will be played.

  * `Move Overhead` `type spin default 10 min 0 max 5000`  
    Assume a time delay of x ms due to network and GUI overheads. This is useful to avoid losses on time in those cases.

  * `Slow Mover` `type spin default 100 min 10 max 1000`  
    Lower values will make Stockfish take less time in games, higher values will make it think longer.

  * `nodestime` `type spin default 0 min 0 max 10000`  
    Tells the engine to use nodes searched instead of wall time to account for elapsed time. Useful for engine testing.

  * `Sixty Move Rule` `type check default true`
    Enable sixty move rule in gameplay.

  * `Mate Threat Depth` `type spin default 1 min 0 max 10`
    When `ChineseRule` is selected as the `Repetition Rule`, how many moves at most one needs to make to get a mate in the mate threat. The higher the value, the lower the speed.
    Especially, if this option is set to 0, then allow mate threat in `ChineseRule`.

  * `Repetition Fold` `type combo default RootThreeFold var TwoFold var RootThreeFold var ThreeFold`
    Choose the fold rule to be used. `ThreeFold` means three fold everywhere. `RootThreeFold` means three fold at Root, two fold in search. `TwoFold` means two fold everywhere.
    For ELO compare: `TwoFold > RootThreeFold > ThreeFold`.
    For score accuracy compare: `ThreeFold > RootThreeFold > TwoFold`.

  * `Repetition Rule` `type combo default AsianRule var AsianRule var ChineseRule`
    Choose to use `AsianRule` or `ChineseRule` to deal with repetitions. Note that `ChineseRule` is not recommended to use unless you are analyzing positions, it will lose massive ELO in actual gameplay.

  * `UCI_LimitStrength` `type check default false`  
    Enable weaker play aiming for an Elo rating as set by `UCI_Elo`. This option overrides `Skill Level`.

  * `UCI_Elo` `type spin default 1350 min 1350 max 2850`  
    If enabled by UCI_LimitStrength, aim for an engine strength of the given Elo.
    This Elo rating has been calibrated at a time control of 60s+0.6s and anchored to CCRL 40/4.

  * `UCI_ShowWDL` `type check default false`  
    If enabled, show approximate WDL statistics as part of the engine output.
    These WDL numbers model expected game outcomes for a given evaluation and game ply for engine self-play at fishtest LTC conditions (60+0.6s per game).

  * `EvalFile` `type string default pikafish.nnue`  
    The name of the file of the NNUE evaluation parameters. Depending on the GUI the filename might have to include the full path to the folder/directory that contains the file. Other locations, such as the directory that contains the binary and the working directory, are also searched.

## `position`

Usage: `position [fen <fenstring> | startpos ]  moves <move1> .... <movei>`

Set up the position described in `fenstring`.  
If the game was played from the start position the string `startpos` must be sent.  
_Note: If this position is from a different game than the last position sent to the engine, the GUI should have sent a `ucinewgame` in between._

Examples:
```
> position startpos
> position fen rnbakabnr/9/1c5c1/p1p1p1p1p/9/9/P1P1P1P1P/1C5C1/9/RNBAKABNR w - - 0 1
> position fen rnbakabnr/9/1c5c1/p1p1p1p1p/9/9/P1P1P1P1P/1C5C1/9/RNBAKABNR w - - 0 1 moves h2e2 h9g7 h0g2 g6g5 i0h0
```

## `ucinewgame`

This is sent to the engine when the next search (started with `position` and `go`) will be from a different game. This can be a new game the engine should play or a new game it should analyze but also the next position from a test suite with positions only.  
If the GUI hasn't sent a `ucinewgame` before the first `position` command, the engine won't expect any further `ucinewgame` commands as the GUI is probably not supporting the `ucinewgame` command.  
So the engine will not rely on this command even though all new GUIs should support it.  
As the engine's reaction to `ucinewgame` can take some time the GUI should always send `isready` after `ucinewgame` to wait for the engine to finish its operation. The engine will respond with `readyok`.

## `isready`

This is used to synchronize the engine with the GUI.  
When the GUI has sent a command or multiple commands that can take some time to complete, this command can be used to wait for the engine to be ready again or to ping the engine to find out if it is still alive.  
e.g. this should be sent after setting the path to the tablebases as this can take some time.  
This command is also required once, before the engine is asked to do any searching, to wait for the engine to finish initializing.  
This command will always be answered with `readyok` and can be sent also when the engine is calculating in which case the engine will also immediately answer with `readyok` without stopping the search.

## `go`

Start calculating on the current position set up with the `position` command.  
There are a number of parameters that can follow this command and all will be sent in the same string.  
If one parameter is not sent its value will be interpreted as it would not influence the search.  

Parameters:

  * `searchmoves <move1> .... <movei>`  
    Restrict search to these moves only.  
    Example: After `position startpos` and `go infinite searchmoves h2e2 h0g2` the engine will only search the two moves h2e2 and h0g2 in the initial position.

  * `ponder`  
    Start searching in pondering mode. It won't exit the search in ponder mode, even if it's mate!  
    This means that the last move sent in in the position string is the ponder move.  
    The engine can do what it wants to do, but after a `ponderhit` command it will execute the suggested move to ponder on.  
    This means that the ponder move sent by the GUI can be interpreted as a recommendation about which move to ponder.  
    However, if the engine decides to ponder on a different move, it won't display any mainlines as they are likely to be misinterpreted by the GUI because the GUI expects the engine to ponder on the suggested move.

  * `wtime <x>`  
    White has x ms left on the clock.

  * `btime <x>`  
    Black has x ms left on the clock.

  * `winc <x>`  
    White increment per move in ms if x > 0.

  * `binc <x>`  
    Black increment per move in ms if x > 0.

  * `movestogo <x>`  
    There are x moves to the next time control  
    _Note: this will only be sent if x > 0, if you don't get this and get the wtime and btime it's sudden death._

  * `depth <x>`  
    Search x plies only.

  * `nodes <x>`  
    Search x nodes only.

  * `mate <x>`  
    Search for a mate in x moves.

  * `movetime <x>`  
    Search exactly x ms.

  * `infinite`  
    Search until the `stop` command. Stockfish won't exit the search without being told so in this mode!

  * `perft <x>`  
    A debugging function to walk the move generation tree of strictly legal moves to count all the leaf nodes of a certain depth.

## `stop`

Stop calculating as soon as possible

## `ponderhit`

The user has played the expected move.  
This will be sent if the engine was told to ponder on the same move the user has played.  
The engine will continue searching but switch from pondering to normal search.

---

# Non-standard commands

## `bench`

This runs a standard search benchmark on a pre-selected assortment of positions. It prints the total combined nodes searched, as well as time taken. This command serves two primary purposes:

* it can be used as a basic nodes-per-second speed benchmark

* the total number of nodes searched can be used as a "signature" or "fingerprint" of the exact search algorithm version in the binary

The main utility of the nodecount signature is to ensure that, when testing possible new patches on Fishtest, the author and workers are working on the exact same code. It also can be used to verify which version or release you have locally. Each functional commit in the Pikafish commit history includes a standardized nodecount signature. (For example, the nodecount signature of [Pikafish 2023-03-05](https://github.com/official-stockfish/Stockfish/commit/876afdd3b610eebc402b478327d0838a4495b3a2) is 1146720.)

There are several parameters which can be used to tweak exactly what sort of benchmark is run:

Usage: `bench [ttSize] [threads] [limit] [fenFile] [limitType] [evalType]`

The standardized nodecount signature of a version is obtained using all default parameters.

_Note: All parameters are optional._

| Parameter   |  Type  |  Default  | Values                                           | Meaning                          |
|-------------|:------:|:---------:|--------------------------------------------------|----------------------------------|
| `ttSize`    | number |    `16`   |                                                  | Hash value                       |
| `threads`   | number |    `1`    |                                                  | Number of threads                |
| `limit`     | number |    `13`   |                                                  | The limit of `limitType`         |
| `fenFile`   | string | `default` | `default`, `current` or `[file path]`            | The positions used for the bench |
| `limitType` | string |  `depth`  | `depth`, `perft`, `nodes`, `movetime` or `eval`. | The type of limit                |
| `evalType`  | string |  `mixed`  | `mixed`, `classical` or `nnue`                   | The evaluation used              |

## `d`

Display the current position, with ASCII art and FEN.

<details>
  <summary>Example</summary>

  ```text
  > d

   +---+---+---+---+---+---+---+---+---+
   | r | n | b | a | k | a | b | n | r | 9
   +---+---+---+---+---+---+---+---+---+
   |   |   |   |   |   |   |   |   |   | 8
   +---+---+---+---+---+---+---+---+---+
   |   | c |   |   |   |   |   | c |   | 7
   +---+---+---+---+---+---+---+---+---+
   | p |   | p |   | p |   | p |   | p | 6
   +---+---+---+---+---+---+---+---+---+
   |   |   |   |   |   |   |   |   |   | 5
   +---+---+---+---+---+---+---+---+---+
   |   |   |   |   |   |   |   |   |   | 4
   +---+---+---+---+---+---+---+---+---+
   | P |   | P |   | P |   | P |   | P | 3
   +---+---+---+---+---+---+---+---+---+
   |   | C |   |   |   |   |   | C |   | 2
   +---+---+---+---+---+---+---+---+---+
   |   |   |   |   |   |   |   |   |   | 1
   +---+---+---+---+---+---+---+---+---+
   | R | N | B | A | K | A | B | N | R | 0
   +---+---+---+---+---+---+---+---+---+
     a   b   c   d   e   f   g   h   i
  
  Fen: rnbakabnr/9/1c5c1/p1p1p1p1p/9/9/P1P1P1P1P/1C5C1/9/RNBAKABNR w - - 0 1
  Key: FDA3193C470C785C
  Checkers:
  ```
</details>

## `eval`

Display the static evaluation of the current position.

<details>
  <summary>Example</summary>

  ```text
  > eval
  info string NNUE evaluation using pikafish.nnue enabled
  
  
   NNUE derived piece values:
  +-------+-------+-------+-------+-------+-------+-------+-------+-------+
  |   r   |   n   |   b   |   a   |   k   |   a   |   b   |   n   |   r   |
  | -2.49 | -1.05 | -0.34 | -0.31 |       | -0.33 | -0.41 | -1.03 | -2.41 |
  +-------+-------+-------+-------+-------+-------+-------+-------+-------+
  |       |       |       |       |       |       |       |       |       |
  |       |       |       |       |       |       |       |       |       |
  +-------+-------+-------+-------+-------+-------+-------+-------+-------+
  |       |   c   |       |       |       |       |       |   c   |       |
  |       | -1.48 |       |       |       |       |       | -1.43 |       |
  +-------+-------+-------+-------+-------+-------+-------+-------+-------+
  |   p   |       |   p   |       |   p   |       |   p   |       |   p   |
  | +0.07 |       | -0.07 |       | -0.38 |       | -0.12 |       | -0.00 |
  +-------+-------+-------+-------+-------+-------+-------+-------+-------+
  |       |       |       |       |       |       |       |       |       |
  |       |       |       |       |       |       |       |       |       |
  +-------+-------+-------+-------+-------+-------+-------+-------+-------+
  |       |       |       |       |       |       |       |       |       |
  |       |       |       |       |       |       |       |       |       |
  +-------+-------+-------+-------+-------+-------+-------+-------+-------+
  |   P   |       |   P   |       |   P   |       |   P   |       |   P   |
  | -0.05 |       | +0.07 |       | +0.25 |       | +0.11 |       | +0.02 |
  +-------+-------+-------+-------+-------+-------+-------+-------+-------+
  |       |   C   |       |       |       |       |       |   C   |       |
  |       | +1.39 |       |       |       |       |       | +1.36 |       |
  +-------+-------+-------+-------+-------+-------+-------+-------+-------+
  |       |       |       |       |       |       |       |       |       |
  |       |       |       |       |       |       |       |       |       |
  +-------+-------+-------+-------+-------+-------+-------+-------+-------+
  |   R   |   N   |   B   |   A   |   K   |   A   |   B   |   N   |   R   |
  | +2.61 | +1.00 | +0.37 | +0.32 |       | +0.34 | +0.43 | +1.02 | +2.53 |
  +-------+-------+-------+-------+-------+-------+-------+-------+-------+
  
   NNUE network contributions (White to move)
  +------------+------------+------------+------------+
  |   Bucket   |  Material  | Positional |   Total    |
  |            |   (PSQT)   |  (Layers)  |            |
  +------------+------------+------------+------------+
  |  0         |     0.00   |  +  0.24   |  +  0.24   |
  |  1         |     0.00   |  -  0.30   |  -  0.30   |
  |  2         |     0.00   |  +  0.35   |  +  0.35   |
  |  3         |     0.00   |  +  0.20   |  +  0.20   |
  |  4         |     0.00   |  +  0.07   |  +  0.07   |
  |  5         |     0.00   |  +  0.09   |  +  0.09   |
  |  6         |     0.00   |  +  0.07   |  +  0.07   |
  |  7         |     0.00   |  +  0.12   |  +  0.12   | <-- this bucket is used
  +------------+------------+------------+------------+
  
  NNUE evaluation        +0.12 (white side)
  Final evaluation       +0.20 (white side) [with scaled NNUE, optimism, ...]
  ```
</details>

## `compiler`

Give information about the compiler and environment used for building a binary.

## `export_net [filename]`

Exports the currently loaded network to a file.
If the currently loaded network is the embedded network and the filename is not specified then the network is saved to the file matching the name of the embedded network, as defined in `evaluate.h`.
If the currently loaded network is not the embedded network (some net set through the UCI `setoption`) then the filename parameter is required and the network is saved into that file.

## `flip`

Flips the side to move.
