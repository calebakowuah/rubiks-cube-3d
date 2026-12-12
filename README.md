# 3D Rubik's Cube Tutor

An interactive 3D Rubik's Cube written in Python with [VPython](https://vpython.org/). It helps learners see exactly how each move turns the cube, one step at a time.

The cube uses the standard colour scheme: green front, white top, red right.

## Features

- Animated 3D cube made of 26 individual pieces
- Type any algorithm in standard notation (for example `R U R' U' F2`) and play it move by move
- Step forward, step back, or play the whole algorithm
- Undo the last move or reset to a solved cube
- Random 20-move scramble
- Three animation speeds: Slow, Normal and Fast
- Camera buttons to view the cube from any side, plus scroll to zoom

## Move notation

| Symbol | Meaning |
|---|---|
| R, L | Right, Left face |
| U, D | Up, Down face |
| F, B | Front, Back face |
| `'` | Turn counterclockwise (for example `R'`) |
| `2` | Turn 180 degrees (for example `U2`) |

All turns are described as if you are looking straight at that face.

## How to run

1. Install Python 3.
2. Install VPython:
   ```
   python3 -m pip install -r requirements.txt
   ```
3. Start the program:
   ```
   python3 rubiks_3d_tutor.py
   ```

VPython opens the 3D cube in your web browser.

## Problems I solved while building it

**Pieces drifting out of place.** After many turns, the cube's pieces slowly moved away from their correct positions. Each rotation is done in many small steps, and tiny floating-point rounding errors added up with every move. The fix was to "snap" every piece back to its exact grid position after each completed turn (see `Cubie.snap`).

**Buttons pressed during an animation.** Pressing a button while a face was still turning could start a second move on top of the first and leave the cube in an impossible state. A `busy` flag now blocks new commands until the current move has finished.

**Animation speed.** Earlier versions counted animation frames, so the real speed depended on how fast the computer was. This version measures real elapsed time, so each speed setting takes the same time on any machine.

## Ideas for future work

- Make scrambles play faster than normal moves
- Add guided lessons for the beginner method and CFOP (Cross, First Two Layers, Orientation of the Last Layer, Permutation of the Last Layer)
- Let users type a scramble and solve it on screen
