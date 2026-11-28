# Feistel Network Block Cipher: Design and Cryptanalysis

A two-part team project for CMSC 443 (Cryptology) at the University of Maryland, Baltimore County (UMBC). In Part 1, we designed and implemented our own Feistel block cipher in Python. In Part 2, we analyzed another team's cipher to find weaknesses in its design.

## Overview

A Feistel network splits each block into left and right halves and runs several rounds that mix one half into the other using a round function and a round key. Because decryption uses the same structure with the round keys in reverse order, the round function itself does not need to be invertible.

The cipher in this project uses a 32-bit block (two 16-bit halves) and a 32-bit key.

## Part 1: Cipher Design

**Notebook:** `Project_P1_DF__CL_Feistel.ipynb`

- **Substitution (S-box):** The 16-bit input is split into four 4-bit nibbles, and each nibble goes through its own 4-bit substitution. Each substitution is built by combining four Boolean functions in a different order, so every nibble is transformed differently.
- **Round function:** XORs the right half with the round key, then applies the S-box layer.
- **Key schedule:** Splits the 32-bit key into two 16-bit halves, rotates the left half left and the right half right, then applies a permutation. Which permutation is used depends on two bits of the key itself. The permutation tables are adapted from those used in IBM's RACF.
- **Encryption and decryption:** Four Feistel rounds, with decryption applying the round keys in reverse.
- **Byte-array mode:** `tcrypt` and `tdcrypt` encrypt and decrypt byte data in ECB mode, padding the input as needed.

## Part 2: Cryptanalysis of Another Team's Cipher

**Notebook:** `Part_Two_of_CMSC_443_Project_Team_8_Feistel_Network.ipynb`

We reviewed Team 8's Feistel cipher and tested each component:

- **S-box analysis:** Their S-box is based on a majority function. Because a 4-bit input can have a tie between 0s and 1s, the function is not balanced. We built a difference distribution table to study how input differences carry through to the output.
- **Key schedule analysis:** Their key schedule uses only bit shifts and XOR, so it is entirely linear. It also splits the 32-bit key using floor division by 2 instead of separating it into two 16-bit halves, producing round key inputs of up to 31 bits.
- **Encryption and decryption check:** We traced the round function and confirmed that their decryption correctly inverts encryption.

## Usage

Both parts are Jupyter notebooks and run in Jupyter or Google Colab with no external packages.

1. Open a notebook in Jupyter or upload it to [Google Colab](https://colab.research.google.com/).
2. Run the cells from top to bottom. Later cells depend on functions defined earlier.

## Authors

DeMarko Fulcher and CL

> This was a course project. If you are currently taking this course, please follow your instructor's academic integrity policy.
