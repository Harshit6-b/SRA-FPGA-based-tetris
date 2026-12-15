# FPGA-Based Tetris

A complete Tetris game written in Verilog and running entirely in hardware on a Xilinx Artix-7 FPGA (Digilent Arty A7-35T). It outputs 640×480 @ 60 Hz VGA. No CPU or soft-core is involved: the game logic, rendering and text overlay are all dedicated digital logic.

![FPGA Tetris gameplay](docs/images/demo.gif)

## Table of Contents

- [Features](#features)
- [Repository Structure](#repository-structure)
- [System Architecture](#system-architecture)
- [Hardware Interface](#hardware-interface)
- [Getting Started](#getting-started)
- [Simulation](#simulation)
- [HDMI Output (Work in Progress)](#hdmi-output-work-in-progress)
- [Troubleshooting](#troubleshooting)
- [Future Enhancements](#future-enhancements)
- [Contributors](#contributors)
- [Acknowledgements and Resources](#acknowledgements-and-resources)

## Features

- Standard 10 × 20 playfield with all seven tetrominoes in four rotations
- Collision detection for walls, floor and settled blocks
- Line clearing with classic scoring (40 / 100 / 300 / 1200 × level)
- Level progression with gravity that speeds up as the level rises
- Coloured pieces drawn over a full-screen background image stored in Block RAM
- On-screen **SCORE** and **LEVEL** readout drawn with a built-in 5×7 pixel font
- Game-over detection, shown on an on-board LED

## Repository Structure

```
SRA-FPGA-based-tetris/
├── rtl/                          # Synthesizable design sources
│   ├── tetris_top.v              # Top level: clocking, game logic, VGA renderer
│   ├── tetris_logic.v            # Game engine (module: simple_tetris)
│   ├── vga_binary_loader.v       # VGA timing, board/background/text rendering (module: binary_loader)
│   └── hdmi/                     # Experimental HDMI/TMDS output path (not yet integrated)
│       ├── hdmi_top.v
│       ├── hdmi_timing_640x480.v
│       ├── tmds_encoder.v
│       └── serializer.v
├── constraints/
│   └── arty_a7_35t.xdc           # Pin and timing constraints for the Arty A7-35T
├── mem/
│   └── background.coe            # BRAM init file: 320×240 background, RGB332
├── sim/                          # Testbenches
│   ├── tb_hdmi_top.v
│   └── tb_simple_tetris_legacy.v
├── archive/                      # Earlier game-logic iterations (reference only)
│   └── README.md
├── docs/
│   └── images/                   # Demo GIF and background source image
└── README.md
```

## System Architecture

```
            ┌───────────────┐  25 MHz   ┌──────────────────┐  board_r/g/b[199:0]  ┌──────────────────────┐
 CLK100MHZ ─▶  clk_wiz_0    ├──────────▶  simple_tetris   ├──────────────────────▶   binary_loader      ├─▶ VGA (RGB888, HS, VS)
            │ (Clocking     │           │  (game engine)   │  score, level        │   (VGA renderer)     │
            │  Wizard IP)   │  75 MHz   └────────▲─────────┘                      │        │             │
            └───────────────┴─────────────────────┼────────────────────────────────▶  blk_mem_gen_0 (BRAM)│
                                                  │                                └──────────────────────┘
                                          cmd[3:0] buttons
```

### Game Engine: `rtl/tetris_logic.v`

- **Board state:** three 200-bit planes (`grid_r`, `grid_g`, `grid_b`), one bit per cell per colour channel. The falling piece is overlaid on top of them combinationally to produce `board_r/g/b`.
- **Tetrominoes:** stored as 16-bit 4×4 masks, `tetrominos[piece][rotation]`.
- **State machine:**
  - **Spawn:** places the next piece at column 3, row 0. If it overlaps settled blocks, `game_over` is raised and the game freezes.
  - **Falling:** handles player input and gravity. When the piece can no longer move down it is locked into the grid, full rows are cleared, score and level are updated, and the engine returns to Spawn.
- **Input handling:** left, right and rotate act on the rising edge of the button, so one press makes one move. Soft drop repeats for as long as the button is held.
- **Gravity:** the piece falls one row every `25 000 000 / level` clock cycles (1 s at level 1 at 25 MHz). The interval never drops below 2 000 000 cycles (80 ms).
- **Pieces and colour:** pieces spawn in a fixed rotating sequence, and an 8-bit LFSR picks each piece's colour (one of 7 RGB combinations).
- **Scoring:** clearing 1, 2, 3 or 4 lines at once scores 40, 100, 300 or 1200 points, multiplied by the current level. The level goes up by one after every clear.

### VGA Renderer: `rtl/vga_binary_loader.v`

- **Timing:** standard 640×480 @ 60 Hz (800 × 525 total, 25 MHz pixel clock, active-low syncs).
- **Playfield:** 10 × 20 cells of 24 × 24 px, centred horizontally (x = 200–439), with black grid lines between cells.
- **Background:** a 320 × 240 RGB332 image held in a Block Memory Generator ROM (`blk_mem_gen_0`, 8-bit × 76 800, clocked at 75 MHz). It is scaled up 2× to fill the screen and expanded to 8 bits per channel.
- **Score/level overlay:** a 144 × 88 px panel at (475, 95). Values are converted from binary to decimal digits and drawn as a 5×7 font scaled 2×.
- **Layer priority:** grid lines, then board cells, then the text overlay, then the background image.

The background art is [`docs/images/background.png`](docs/images/background.png). Its black regions line up with the playfield and the score panel.

## Hardware Interface

| Signal | Board resource | Function |
|--------|----------------|----------|
| `CLK100MHZ` | E3 (100 MHz oscillator) | System clock |
| `reset` | SW0 | Reset the game (active high) |
| `cmd[3]` | BTN3 | Move left |
| `cmd[2]` | BTN2 | Rotate |
| `cmd[1]` | BTN1 | Soft drop (hold) |
| `cmd[0]` | BTN0 | Move right |
| `game_over_led` | LD4 | Lights on game over |
| `locked` | LD5 | Clocking Wizard locked |
| `hsync`, `vsync` | Pmod JA pins 1–2 | VGA sync |
| `clk_100mhz` | Pmod JA pin 10 | 100 MHz clock pass-through (debug) |
| `output_r[7:0]` | Pmod JB | VGA red (8-bit) |
| `output_g[7:0]` | Pmod JC | VGA green (8-bit) |
| `output_b[7:0]` | Pmod JD | VGA blue (8-bit) |

See [`constraints/arty_a7_35t.xdc`](constraints/arty_a7_35t.xdc) for exact package pins.

## Getting Started

### Prerequisites

- **Xilinx Vivado Design Suite** (2019.1 or later; the free WebPACK/Standard edition is enough)
- **Digilent Arty A7-35T** board
- A VGA-capable monitor and a resistor-DAC/VGA adapter wired to Pmods JA–JD as shown above
- A micro-USB cable for programming

### Build Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/hvbhalani/SRA-FPGA-based-tetris.git
   cd SRA-FPGA-based-tetris
   ```

2. **Create a Vivado project**
   - RTL Project, part **xc7a35ticsg324-1L** (or choose the *Arty A7-35* board preset).

3. **Add sources**
   - Design sources: `rtl/tetris_top.v`, `rtl/tetris_logic.v`, `rtl/vga_binary_loader.v`
   - Constraints: `constraints/arty_a7_35t.xdc`
   - Leave out the `archive/` files. They declare the same `simple_tetris` module and will clash.

4. **Generate the IP cores** (IP Catalog)
   - **Clocking Wizard**, named `clk_wiz_0`
     - Input: 100 MHz
     - `clk_out1` = 25 MHz (pixel / game clock), `clk_out2` = 75 MHz (BRAM clock)
     - Enable the `reset` and `locked` ports
   - **Block Memory Generator**, named `blk_mem_gen_0`
     - Single Port ROM, width 8, depth 76 800
     - Load init file: `mem/background.coe`

5. **Set the top module** to `tetris_top`, then run Synthesis, Implementation and **Generate Bitstream**.

6. **Program the board**
   - Open Hardware Manager, choose **Auto Connect** and program the device. The DONE LED confirms configuration.
   - Toggle **SW0** to reset and start a game.

## Simulation

| Testbench | Unit under test | Notes |
|-----------|-----------------|-------|
| `sim/tb_hdmi_top.v` | `rtl/hdmi/hdmi_top.v` | Drives a 100 MHz clock through the HDMI pipeline. Needs the HDMI `clk_wiz_0` IP generated. |
| `sim/tb_simple_tetris_legacy.v` | `archive/v2_logic_synthesizable.v` or `archive/v3_logic_mono.v` | Scripted move/rotate/drop sequence that prints the board as ASCII. Targets the older single-plane `board[199:0]` interface. |

## HDMI Output (Work in Progress)

`rtl/hdmi/` contains a standalone DVI/HDMI transmitter that is **not yet connected to the game**:

- `hdmi_timing_640x480.v` (module `hdmi_loader`): 640×480 timing; produces the video-data-enable and sync signals
- `tmds_encoder.v` (module `TMDS_encoder`): 8b/10b TMDS encoding with running-disparity control
- `serializer.v` (`serializer`, `oserdes_10to1`): 10:1 serialisation with OSERDESE2 primitives and TMDS_33 differential output buffers
- `hdmi_top.v` (module `hdmi_top`): connects them, using its own `clk_wiz_0` configuration (pixel clock and 5× serial clock)

No constraints file for the HDMI path is included yet.

## Troubleshooting

**No VGA output**
- Check that LD5 (`locked`) is on. If it is off, the Clocking Wizard is not configured or not locking.
- Check the Pmod/adapter wiring against the [Hardware Interface](#hardware-interface) table.
- Make sure the monitor is set to its VGA input.

**Background missing or garbled**
- Confirm `blk_mem_gen_0` is 8-bit × 76 800 and initialised from `mem/background.coe`.
- Confirm the BRAM is clocked from `clk_out2` (75 MHz).

**Buttons not responding**
- Make sure SW0 (`reset`) is low during play.
- If the game is over (LD4 on), toggle SW0 to restart.

**Synthesis errors**
- *Multiple definitions of `simple_tetris`*: remove any `archive/` file from the project.
- *Unresolved `clk_wiz_0` / `blk_mem_gen_0`*: generate the IP cores as described in [Build Steps](#build-steps).
- *Timing warnings on `clk_out1_clk_wiz_0`*: the XDC refers to this generated clock name, so keep the IP named `clk_wiz_0`.

## Future Enhancements

- **HDMI output:** integrate the `rtl/hdmi/` pipeline with the game renderer
- **UART keyboard control:** play from a PC keyboard over the USB-UART bridge
- **Audio:** PWM-based sound effects
- **Gameplay:** randomised piece order, next-piece preview, hard drop

## Contributors

- [Harshit Bhalani](https://github.com/hvbhalani)
- [Zaid Faruqui](https://github.com/zadily)

**Mentors**

- [Suchit Garad](https://github.com/IamLegend509)
- [Sarvesh Ganu](https://github.com/sarveshganu)
- [Shri Vishakh Devanand](https://github.com/5iri)

## Acknowledgements and Resources

- [SRA VJTI](https://sravjti.in/): Society of Robotics and Automation
- [Digilent Arty A7 Reference Manual](https://digilent.com/reference/programmable-logic/arty/reference-manual)
- [Digital Logic Design lecture series](https://www.youtube.com/watch?v=BoIOLczVulQ&list=PLyqSpQzTE6M_dZdF7Bd-Uncl5_L_1VkXF)
- [ChipVerify](https://www.chipverify.com/): Verilog tutorials
- [HDLBits](https://hdlbits.01xz.net/wiki/Problem_sets#Verilog_Language): Verilog practice problems
- [FPGA Tetris (Columbia CSEE 4840)](https://www.cs.columbia.edu/~sedwards/classes/2024/4840-spring/designs/FPGA-Tetris.pdf): reference for Tetris logic
- [Project F: Video Timings](https://projectf.io/posts/video-timings-vga-720p-1080p/): VGA/VESA timing reference
