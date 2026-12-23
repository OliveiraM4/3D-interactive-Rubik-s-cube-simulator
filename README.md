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

I started off by building a NumPy cube environment. Then I added a 3D Matplotlib visualizer. At that point, users could only play around with the cube by clicking and dragging it. Random scramble and solve features didn't exist yet.

Next, I switched to a Tkinter desktop GUI because I noticed Matplotlib wasn't the right tool for my project. Then I started working on a random scramble feature. I used the `random` library to pick a face and a turn modifier, and `re` to parse the move notation. `tkinter` and `tkinter.ttk` render the Scramble button and schedule the 60 FPS animation loop (`root.after(16, self._tick)`).

On to the longest and hardest part of the build: solving the cube. If you haven't noticed by now, Rubik's Cubes are linear algebra. Here's how:

* **Cubies as 3D vectors:** Picture the middle of the cube as point (0, 0, 0). Each cubie gets an integer position (x, y, z). The number of nonzero coordinates gives its type: `1` for a center, `2` for an edge, `3` for a corner.

  ![Cubies as 3D vectors](cubie-vectors.svg)

* **Stickers as direction vectors:** Each sticker points like an arrow: up, down, left, right, front or back ($\pm \mathbf{e}_x, \pm \mathbf{e}_y, \pm \mathbf{e}_z$). Face turns never move the six centers, so each direction has a fixed home color.

  ![Face normals as basis vectors](face-normals.svg)

* **Moves as matrix multiplications:** A dot product selects the layer to turn. The program then multiplies those positions and sticker directions by a 3×3 matrix that rotates them 90°. It contains only -1, 0 and 1, so rounding errors never build up.

  ![U turn as a rotation matrix](layer-rotation.svg)

So the cube is solved when every sticker points back to its home direction. With that in mind, it was my turn to have a crack at solving it. I first tried from scratch using exact 3D math and `if/else` statements with the **Layer-by-Layer (LBL)** method (Cross → Bottom Corners → Middle Edges → Top Cross → rest of OLL → PLL). It worked, but it wasn't efficient: it averaged **120-145 moves** per random scramble.

In the final version, I switched to the **`kociemba` library** (Herbert Kociemba's Two-Phase Algorithm) as the primary solver. Instead of chaining hard-coded if statements, it solves any 3×3 scramble in milliseconds, typically in around 20 moves.

To connect the simulator to a physical cube, I built a live webcam scanner with **OpenCV** (`cv2.VideoCapture(0)`). It overlays a centered 3×3 grid on the video and takes the median color from the inner patch of each cell. After a few tests, I noticed that the scanner worked fine under the right circumstances, but scanning all six sides was still slow. Low-quality webcams and poor lighting also made it mix up colors.

To guarantee you can always enter a cube even in poor lighting, I added a manual entry feature. It's pretty straightforward and takes a few minutes to fill out.

## How to run the project

### Prerequisites
Make sure you have **Python 3.8+** installed 

### 1. Clone the Repository
```bash
git clone https://github.com/pedroavelino02032007-sys/3D-interactive-Rubik-s-cube-simulator.git
cd 3D-interactive-Rubik-s-cube-simulator
```
### 2. (Optional) Create a Virtual Environment
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install Dependencies
Install the core libraries required for the 3D simulator, webcam scanner, and Kociemba solver:
```bash
pip install numpy opencv-python kociemba
```

*(Optional)* To enable **YOLO Instance Segmentation** for sticker detection, also install `ultralytics` and point `YOLO_MODEL_PATH` at the top of the script to your `.pt` weights file (without it, the scanner automatically falls back to the filtered 3×3 grid):
```bash
pip install ultralytics
```

### 4. Launch the App
```bash
python cube_scanner_solver.py
```
