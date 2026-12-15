# Archive: Earlier Game-Logic Iterations

These files trace how the game logic evolved. They are kept for reference only and are **not part of the build**. The production design lives in [`rtl/`](../rtl).

Every file here declares a module named `simple_tetris`, the same name as [`rtl/tetris_logic.v`](../rtl/tetris_logic.v). Never add more than one of them to the same Vivado project.

| File | Date | Board output interface | Notes |
|------|------|------------------------|-------|
| `v1_logic_bram_writer.v` | 2025-08-24 | `board[199:0]` + BRAM write port | Collision checks moved into combinational blocks; experimental BRAM write state machine |
| `v2_logic_synthesizable.v` | 2025-08-31 | `board[199:0]` | Synthesis-oriented rewrite with LFSR piece selection and simple wall kicks |
| `v3_logic_mono.v` | 2025-09-04 | `board[199:0]` | Monochrome board, tetrominoes initialised in reset, line clearing |
| `v4_logic_rgb222.v` | 2025-09-04 | `board_r/g/b[399:0]` (RGB222) | 6-bit colour per cell, multi-state FSM |
| `v5_logic_trial_a.v` | 2025-09-28 | `board_r/g/b[199:0]` + score/level | Experiment forked from the production logic: fixed per-piece colours, stricter spawn/game-over checks |
| `v6_logic_trial_b.v` | 2025-09-28 | `board_r/g/b[199:0]` + score/level | Further experiment: left-edge underflow guard, wall-kick attempts on rotation |

`v5` and `v6` keep the same ports as the production module, so either one can stand in for `rtl/tetris_logic.v` in an experiment.

The legacy testbench [`sim/tb_simple_tetris_legacy.v`](../sim/tb_simple_tetris_legacy.v) targets the single-plane `board[199:0]` interface used by `v1` to `v3`.
