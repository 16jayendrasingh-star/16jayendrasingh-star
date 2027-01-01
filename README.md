<p align="center">
  <img src="assets/banner.svg" alt="Jayendra Singh — Robotics, Computer Vision, and Scientific & Applied ML" width="100%" />
</p>

<h3 align="center">Engineering student building sim-to-real robotics, scientific ML pipelines, and tested open-source tools</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/16jayendrasingh/">
    <img src="assets/badges/linkedin.svg" alt="LinkedIn" height="28" />
  </a>
  <a href="https://huggingface.co/Jayendra16">
    <img src="assets/badges/huggingface.svg" alt="Hugging Face" height="28" />
  </a>
  <a href="mailto:16jayendrasingh@gmail.com">
    <img src="assets/badges/email.svg" alt="Email" height="28" />
  </a>
  <a href="https://github.com/16jayendrasingh-star?tab=repositories">
    <img src="assets/badges/github.svg" alt="All Repositories" height="28" />
  </a>
</p>

---

### About

Engineering undergraduate in India working at the intersection of **robotics**, **computational physics & materials**, and **applied / scientific ML**. I focus on taking ideas end-to-end — from numerical solvers and experimental benchmarks to real hardware and reproducible tools — and contributing regression-tested bug fixes to **ArduPilot** (`ardupilot`, `MAVProxy`, `pymavlink`), **JdeRobot**, **AUTODIAL**, **ISSP/PHYSBO**, and **NIMS-DA/nimo**. Most of my work lives in **Python** and **C++**.

---

### Selected Work

