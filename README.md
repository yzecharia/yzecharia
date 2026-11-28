# Hi, I'm Yuval Zecharia

<p>
  <a href="https://linkedin.com/in/yuval-zecharia"><img src="https://img.shields.io/badge/LinkedIn-yuval--zecharia-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:zechariayuval@gmail.com"><img src="https://img.shields.io/badge/Email-zechariayuval%40gmail.com-555?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Hod_HaSharon,_Israel-777?style=flat-square" alt="Hod HaSharon, Israel">
</p>

Electrical Engineering graduate (B.Sc., Ariel University, computers and communications track), currently in the **Google & Reichman Tech School Chip Design & Verification program** (Verilog and verification track). I'm looking for an entry-level **RTL design or FPGA** role in Israel, and open to **design verification**.

## Experience

- **Habana Labs (Intel)** – System Validation Engineer, intern, 3.5 years. Wrote validation tests for the **Gaudi3** AI accelerator and worked with the hardware and software teams on debug and integration.

## Featured project

<!-- FEATURED BLOCK, from here to "## Also". After each lab push, follow section 9 of GITHUB_PUSH_RULES.md: lab counts, the two lab bullets, the "What went wrong" bullets and the photo. Nothing else on the page depends on this block. -->

[**chip-design-verification-labs**](https://github.com/yzecharia/chip-design-verification-labs) – the Reichman program labs so far (seven), in Verilog and SystemVerilog, each taken through lint, synthesis, place and route and bitstream in Vivado; six of them run and photographed on a **Nexys A7-100T**. The latest two are complete small systems:

- [**Lab 6**](https://github.com/yzecharia/chip-design-verification-labs/tree/main/lab6_pwm_rgb_led_controller) – an sRGB pixel from the PC drives an RGB LED through a gamma table in Block RAM, CIE scaling and three PWM channels, and the PWM values go back over UART. 17 modules on one 100 MHz clock. Timing met with 2.84 ns of slack; 424 LUTs, 535 flip-flops, one BRAM tile.
- [**Lab 7**](https://github.com/yzecharia/chip-design-verification-labs/tree/main/lab7_register_files_dds_pwm) – the same LED controller, now controlled from the PC through four register files: a write message with a 24-bit address and 32-bit data sets a register, a read message gets it back over UART, and a DDS with a 512-entry sine table runs breath and rainbow patterns on the two RGB LEDs. 29 modules on one 100 MHz clock, asynchronous reset with a synchronized release plus a software reset from a register, synchronizers on the asynchronous inputs, `create_clock` and `set_false_path` constraints. Timing met with 0.254 ns of slack; 1898 LUTs, 1044 flip-flops, 6 DSP blocks, no BRAM, and a bitstream with zero warnings.

**What went wrong, and what I did about it**

- **Verification:** a self-checking testbench per module, 126 immediate assertions and 20 SVA properties in xsim ([summary](https://github.com/yzecharia/chip-design-verification-labs/blob/main/lab7_register_files_dds_pwm/results/1_simulation/simulation_summary.txt)), then the board, where every register write is read back over UART.
- **A bug that came from two labs back:** the UART receiver never checked the stop bit, so a frame with a framing error was accepted as a good byte. The reviewer of my Lab 5 report found it. `done` now rises only if the line is 1 in the middle of the stop bit, and the testbench has a frame with stop bit 0.
- **Sampling error:** 1736 clocks per bit don't divide by 16, so the old 16-tick receiver drifted 77 clocks (4.4 % of a bit) by the stop bit. One counter from 0 to 1735 brings it to 1.06 clocks with the same 11 flip-flops.
- **Address decode:** both branches of a `case` in `sys_rgf` had the same address, so one register could not be read. Two testbenches failed on it and synthesis warned about it.
- Flip-flops are counted from the RTL per module (1169) and reconciled against the synthesis report (1044), with every difference explained.
- In Lab 6, 13 of the 17 testbenches are mine. Four were generated with AI under the course deadline, and the lab README says which.

<p align="center">
  <a href="https://github.com/yzecharia/chip-design-verification-labs/tree/main/lab7_register_files_dds_pwm/board_test">
    <img src="https://raw.githubusercontent.com/yzecharia/chip-design-verification-labs/main/lab7_register_files_dds_pwm/board_test/board_1_overview.jpg" alt="Nexys A7 running Lab 7: LD17 is blue, LD16 is red, and the display shows the selected LED and its pixel" width="640">
  </a>
  <br>
  <sub>Lab 7 on the board: the PC set LED16 to red and LED17 to blue through the registers, and the display shows the selected LED and its pixel, 10 00 00 40.</sub>
</p>

## Also

- [**alu-uvm-testbench**](https://github.com/yzecharia/alu-uvm-testbench) – a UVM 1.2 testbench around a small ALU, written while working through *The UVM Primer*: tester and driver over a TLM FIFO, monitors on analysis ports, scoreboard, functional coverage, two tests passing in xsim. No sequences yet; that is the next chapter.
- [**hdl-bits-solutions**](https://github.com/yzecharia/hdl-bits-solutions) – most of HDLBits from the flip-flops chapter onward, one module per problem with a schematic next to it.

## Tools & skills

- **HDL:** Verilog, SystemVerilog (packages, structs, enums, `generate`, parameterised modules)
- **Verification:** directed self-checking testbenches, immediate assertions, SVA properties, waveform review in xsim and SPV TraceWave
- **FPGA flow:** Vivado (xsim, lint, synthesis, implementation, XDC constraints, timing and utilization reports)
- **Simulation:** Vivado xsim, SPV TraceSim
- **Boards:** Digilent Nexys A7-100T, Basys3
- **Also:** UART bring-up with tio and CoolTerm, block and state diagrams, Git
