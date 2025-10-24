# Haskell Random Art Generator

A functional art generator written in Haskell that uses randomly constructed mathematical expressions to create visually unique patterns.  
The program demonstrates recursion, higher-order functions, and functional randomness to generate color-based pixel art.

## Overview
This project explores how complex, visually appealing images can emerge from simple recursive mathematical definitions.  
Each run constructs random expressions that map coordinates `(x, y)` to RGB values. These expressions are recursively defined, showcasing the expressive power of pure functions.

### Core Concepts
- **Recursion and Tail Recursion:** Functions call themselves to evaluate expression trees efficiently.
- **Random Expression Trees:** Each image is defined by random compositions of trigonometric and arithmetic functions.
- **Functional Purity:** No mutable state—image generation is entirely deterministic from the random seed.
- **Mathematical Composition:** Combines functions like `sin`, `cos`, `average`, and `mult` to define RGB intensity per pixel.

## Files
| File | Purpose |
|------|----------|
| `RandomArt.hs` | Core logic for generating random expression trees and rendering art |
| `TailRecursion.hs` | Utility and helper functions using tail recursion |
| `stack.yaml`, `hw2-random-art.cabal` | Project and build configuration |
| `Setup.hs` | Stack setup file |
| `Makefile` | Build and run shortcuts |

## How It Works
1. The program constructs a random function tree.
2. Each function tree maps normalized coordinates to a value in the range `[-1, 1]`.
3. Those values are scaled to RGB components.
4. The resulting pixels are assembled into a PPM image.

## Build and Run
Build with Stack:
```bash
stack build