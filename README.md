# MERA | Hybrid Operating Room Simulation

MERA (Medical Robot Assistant) is a standalone LabVIEW simulation of a hybrid operating room. It shows how the operating table, imaging equipment and robotic arms move together in an eight-phase scenario. It does not connect to medical equipment and is not intended for clinical use.

![MERA simulation](HOR_4.JPG)

MERA 33 G uses two native LabVIEW 3D Picture Controls. Switch between the room view and **Patient View**, move either camera independently with the mouse, or scrub **Timeline** to inspect a specific point in the sequence. Use **Speed** to change the playback rate during a live run. SpaceMouse is not supported in this build.

[Watch the MERA simulation](https://www.youtube.com/watch?v=bnEHQE_WrWE). The video shows the same scenario as 33 G, with a different interface.

## Run on Windows

1. Install the [NI LabVIEW 2026 Q3 Run-Time Engine for Windows (64-bit)](https://www.ni.com/en/support/downloads/software-products/download.labview-runtime.html).
2. Download `MERA-33-G-Windows-x64.zip` from [Releases](https://github.com/FEBOLAB/MERA-LabVIEW/releases) and extract the whole archive.
3. Run `MERA.exe` from the extracted folder. Keep the models and data alongside it.

**Graphics:** Tested on Windows 11 on a system with an NVIDIA GeForce RTX 4070 Laptop GPU. For smoother 3D playback, use a dedicated GPU (NVIDIA or AMD) if available.

## Open or build the LabVIEW project

Download `MERA-33-G-Source-LabVIEW-2026.zip` from Releases and open `MERA 33 G.lvproj` in LabVIEW 2026 Q3 for Windows (64-bit). To build the EXE, use **Build Specifications → MERA 33 G → Build** with NI Application Builder.

**Project:** FEBOLAB. **3D models:** sourced from GrabCAD.
