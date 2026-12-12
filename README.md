# Chess Game & Artificial Intelligence

![VB.NET](https://img.shields.io/badge/VB.NET-%23512BD4.svg?style=for-the-badge&logo=dotnet&logoColor=white)
![WinForms](https://img.shields.io/badge/WinForms-%230078D4.svg?style=for-the-badge&logo=windows&logoColor=white)
![Project](https://img.shields.io/badge/Project-Chess-%23000000.svg?style=for-the-badge&logo=lichess&logoColor=white)
![Pipeline](https://img.shields.io/badge/Pipeline-Deterministic%20AI%20(NegaMax)-%23E10098.svg?style=for-the-badge)

---

v11.0 of my commercial-quality **Chess AI Project**, originally for my A-Level Computer Science NEA (which my supervisor called the "best he had ever seen" in his years of teaching), for which I was awarded 100%. This features a strong Artificial Intelligence (built upon a highly-optimised, original NegaMax algorithm, achieving up to **~2.9 billion nodes** searched per second), created around a sophisticated chess-playing interface, packed to the brim with classic and original ideas alike.
> **Online Rating:** ~2850 ELO (chess.com).  
**Puzzle Rating:** >3200 ELO (hand-crafted database from Lichess).

This project forms the backbone of other hand-crafted work, including an [**Opening Book Builder**](https://github.com/AlfieKunz/Chess-Book-Builder), a [**Swiss-Style Benchmarking System**](https://github.com/AlfieKunz/Chess-Tournament), and a theoretically optimal [**'Fancy Magic' Number Generator**](https://github.com/AlfieKunz/Chess-Magic).

This work is self-motivated and self-funded, and is written primarily in VB.NET as a Visual Studio WinForms application.

<p align="center">
  <img width="50%" alt="ChessMenu" src="./readme_img/ChessMenu.png" />
</p>

---

## Features and Highlights

### AI Engine Features
✅ Fully covers the legal moves of chess, including castling, en passant (including the rare en passant pin), moves in check, and choice of promotion.  
✅ Full bitboard architecture, using a UInt64 per piece type, and 6-bit 0-63 square indices (for InCheck, Move, KingPos, and EnPassant). Delivers a ~5x Perft speed increase, over previous 2D Char arrays and (x,y) coordinates.  
✅ Heavily optimised Move Generation via pre-computed and hand-crafted [**'Fancy Magic' bitboards**](https://github.com/AlfieKunz/Chess-Magic) for sliding pieces, and bit-shifting for other pieces. Magic numbers are pre-tuned to be 87.5% set sparse and >5-bit set, and achieve the theoretical optimal size of 841KB. Achieves up to **2,945.03 Million Nodes per second** (custom position: 'rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq -'), on a single-thread laptop processor (Intel i5-12500H, bulk counting and population counting).  
✅ Achieves up to 1000MNps on Kiwipete, and 660.16MNps on the starting position.  
✅ Full pre-computation and storing of all piece's pseudo-legal moves in the BitMove format (with injected flags).  
✅ Pins / checks / king moves integrated directly into pseudo-legal generation, through a novel method I call 'TFTables', a set of three UInt64 values: legal king moves mask (with x-ray masking), diagonal & straight pin masks (using king ray-casting). Hence, a pinned piece's movement is efficiently restricted by simply ANDing with the legal moves of a bishop / rook placed on the king's square.  
✅ Pre-computed 'DangerMaps' for every piece, giving instant calculations of whether a piece can influence a king, and thus how to efficiently generate TFTable.  
✅ Addition of RayMap data, returning the squares exposed between any two squares. Allows for powerful pin detection, check evasion, and castling-rule enforcement.  
✅ Discards illegal moves (or non-quiet moves in Quiscence) at generation time, minimising waste and buffer space.  
✅ Lightweight move generation and inputting in Perft / node testing, for faster searching.  
✅ NegaMax search backbone, with Alpha-Beta Pruning.  
✅ Principal Variation Search (PVS).  
✅ Iterative Deepening, with adaptive starting depth based on the current position details.  
✅ Quiescence Search, which includes non-capture queen promotions (and drops capture promotions to knights).  
✅ Delta Pruning.  
✅ Transposition Table via Zobrist Hashing ('deep' replacement scheme with TTL attribute): retained across searches and moves. 1GB size with compact entries for fast indexing and minimised collisions, despite fast move generation.  
✅ Advanced draw detection: threefold repetition (correct with or without the Transposition Table enabled), 50-move rule, and the full range of insufficient material (using dampened evaluation gradients), integrated directly into both the AI's search tree and the UI game state.  
✅ Search Extensions, and Late Move Reductions (applied to quiet moves only, never when in check, dynamic according to the Transposition Table).  
✅ Internal Iterative Reductions (IIR).  
✅ Null Move Pruning, with narrow StandPat windows and adaptable Zugzwang detection.  
✅ Dynamic Aspiration Windows.  
✅ Detailed search diagnostics: node counts, leaf-node counts, position-collision tracking, and the first-move beta-cutoff rate (a direct measure of move-ordering quality).  
✅ Extensively tuned, tiered move-ordering system, refactored into a clean bucketing structure (with an advanced system for the base position), using techniques such as MVV-LVA, Killer Moves, Transposition-Table-aware ordering, trades vs. open captures, near-promotions, moves closing in on the enemy king, moves giving check, contested squares (especially by enemy pawns), and static exchange evaluation.  
✅ Quiet moves further ordered by the History heuristic, featuring insertion-sort bonus ordering, malus bucketing, and gravity.  
✅ Sophisticated pre-computed-driven evaluation function, involving hashed material count lookup, hand-crafted (aggressive) PieceHeatMaps (that adapt to the game phase and adjust 'on the fly' as pieces are traded), pawn bitboards (for quick identification of passed, isolated, or doubled pawns), king endgame heuristic (encouraging well-known mating patterns and hindering opposing king movement). All lookup structures (MVV-LVA, Zobrist, PieceHeatMaps, Endgame table) are flattened for a ~35% speed boost.  
✅ Beginner-friendly difficulty scaling using probabilistic blunders, sampling sub-optimal moves from a Boltzmann distribution over the candidate moves using the Gumbel-max trick.  
✅ Realistic AI search time mode, that mimics human-like behaviours when playing online: adapts to the complexity of the position, number of forced moves, pre-moves and book-moves, the AI's previous search information (eg: a recently broken aspiration window), win sequences found, and the estimated strength of the opponent.  
✅ Large, hand-crafted Opening Book, built from millions of high-level games, with weighted-random move selection so more common, well-tested moves are favoured.  
✅ AI autonomy: the engine handles its own check states, TFTable construction, invalid-position handling, and Move to PGN conversion, with PGN best lines generated at speed directly from bitboards (and with ambiguity in the best-move line eliminated).  
✅ Modular search design: most AI features are completely modifiable via the AISettings class, allowing for a customised playing experience, easy tweaking and A/B testing in Analysis Mode, and easy resetting to hand-tuned default values.  


### Interface, Controls & Game Experience
✅ Drag & drop, and click & move functionality for pieces.  
✅ Allows for inputting of positions (FEN) or moves in the current position (PGN move, full Lichess game, etc), dynamically choosing between them, and heavily robust validation & parsing (eg: estimating missing data, correctly handling FENs whose first rank isn't fully filled, and hardened PGN move parsing). Invalid inputs flagged as such, with descriptive error messages.  
✅ Board highlights for legal-move highlighting, previous moves, and check highlighting.  
✅ Piece animations (move making) and board animations (morphing between positions: uses bespoke greedy neighbour matching algorithm).  
✅ Ability to flip the board for each player's perspective (+ auto-flipping support).  
✅ Colourful, intuitive board GUI that adapts dramatically to each game mode. Displays extra information such as live search timings (with the updating AI current move info).  
✅ Animated boot sequence on the main menu.  
✅ In-depth, interactable settings form, for controls such as board colour scheme, piece animation speed, toggling highlights, fixed-depth AI searching, 'blindfold' mode, touch-move, etc. Settings persist across sessions, with robust fallback support: missing or reset user assets are automatically re-created, and all changes to AI settings are error-handled.  
✅ Full range of sounds for each move, startup, training mode responses, and game termination.  
✅ Credits panel, displaying persisted lifetime AI statistics.  


### Game Modes
✅ One-Player Mode: play against the AI at a range of pre-coded strengths and behavioural styles, from depth-limited, blunder-prone beginners up to the full-strength engine.  
✅ Two-Player Mode: local PvP, with customisable starting positions.  
✅ Analysis Mode: a sandbox for inputting, studying, and extracting full sequences of moves, returning detailed computer analysis (evaluation, best-path, and deep node testing), and in-depth adjustment of AI strength & search time. Also contains extra features such as 'endless AI' mode, board editor (for quick editing of the position, by freely dragging pieces around or spawning new pieces, with robust illegal placement detection), and perft-style node testing (now ~5x faster).  
✅ Puzzle Mode: solve (or give the AI to solve) over 2 million rated positions (with an 'extra hard' set). Live AI evaluation, and an optional timed 'puzzle rush' mode. Individually tracked ELO rating system (using exponential rating change weighted by puzzle rating) that persists over time.   
✅ Training Modes: Coordinate or Move time-based drills, for square-recognition or algebraic-notation recall against random legal moves in random positions (with hardened move-generation loop). Persistent leaderboards for each side.  
✅ Remote Mode: locates any external chess interface (eg: lichess, chess.com) visible on the screen via computer-vision screen-reading (no matter the size, position, theme, or monitor), and connects to it by mapping all the squares and pieces to its internal structure. From here, the interface continuously tracks all moves made on the interface, then allows either the user or the AI to make their response (on my chess GUI), which is then made on the external interface by controlling the mouse. Well-handled for poor data: error tolerances, quick & deep hybrid row scans, greyscale colour switching for locating the external board, estimating promotion pieces based on available data, remote and user move verification, correct DPI scaling, etc. Purpose-built for benchmarking the AI's real-world strength against other engines, on sites such as Lichess.  


### Quality of Life, and Code Profiling
✅ Colourful, information-dense console window containing board states, live AI search and move information (in either a detailed or condensed view), colour-coded evaluation, and debug information for each game mode.  
✅ Custom cursor states (macOS-style "open hand") on sliders and pieces for drag & drop.  
✅ Support for undoing moves (with audio feedback), and copying or exporting of current FEN / PGN.  
✅ Lazy-loaded database entries: only key information of puzzle & opening book entries are parsed on boot-up, with full detail computed on demand. The user can also choose a smaller opening book, if preferred.  
✅ Adaptive, dynamic program title reflecting the current game state.  
✅ Correct handling of multi-monitor setups and High-DPI displays (including inside Remote Mode).  
✅ External tool compatibility: creation of novel tools and controls for the optimisation of this project, such as a Version Comparer to allow different AIs to compete against each other, or the hand-picked opening book.  
✅ Grounded in code profiling and managing garbage collection: latency tuning, Server GC management, live Transposition Table memory management, and handling of deep searches.  
✅ Compiler-level performance work: Release-mode builds (a ~6x speed boost), tuned compiler settings, Option Strict On throughout the AI files, and vast use of 'Const' values for faster reads.  
✅ Use of multithreading to allow both GUI control and AI searching.  

---

## Project Showcase

> **Project Demo:** You can see this project live directly through the [**v11.0 release**](https://drive.google.com/open?id=1sIJN5SI466Z6pHWhx42FbaHb7Ml4dm82) (64-bit). Simply click the 'Download All' button in the link attached, unzip and run the "Chess AI.exe" application. All instructions of use are provided throughout.

Alternatively, one can download the source code, as instructed below, for full control.

> This project was originally developed as my A-level Computer Science NEA project (which uses v5.2): you can access the <a href="https://www.alfiekunz.co.uk/assets/projects/ProjectChess/Alfie%20Kunz%20Computer%20Science%20NEA%20Project%20Report.pdf" target="_blank" rel="noopener noreferrer">**original report here**</a>, or <a href="https://www.alfiekunz.co.uk/assets/projects/ProjectChess/Previous%20AI%20Search%20Efficiency%20Tracking%20(Plotted%20-%2027.12.24).pdf" target="_blank" rel="noopener noreferrer">**track my AI's searching speed**</a> for all versions before v10.0.

> As of v5.2, I began rigorously comparing each subsequent AI iteration, by integrating models into a sophisticated, custom-made swiss-style benchmarking system. You can see the <a href="https://docs.google.com/document/d/1l2azNiomihHmkGiXxQ9ZlNTO_YLcn6JF" target="_blank" rel="noopener noreferrer">**results of those tournaments here**</a>, and the program by which I carry out said tournaments [**here**](https://github.com/AlfieKunz/Chess-Tournament).

<table align="center" width="100%">
  <tr>
    <td align="center" valign="middle" width="50%">
        <p align="center"><b>AI Solving my Database's Hardest Puzzle (0.6s)</b></p>
        <img height="300" alt="ChessPuzzle" src="./readme_img/ChessPuzzle.png" />
    </td>
    <td align="center" valign="middle" width="50%">
      <p align="center"><b>AI Remote Mode Showcase (Lichess)</b></p>
      <img height="300" alt="ChessRemote" src="./readme_img/ChessRemote.jpg" />
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle">
      <p align="center"><b>AI Finding Checkmate in 49 Moves</b></p>
      <img height="350" alt="ChessEndgame" src="./readme_img/ChessEndgame.png" />
    </td>
    <td align="center" valign="middle">
      <p align="center"><b>AI Starting Position Sample Perft Test</b></p>
      <img height="350" alt="ChessNode" src="./readme_img/ChessNode_Start.jpg" />
    </td>
  </tr>
</table>

---

## Technical Details

Chess averages ~35 legal moves per position; searching 10 moves deep yields no more than 35^10 ≈ 2.7×10^15 positions!! To have any hope of writing a chess engine, we are forced to walk down one of two paths: reinforcement-learning based AIs (such as AlphaZero), or deterministic, tree-search AIs (such as MiniMax). As the former can produce "blind spots" in practice for unknown scenarios, we traverse the latter...

The **MiniMax** algorithm provides a robust, "play-safe" foundation: by assuming 'perfect' play from the opponent, the algorithm guarantees mathematically optimal decisions within its search depth: we effectively *minimise* the *maximum* evaluation of all our opponent's responses to a given move, by employing a depth-first search on the current position. Hence, a strong chess engine can be broken down into one which searches through positions quickly and efficiently, and one that can effectively evaluate the leaf nodes of our tree.

Once a branch is proven no better than an already-found alternative, there is no need to explore it deeper: we can 'prune' the search early, saving *lots* of time. This forms the basis of Alpha-Beta Pruning. As a result, it is desired to search the moves in some position from 'best to worst'; all these weaker moves can be pruned very quickly, from our previously calculated strong score. This incentivises many algorithms for sorting the available moves, before searching them. Advanced techniques like Null Move Pruning and Delta Pruning further compress the search tree aggressively, allowing the AI to reach significantly higher depths in identical time controls.

To correctly evaluate a board position, we keep track of its details down the tree (hence motivating the use of storing the board, its pieces, and its data in efficient 'bit' form). From this, we can use the piece material, the activity of each piece, what phase of the game we are in, how likely pawns are to promote, king safety, etc to judge the strength of a given position for each player.

For effective move generation (amongst numerous optimisation practices), we introduce a novel technique I call 'TFTables'. This contains an 8x8 lookup table which stores the 'mobility' of each piece. This involves restricting pinned pieces, the movement of the king, and check handling and resolution. For more information on its intricacies, and how it interacts with the MiniMax algorithm, see the <a href="https://www.alfiekunz.co.uk/assets/projects/ProjectChess/Alfie%20Kunz%20Computer%20Science%20NEA%20Project%20Report.pdf#page=27" target="_blank" rel="noopener noreferrer">**original NEA report**</a>.

---

## Installation and Folder Structure

### Required Software: Visual Studio (.NET 8.0, x64).

To install, simply clone this repository using the following terminal prompts.
```bash
git clone https://github.com/AlfieKunz/Chess-Game-AI
cd Chess-Game-AI
```
Alternatively, you can download the latest version source code (or an old one!) as a zip through the 'Releases' tab. Simply unzip the folder and open the "Chess AI.sln" file in Visual Studio.

Feel free to also fork this repository, open an issue, or submit pull requests. All contributions welcome! :)  
To better navigate this project, please see below for the related folder structure.

```
Chess AI                                                              
├─ Chess AI                                                           
│  ├─ AI.vb                                             // Main Chess AI code, built about the NegaMax algorithm with Alpha-Beta Pruning, and interactions with the main chess environment
│  ├─ AILookupTables.vb                                 // List of PieceHeatMaps, Endgame Lookup table, and pawn bonus tables
│  ├─ bin                                               //
│  │  └─ Release                                        //
│  │     └─ net8.0-windows                              //
│  │        ├─ Assets                                   //
│  │        │  ├─ Images                                // Pictures of each chess piece, with room for extra themes
│  │        │  ├─ MagicData.bin                         // Full pre-computed fancy magic bitboard generation data, including Movement Masks, sparse Magic Numbers, Shift Values, and Move Arrays
│  │        │  ├─ LargeOpeningBook.txt                  // A bespoke list of over 530,000 opening chess positions, and their expert-recommended moves
│  │        │  ├─ Puzzle Database                       // List of over 2 million puzzle FENs (and their moves), sorted by rating into 8 equal buckets (only 1 loaded per session to save time), and a small set of the highest-rated puzzles 
│  │        │  ├─ RandomFENs.txt                        // 10,000 chess positions taken from random online games, for use in Move Training mode.
│  │        │  ├─ SmallOpeningBook.txt                  // A small list of ~21,000 expert-level chess opening chess positions, and future moves (for fast loading times)
│  │        │  ├─ Sounds                                // Chess sound effects, taken from Lichess and Chess.com
│  │        │  └─ User                                  //
│  │        │     ├─ AIStats.txt                        // Number of AI nodes searched, transpositions found, and checkmates made
│  │        │     ├─ CoordinatePracticeLeaderboardB.txt // Leaderboard for the Coordinate Training mode (black side)
│  │        │     ├─ CoordinatePracticeLeaderboardW.txt // ditto for the white side
│  │        │     ├─ MovePracticeLeaderboardB.txt       // Leaderboard for the Move Training mode (black side)
│  │        │     ├─ MovePracticeLeaderboardW.txt       // ditto for the white side
│  │        │     ├─ PuzzleStats.txt                    // User and AI puzzle rating
│  │        │     └─ UserProfile.txt                    // User custom settings: colour scheme, animation speed, general options
│  │        └─ Chess AI.exe                             // Main application
│  ├─ Chess.Designer.vb                                 // WinForms design for the main chess program form
│  ├─ Chess.vb                                          // Main form for the core chess UI, and the basic game of chess: the rules of chess, importing / exporting positions & moves, manipulating the board, instantiating the AI class and translating its and user moves
│  ├─ Chess_AIHandles.vb                                // Class for allowing AI interactions with the Chess UI, initiating AI searching, book move handling, multithreading, GUI interactions, etc
│  ├─ Chess_Displaying.vb                               // Class containing core GUI elements: displaying the checkerboard & its intricacies, the pieces, animating moves, etc
│  ├─ Chess_DragDropMechanics.vb                        // Class holding information regarding UI drag & drop and click & place mechanics, handles for submitting moves into the system
│  ├─ Chess_GUIObjects.vb                               // Class holding all methods referring to GUI controls in the main Chess designer form
│  ├─ Chess_RemoteMode.vb                               // Class for the 'Remote Mode' feature: locates a Chess Interface on the user's screen, connects to it by mapping moves, and allows the user or AI to play on this interface via my program
│  ├─ Chess_TrainingModules.vb                          // Class for the Training Modes: Coordinate Practice, Move Practice, Puzzles
│  ├─ CoreMethods.vb                                    // Shared, primary chess class algorithms: board, move and position helper functions, debug information, translation from AI to user-friendly notation, TFTable generation, Zobrist handling
│  ├─ GameHistory.vb                                    // Stacks that holds the Zobrist Keys & PGNs of all game positions: enforces three-fold repetition, FEN information, PGN tracking
│  ├─ Icon.ico                                          // Chess program logo (2x2 checkerboard)
│  ├─ MainMenu.Designer.vb                              // WinForms design for the main menu form
│  ├─ MainMenu.vb                                       // Allows the user to access the full extent of my program: introductory animation, provides the starting point for instantiating all the other classes & forms in my program. Pre-storing of opening book
│  ├─ OnePlayerCustomisation.Designer.vb                // WinForms design for the 1P AI customisation menu form
│  ├─ OnePlayerCustomisation.vb                         // Allows the user to customise their one-player game of chess with the AI, with pre-set difficulties
│  ├─ OpeningAndPuzzleEntry.vb                          // Class representing entries for the OpeningBook and PuzzleDatabase list: constructed and stored upon boot-up, with minimal initial computation until they are probed individually (after which we fully decode them)
│  ├─ PieceLegalMoveGenerators.vb                       // Holds the core moves of chess: returns either pseudo-legal moves of a piece, or updates the TFTable from a given piece's moves
│  ├─ Resources                                         // 'Dragging hand' cursor designs for drag & drop mechanics
│  ├─ Settings.Designer.vb                              // WinForms design for the settings form
│  ├─ Settings.vb                                       // Form that allows the user to customise the program's settings: colour scheme, piece animation speed, general settings
│  ├─ SubObjects.vb                                     // Holds small structures: global constants, castling and move information, AI search settings
│  ├─ TrainingCustomisation.Designer.vb                 // WinForms design for the Training Mode selector form
│  ├─ TrainingCustomisation.vb                          // Form that takes the user from the MainMenu to the Chess form, under a specific Training Mode.
│  ├─ TwoPlayerCustomisation.Designer.vb                // WinForms design for the 2P game menu form
│  └─ TwoPlayerCustomisation.vb                         // Form allowing the user to customise their two-player game of chess
└─ Chess AI.sln                                         // Main VS code solution
```

---

## References & Inspiration

This work is self-motivated and self-funded. If you use this code or data in your work, please cite the associated preprint:

**Text Citation:**
> Kunz, A. (2026). *Chess Game & Artificial Intelligence (Version 11.0)*. Available at https://github.com/AlfieKunz/Chess-Game-AI.

**BibTeX:**
```bibtex
@software{Kunz2025Chess,
  title = {Chess Game & Artificial Intelligence},
  author = {Kunz, Alfie},
  version = {v11.0},
  year = {2026},
  url = {https://github.com/AlfieKunz/Chess-Game-AI}
}
```

Project inspired from work by <a href="https://www.youtube.com/watch?v=U4ogK0MIzqk" target="_blank" rel="noopener noreferrer">Sebastian Lague</a>, and the <a href="https://www.chessprogramming.org" target="_blank" rel="noopener noreferrer">Chess Programming Wiki</a>.
