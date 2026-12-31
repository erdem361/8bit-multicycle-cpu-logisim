# 8-Bit Multi-Cycle CPU Design (Logisim)

An 8-bit multi-cycle CPU designed and verified in **Logisim** for **EE 203 – Digital Systems Design** at MEF University (Fall 2026, Group 4).

## Architecture Overview

The processor uses a shared **8-bit common bus** with eight general-purpose registers (`R0`–`R7`), an 8-bit ALU, internal buffer registers (`IR`, `A`, `B`), and a multi-cycle control unit (`Fetch`, `T0`, `T1`, `T2`).

**Instruction Format (`II XXX YYY`):**
- `00 XXX YYY` — `mv Rx, Ry` (register-to-register move)
- `01 XXX 000` + imm — `mvi Rx, #imm` (immediate load)
- `01 XXX 111` — `dbl Rx` (Group 4 custom extension: doubles `Rx`)
- `10 XXX YYY` — `add Rx, Ry` (`Rx ← Rx + Ry`)
- `11 XXX YYY` — `sub Rx, Ry` (`Rx ← Rx − Ry`)

## My Contributions — Member A (Datapath & Instruction Decoding)

Designed, wired, and verified the complete 8-bit datapath and base instruction-decoding logic across **9 modular Logisim subcircuits** (`EE203_Group4_MemberA_1circ.circ`):

- **`0pcode_Decoder`:** Decodes `IR[7:6]` into base opcode signals (`MV`, `MVI_base`, `ADD`, `SUB`).
- **`Register_Decoder` & `Register_Selection`:** 3-to-8 one-hot decoder for `Rx` gated with `Rxin` for glitch-free write enable.
- **`Register_File`:** Eight rising-edge 8-bit registers (`R0`–`R7`) connected via shared `BUS`, `CLK`, and asynchronous `Reset` tunnels.
- **`bus_MUX` & `MUX_Select_Logic`:** 16-to-1 8-bit bus multiplexer (inputs `0–7` for `R0`–`R7`, `8` for `B`, `9` for `DIN`, unused inputs grounded to `0x00`) driven by combinational select encoding (`Select[3:0]`).
- **`ALU`:** Single-adder 8-bit arithmetic unit computing `A + BUS` (`Asen = 0`) and two's-complement subtraction `A − BUS` (`Asen = 1`) via bit-extended XOR masking and carry-in.
- **`Internal_Registers` & Top-Level `Datapath`:** Integrated `IR`, `A`, and `B` registers and verified multi-cycle execution on `mvi R4, 10` and the custom `dbl R4` instruction.

## Repository Contents

- `circuits/EE203_Group4_MemberA_1circ.circ` — Member A modular datapath & decoding subcircuits
- `circuits/EE203_Group4_CPU_ABC_Fixed.circ` — Fully integrated Group 4 multi-cycle CPU (Members A, B, and C)
- `EE203_Group4.pdf` — Full technical design report, Boolean equations, schematics, and verification results

## How to Open

Open either `.circ` file using **Logisim** (or Logisim-evolution) and step through clock cycles (`CLK`) with `Reset` and `DIN` inputs to simulate instruction execution.
