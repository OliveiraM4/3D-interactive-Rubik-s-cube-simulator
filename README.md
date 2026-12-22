# 3D interactive Rubik's cube simulator & solver

a desktop Python application built with Tkinter, NumPy, and OpenCV that lets you scan a physical cube with your webcam or scramble and twist a 3D cube directly. Powered by the Kociemba library, it solves any 3×3 Cube in 20 moves or fewer 

# Technologies
- Python 3 – programming language
- Tkinter – Desktop GUI, custom 3D software renderer, and live 3-ring permutation diagram
- NumPy – 3D rotation matrices, vector math, and calculations
- OpenCV – Live webcam capture, 3×3 scanning HUD, and CIE Lab color calibration
- Kociemba – Two-Phase Algorithm library for solving any 3×3 cube in 20 moves or fewer

# What you can do with 3D-RBCS

Interact with the 3D Cube: Click and drag to twist its layer, drag the background to freely orbit the cube, and scroll to zoom in or out.

Keyboard Controls : Turn faces directly with keyboard shortcuts (f, u, r, b, l, d for clockwise; uppercase for counter-clockwise) and undo or redo moves with the arrow keys.

Webcam Cube Scanner: Scan all 6 faces of a real Rubik's Cube using your webcam to load your physical cube straight into the 3D simulator.

Optimal 3×3 Solver: Generate random 20-move scrambles or scan your own cube, then compute a solution in 20 moves or fewer using the Kociemba Algorithm.

# The process

I started of by building a Numpy cube enviromment. Then, I added a 3D Matplotlib vizualizer to the code. To this point users could only play around with the cube by clicking and draging it. But random scramble and solve features where non existent.

Next, I switched to Tkinter desktop GUI because I noticed MatLab wasnt the right tool for my project. Then, I started working on a random scramble feature. I used libraries "random" and "re" to select randomly select a face of the cube and a apply a turn modifier. "tkinter" and "tkinter.ttk" renders the Scramble button and schedules the 60 FPS animation loop "(root.after(16, self._tick))".

Onto the longest/hardest part of the build, the cube solving feature.
If you haven't noticed by now Rubik's cubes are Liner algebra, here's how : 
* **Cubelets as 3D Vectors:** Placing the origin at the fixed center core gives every cubie a 3D coordinate vector with integer entries (such as $\{-1, 0, 1\}^3$ or $\{-2, 0, +2\}^3$ in our engine). Taking the Manhattan norm of a cubie's position vector even classifies its type automatically `1` for centers, `2` for edges, and `3` for corners.
![Cubies as 3D vectors](docs/cubie-vectors.svg)
* **Colors & Sticker Normals as Basis Vectors:** Because the six center pieces never leave their axes, each face direction maps directly to a unit basis vector ($\pm \mathbf{e}_x, \pm \mathbf{e}_y, \pm \mathbf{e}_z$).
![Face normals as basis vectors](docs/face-normals.svg)
* **Moves as Matrix Multiplications:** Every 90° face turn is simply a 3D rotation matrix around an axis. Selecting a layer boils down to checking coordinates along the turn's axis (a dot product), and turning the layer multiplies each selected cubie's position and sticker vectors by an exact integer rotation matrix in $SO(3, \mathbb{Z})$—guaranteeing zero floating-point drift no matter how many turns you make.
![U turn as a rotation matrix](docs/layer-rotation.svg)

So a cube is solved when every cubie's rotated sticker directions match their home face orientations. With that in mind it was now my turn to have a crack at solving it.
While building the solver, I first tried solving the cube from scratch using **exact 3D math and `if/else` statments ** through the **Layer-by-Layer (LBL) macros** method (Cross → Bottom Corners → Middle Edges → Top Cross → OLL → PLL). I managed to solve it, but it wasnt effective, it took on average around **120-145 moves ** to solve a random scramble.

In the final version, I switched to the **`kociemba` library** (Herbert Kociemba's Two-Phase Algorithm) as the primary solver. Instead of chaining hard coded if statements, Kociemba uses group-theoretic subgroup reduction ($G \to H \to \{e\}$) with IDA* search and pruning tables to solve **any** 3×3 cube random scramble in **20 moves or fewer** in milliseconds.
