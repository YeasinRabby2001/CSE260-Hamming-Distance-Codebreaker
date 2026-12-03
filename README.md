# Hamming Distance Codebreaker

A combinational logic circuit for a two-player code-guessing game.
Player 1 sets a 4-bit secret **Code**, Player 2 enters a 4-bit **Guess**.
The circuit counts how many bits are wrong (the **Hamming distance**, 0–4),
shows it on a 7-segment display, and turns on a green **Unlocked** LED when
the guess is fully correct.

**Course:** CSE260 – Digital Logic Design, BRAC University

## Live simulation

▶️ **[Open the circuit in Falstad](https://www.falstad.com/s.py?s=fTnPcO)**: click the
input switches to change the Code and Guess bits.

The circuit file is also included as `circuit.txt`. To load it, open
[Falstad](https://www.falstad.com/circuit/circuitjs.html) and choose
**File → Open File…**

## Allowed ICs / gates

XOR, AND, OR, NOT, 7-Segment Decoder

## How it works

### 1. Find the wrong bits (4 XOR gates)

```
d3 = C3 ⊕ G3    d2 = C2 ⊕ G2    d1 = C1 ⊕ G1    d0 = C0 ⊕ G0
```

Each `dᵢ` is 1 where the Guess bit differs from the Code bit.

### 2. Count the 1s with half adders (XOR + AND)

A half adder adds two bits: **sum = XOR**, **carry = AND**.

| Stage | Inputs | Sum | Carry |
|---|---|---|---|
| HA1 | d3, d2 | s1 = d3 ⊕ d2 | c1 = d3 · d2 |
| HA2 | d1, d0 | s2 = d1 ⊕ d0 | c2 = d1 · d0 |
| HA3 | s1, s2 | **Q0** = s1 ⊕ s2 | c3 = s1 · s2 |

```
Q1 = c1 ⊕ c2 ⊕ c3
Q2 = c1 · c2
```

`Q2 Q1 Q0` is the number of wrong bits in binary.

### 3. Display

`Q2 Q1 Q0` feeds the BCD-to-7-segment decoder (inputs I2 I1 I0; I3 tied to
ground), which drives a 7-segment display.

### 4. Unlocked LED

```
Unlocked = NOT(d3 + d2 + d1 + d0)
```

It's ON only when every bit matches.

## Count truth table

| Wrong bits | Q2 Q1 Q0 | Display | Unlocked |
|---|---|---|---|
| 0 | 000 | 0 | 1 |
| 1 | 001 | 1 | 0 |
| 2 | 010 | 2 | 0 |
| 3 | 011 | 3 | 0 |
| 4 | 100 | 4 | 0 |

## Test cases

| Code | Guess | XOR (d3–d0) | Display | Unlocked |
|---|---|---|---|---|
| 1101 | 1001 | 0100 | 1 | 0 |
| 0110 | 0110 | 0000 | 0 | 1 |
| 1010 | 0111 | 1101 | 3 | 0 |
| 0000 | 1111 | 1111 | 4 | 0 |
| 0000 | 0011 | 0011 | 2 | 0 |

## Screenshots

**0 wrong bits (Unlocked):** Set 0110, Guess 0110
![0110 vs 0110](0110_0110_Check.png)

**1 wrong bit:** Set 0000, Guess 0001
![0000 vs 0001](0000_0001_Check.png)

**1 wrong bit:** Set 1101, Guess 1001
![1101 vs 1001](1101_1001_Check.png)

**2 wrong bits:** Set 0000, Guess 0011
![0000 vs 0011](0000_0011.png)

**3 wrong bits:** Set 1010, Guess 0111
![1010 vs 0111](1010_0111_Check.png)

**4 wrong bits:** Set 0000, Guess 1111
![0000 vs 1111](0000_1111_Check.png)

## Component list

| IC | Function | Qty |
|---|---|---|
| 7486 | Quad 2-input XOR | 3 |
| 7408 | Quad 2-input AND | 1 |
| 7432 | Quad 2-input OR | 1 |
| 7404 | Hex NOT | 1 |
| 7448 | BCD to 7-segment decoder | 1 |
| — | Common-cathode 7-segment display | 1 |
| — | Green LED (Unlocked) | 1 |
