🧮 4-Bit Binary Adder – SystemVerilog Verification Project

This repository contains a simple 4-bit binary adder (DUT) and a self-checking SystemVerilog testbench designed to demonstrate fundamental digital design and verification skills.
The project focuses on combinational logic verification, directed testing, random stimulus, and automatic output checking, making it ideal as an introductory DV portfolio project.

📌 Project Highlights
✔️ 4-bit Binary Adder (DUT)

A clean, combinational digital block that performs:

4-bit binary addition

Carry-in support

Carry-out generation

Zero-delay combinational result

✔️ SystemVerilog Self-Checking Testbench

The verification environment automatically:

Generates random test vectors

Applies directed corner-case tests

Computes golden results using a reference model

Compares DUT output with expected output

Reports PASS/FAIL using $display and $error

Supports waveform dumping for debug


🎯 Verification Features

🔹 1. Directed Stimulus

Tests meaningful scenarios:

0 + 0

Max values (15 + 15)

Carry-in = 1 checks

Overflow cases

Symmetric inputs (e.g., 7 + 7)

🔹 2. Random Testing

100+ randomized combinations

Ensures broad input coverage

Helps detect edge-case mismatches

🔹 3. Golden Reference Model

Expected output is computed inside the testbench using:

expected = a + b + cin;


This ensures the DUT is checked against a trusted logic model.

🔹 4. Self-Checking Mechanism

The testbench automatically prints:

✔️ PASS – when DUT output matches
❌ FAIL – when mismatch occurs

No manual checking needed.
🧠 Concepts Demonstrated

This project highlights core verification concepts:

Combinational logic design

Self-checking testbench methodology

Reference model-based checking

Directed + random stimulus generation

Debugging using waveform analysis

Clean testbench structuring

SystemVerilog for functional verification

Perfect for building verification fundamentals before learning UVM.

📚 Learning Outcomes

Through this project, you will learn how to:

Model a combinational block in SystemVerilog

Build a structured testbench

Generate random test vectors

Validate outputs against a golden model

Use $error and $display for reporting

Run simulations across different EDA tools

Organize a verification project professionally

A great introductory DV project for your resume, GitHub, or portfolio.

👨‍💻 Author

Gopi Krishnan M
B.Tech – Electronics & Communication Engineering
VLSI | RTL | Verification | Embedded Systems

📧 Email: ipogmgk2004@gmail.com
