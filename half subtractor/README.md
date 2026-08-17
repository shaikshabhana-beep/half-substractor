# Half Subtractor

## Description

A Half Subtractor is a combinational logic circuit used to subtract two 1-bit binary numbers. It produces two outputs: Difference and Borrow.

## Inputs

* A – Minuend
* B – Subtrahend

## Outputs

* Difference
* Borrow

## Logic Equations

* Difference = A XOR B
* Borrow = NOT A AND B

## Truth Table

| A | B | Difference | Borrow |
| - | - | ---------- | ------ |
| 0 | 0 | 0          | 0      |
| 0 | 1 | 1          | 1      |
| 1 | 0 | 1          | 0      |
| 1 | 1 | 0          | 0      |

## Files

* `half_subtractor.v` – Verilog design code
* `half_subtractor_tb.v` – Testbench
* `expected_output.txt` – Expected simulation output

## Tools

* Verilog
* Icarus Verilog / ModelSim / Vivado
