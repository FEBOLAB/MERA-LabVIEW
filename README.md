# MERA | LabVIEW 3D simulation

MERA (Medical Robot Assistant) is my standalone 3D visualization of a hybrid operating room. I built it in LabVIEW to show how the components of the system move together. It runs as a simulation without connected instruments.

![Original MERA 3D simulation in LabVIEW](HOR_4.JPG)

*Screenshot of the original version.*

[Watch the original demonstration on YouTube: Virtual automation with LabVIEW](https://www.youtube.com/watch?v=bnEHQE_WrWE)

## How it works

- **Scene:** Individual CAD models are assembled into a hierarchy of 3D components.
- **Motion:** The simulation updates the components in relation to one another so their coordinated motion is visible in the scene.
- **Interface:** The front panel presents the 3D view and controls for running the simulation.

## Run MERA 27

1. Download the MERA 27 ZIP from [Releases](https://github.com/FEBOLAB/MERA-LabVIEW/releases) when the release is available to you. Extract the whole archive and keep the folders together.
2. On Windows, open the included LabVIEW project in **LabVIEW 2026 (64-bit)** with the Web Browser Control and WebGL 2 support.
3. Open the **MERA 27** VI and select **Run**. Wait for the 3D scene to load. To end the simulation, use **STOP** on the Display tab.

The release archive includes the project, required SubVIs, all 41 VRML models, and the local Three.js renderer and its license. The original WRL files are also kept in this repository; the large patient model is tracked through Git LFS.

Tested on Windows with LabVIEW 2026 (64-bit) and an NVIDIA GeForce RTX 4070 Laptop GPU-equipped workstation. NVIDIA is not a stated requirement. Scene startup was verified from a fresh ZIP extraction; a fully offline run was not verified.

**Original design and implementation:** FEBOLAB.