| Project | Summary | Highlights & Proof | Links |
| :--- | :--- | :--- | :--- |
| **[LPBF Thermal Simulator](https://github.com/16jayendrasingh-star/lpbf-thermal-simulator)** | Moving-laser melt-pool simulator for **IN625, IN718, and Ti-6Al-4V** combining a reduced heat-source model, 3D enthalpy conduction, experimental 3D melt flow, and a Streamlit lab | **v4.0.0 release** · matched benchmarks on IN625 (`34`), IN718 (`6`), and Ti-6Al-4V (`7`) settings · resolution & uncertainty studies | [Code](https://github.com/16jayendrasingh-star/lpbf-thermal-simulator) · [Release](https://github.com/16jayendrasingh-star/lpbf-thermal-simulator/releases/tag/v4.0.0) · [Brief](https://github.com/16jayendrasingh-star/lpbf-thermal-simulator/blob/main/docs/v4.pdf) |
| **[Auxetic Studio](https://github.com/16jayendrasingh-star/auxetic-studio)** | Inverse design tool for auxetic lattice sheets with Gmsh finite element analysis, robust width-variation search, 3D solid/buckling checks, local dashboard, and SHA-256 verified STL export | `0.1.0-rc3` · seed-7 target `−0.50` → `−0.5172` · external benchmark against **9 published ABS tests** · pytest + Node CI | [Code](https://github.com/16jayendrasingh-star/auxetic-studio) |
| **[Pluto Swarm](https://github.com/16jayendrasingh-star/pluto-swarm-sim-main)** | ROS 2 Jazzy multi-quadrotor sim-to-hardware stack (Gazebo Harmonic, RealSense D455 ArUco tracking, CBS+ planner, failsafe supervisor v5) | Sim + real indoor flights (up to 4 drones) · **~500 tests** | [Code](https://github.com/16jayendrasingh-star/pluto-swarm-sim-main) |
| **[CycleSight](https://github.com/16jayendrasingh-star/cyclesight)** | Early battery lifetime prediction (10–100 cycles) with cross-batch validation, external transfer studies, and a FastAPI + Next.js demo | **124 MATR cells** · **150 checkpoints** · **3 external sets** (CLO, HUST, CALCE) · conformal/CV+ coverage audit (`55.8%` @ 90% nominal) | [Code](https://github.com/16jayendrasingh-star/cyclesight) · [Brief](https://github.com/16jayendrasingh-star/cyclesight/blob/main/artifacts/paper/study_brief.pdf) |
| **[ResearchMind](https://github.com/16jayendrasingh-star/Multi-agent-RAG)** | 4-stage multi-agent web research workflow (`Search → Scrape → Write → Critique`) with CLI runner and Streamlit BYOK interface | Modular LangGraph pipeline · **8 unit tests** | [Code](https://github.com/16jayendrasingh-star/Multi-agent-RAG) · [Live](https://multi-agent-rag-by-jayendra.streamlit.app/) |
| **[Real-Time Digit Classifier](https://github.com/16jayendrasingh-star/Real-Time-Digit-Classifier)** | Handwritten-digit CNN with polarity-inversion preprocessing and standalone Gradio server | **99.12% test accuracy** (10k MNIST) · training curves & confusion matrix | [Code](https://github.com/16jayendrasingh-star/Real-Time-Digit-Classifier) · [Space](https://huggingface.co/spaces/Jayendra16/Real-Time-Digit-Classifier) |

---

### Open Source

#### Pull Requests

| Reference | Status | Contribution |
| :--- | :---: | :--- |
| **[ArduPilot/MAVProxy #1850](https://github.com/ArduPilot/MAVProxy/pull/1850)** | <img src="assets/badges/merged.svg" alt="merged" height="20" /> | Fixed `SECURE_COMMAND` reply validation, `GET_PUBLIC_KEYS` offset indexing, 32-byte key check, and 4-key payload limit + regression tests. |
| **[ArduPilot/MAVProxy #1841](https://github.com/ArduPilot/MAVProxy/pull/1841)** | <img src="assets/badges/merged.svg" alt="merged" height="20" /> | Fixed `MISSION_ITEM_INT` altitude scaling in `mavproxy_wp.get_loc()` (preventing a 100× altitude drop on `wp split`) + unit tests. |
| **[ArduPilot/pymavlink #1414](https://github.com/ArduPilot/pymavlink/pull/1414)** | <img src="assets/badges/merged.svg" alt="merged" height="20" /> | Omitted tlog timestamps when `mavextract` converts `.log` files to `.bin` + regression tests. |
| **[ArduPilot/pymavlink #1410](https://github.com/ArduPilot/pymavlink/pull/1410)** | <img src="assets/badges/merged.svg" alt="merged" height="20" /> | Prevented out-of-bounds reads on truncated `FMT` records in `dfindexer/dfindexer.c` + regression tests. |
| **[ArduPilot/pymavlink #1389](https://github.com/ArduPilot/pymavlink/pull/1389)** | <img src="assets/badges/merged.svg" alt="merged" height="20" /> | Fixed trailing-zero stripping in `tools/extract_parms.py` (hex integers, scientific notation, `0x0` `IndexError`) + unit tests. |
| **[ArduPilot/ardupilot #35937](https://github.com/ArduPilot/ardupilot/pull/35937)** | <img src="assets/badges/open.svg" alt="open" height="20" /> | `AP_DroneCAN`: keep `DUPLICATE_NODES` latched and NUL-terminate name. |
| **[ArduPilot/ardupilot #35919](https://github.com/ArduPilot/ardupilot/pull/35919)** | <img src="assets/badges/open.svg" alt="open" height="20" /> | `AP_CheckFirmware`: fix double offset in `read_bootloader()`. |
| **[ArduPilot/ardupilot #35918](https://github.com/ArduPilot/ardupilot/pull/35918)** | <img src="assets/badges/open.svg" alt="open" height="20" /> | `AC_Fence`: avoid semaphore leak loading `HOME_CIRCLE_INCLUSION` without home. |
| **[AUTODIAL/AutoEIS #173](https://github.com/AUTODIAL/AutoEIS/pull/173)** | <img src="assets/badges/open.svg" alt="open" height="20" /> | Prevent balanced series-parallel networks from collapsing into a single component. |
| **[AUTODIAL/AutoREC #36](https://github.com/AUTODIAL/AutoREC/pull/36)** | <img src="assets/badges/open.svg" alt="open" height="20" /> | Exclude unused circular buffer slots from row indexing. |
| **[issp-center-dev/PHYSBO #167](https://github.com/issp-center-dev/PHYSBO/pull/167)** | <img src="assets/badges/open.svg" alt="open" height="20" /> | Prevent integer overflow in `min_max_scaling`. |
| **[NIMS-DA/nimo #15](https://github.com/NIMS-DA/nimo/pull/15)** | <img src="assets/badges/open.svg" alt="open" height="20" /> | Reject candidate CSV rows whose width differs from the header. |

#### Issues Reported

| Reference | Status | Report |
| :--- | :---: | :--- |
| **[JdeRobot/RoboticsApplicationManager #327](https://github.com/JdeRobot/RoboticsApplicationManager/issues/327)** | <img src="assets/badges/closed.svg" alt="closed" height="20" /> | Reported `clean_enviroment()` deleting and recreating `/tmp` on `terminate_world` and `disconnect`. |
| **[JdeRobot/jderobot-commsmanager #8](https://github.com/JdeRobot/jderobot-commsmanager/issues/8)** | <img src="assets/badges/closed.svg" alt="closed" height="20" /> | Reported `unsubscribe()` / `subscribeOnce()` listener-removal bugs with a standalone Node.js reproduction. |
| **[JdeRobot/RoboticsAcademy #4225](https://github.com/JdeRobot/RoboticsAcademy/issues/4225)** | <img src="assets/badges/closed.svg" alt="closed" height="20" /> | Reported `cpp-ros2` starter template compile errors (undeclared `timer_` member and missing `std::chrono_literals`). |

---

### Tech Stack

| Domain | Tools & Frameworks |
| :--- | :--- |
| **Robotics & Vision** | `ROS 2 (Humble / Jazzy)` · `Gazebo Harmonic` · `PyBullet` · `MAVLink / pymavlink` · `OpenCV` · `RealSense D455 / ArUco` |
| **Simulation & Scientific ML** | `Python` · `Gmsh / FEA` · `NumPy / SciPy` · `PyTorch` · `TensorFlow / Keras` · `scikit-learn` · `LightGBM` · `LangGraph` · `Streamlit` · `Gradio` |
| **Systems & Engineering** | `C / C++` · `FastAPI` · `Next.js` · `Linux` · `Docker` · `Git` · `uv` · `pytest` · `ruff` |
