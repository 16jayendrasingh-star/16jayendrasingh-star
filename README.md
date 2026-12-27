<p align="center">
  <img src="assets/banner.svg" alt="Jayendra Singh — Robotics, Computer Vision, and Scientific & Applied ML" width="100%" />
</p>

<h3 align="center">Engineering student building sim-to-real robotics, scientific ML pipelines, and tested open-source tools</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/16jayendrasingh/">
    <img src="https://img.shields.io/badge/LinkedIn-16jayendrasingh-0F172A?style=for-the-badge&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" />
  </a>
  <a href="https://huggingface.co/Jayendra16">
    <img src="https://img.shields.io/badge/Hugging_Face-Jayendra16-0F172A?style=for-the-badge&logo=huggingface&logoColor=FFD21E" alt="Hugging Face" />
  </a>
  <a href="mailto:16jayendrasingh@gmail.com">
    <img src="https://img.shields.io/badge/Email-16jayendrasingh%40gmail.com-0D9488?style=for-the-badge&logo=gmail&logoColor=FFFFFF" alt="Email" />
  </a>
  <a href="https://github.com/16jayendrasingh-star?tab=repositories">
    <img src="https://img.shields.io/badge/GitHub-All_Repositories-1E293B?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="All Repositories" />
  </a>
</p>

---

### About

Engineering undergraduate in India working at the intersection of **robotics**, **computer vision**, and **applied / scientific ML**. I focus on taking ideas end-to-end — from simulation and experimental benchmarks to real hardware and deployable tools — and contributing regression-tested bug fixes to **ArduPilot** (`MAVProxy`, `pymavlink`) and **JdeRobot**. Most of my work lives in **Python** and **C++**.

---

### Selected Work

| Project | Summary | Highlights & Proof | Links |
| :--- | :--- | :--- | :--- |
| **[Pluto Swarm](https://github.com/16jayendrasingh-star/pluto-swarm-sim-main)** | ROS 2 Jazzy multi-quadrotor sim-to-hardware stack (Gazebo Harmonic, RealSense D455 ArUco tracking, CBS+ planner, failsafe supervisor) | Sim + real indoor flights · **~500 tests** | [Code](https://github.com/16jayendrasingh-star/pluto-swarm-sim-main) |
| **[CycleSight](https://github.com/16jayendrasingh-star/cyclesight)** | Early battery lifetime prediction (10–100 cycles) with cross-batch validation, external transfer studies, and a FastAPI + Next.js demo | **124 MATR cells** · **150 checkpoints** · **3 external sets** (CLO, HUST, CALCE) · conformal/CV+ coverage audit (`55.8%` @ 90% nominal) | [Code](https://github.com/16jayendrasingh-star/cyclesight) · [Brief](https://github.com/16jayendrasingh-star/cyclesight/blob/main/artifacts/paper/study_brief.pdf) |
| **[ResearchMind](https://github.com/16jayendrasingh-star/Multi-agent-RAG)** | 4-stage multi-agent web research workflow (`Search → Scrape → Write → Critique`) with CLI runner and Streamlit BYOK interface | Modular LangGraph pipeline · **8 unit tests** | [Code](https://github.com/16jayendrasingh-star/Multi-agent-RAG) · [Live](https://multi-agent-rag-by-jayendra.streamlit.app/) |
| **[Real-Time Digit Classifier](https://github.com/16jayendrasingh-star/Real-Time-Digit-Classifier)** | Handwritten-digit CNN with polarity-inversion preprocessing and standalone Gradio server | **99.12% test accuracy** (10k MNIST) · training curves & confusion matrix | [Code](https://github.com/16jayendrasingh-star/Real-Time-Digit-Classifier) · [Space](https://huggingface.co/spaces/Jayendra16/Real-Time-Digit-Classifier) |

---

### Open Source

| Reference | Status | Contribution |
| :--- | :---: | :--- |
| **[ArduPilot/MAVProxy #1841](https://github.com/ArduPilot/MAVProxy/pull/1841)** | ![Merged](https://img.shields.io/badge/merged-059669?style=flat-square) | Fixed `MISSION_ITEM_INT` altitude scaling in `mavproxy_wp.get_loc()` (preventing a 100× altitude drop on `wp split`) + unit tests. |
| **[ArduPilot/pymavlink #1389](https://github.com/ArduPilot/pymavlink/pull/1389)** | ![Merged](https://img.shields.io/badge/merged-059669?style=flat-square) | Fixed trailing-zero stripping in `tools/extract_parms.py` (hex integers, scientific notation, `0x0` `IndexError`) + unit tests. |
| **[ArduPilot/MAVProxy #1850](https://github.com/ArduPilot/MAVProxy/pull/1850)** | ![Open](https://img.shields.io/badge/open-0284C7?style=flat-square) | Fixed `SECURE_COMMAND` reply validation, `GET_PUBLIC_KEYS` offset indexing, 32-byte key check, and 4-key payload limit + regression tests. |
| **[ArduPilot/pymavlink #1410](https://github.com/ArduPilot/pymavlink/pull/1410)** | ![Open](https://img.shields.io/badge/open-0284C7?style=flat-square) | Prevented out-of-bounds reads on truncated `FMT` records in `dfindexer/dfindexer.c` + regression tests. |
| **[JdeRobot/RoboticsAcademy #4225](https://github.com/JdeRobot/RoboticsAcademy/issues/4225)** | ![Closed](https://img.shields.io/badge/closed-64748B?style=flat-square) | Reported `cpp-ros2` starter template compile errors (undeclared `timer_` member and missing `std::chrono_literals`). |
| **[JdeRobot/jderobot-commsmanager #8](https://github.com/JdeRobot/jderobot-commsmanager/issues/8)** | ![Open](https://img.shields.io/badge/open-0284C7?style=flat-square) | Reported `unsubscribe()` / `subscribeOnce()` listener-removal bugs with a standalone Node.js reproduction. |

---

### Tech Stack

| Domain | Tools & Frameworks |
| :--- | :--- |
| **Robotics & Vision** | `ROS 2 (Humble / Jazzy)` · `Gazebo Harmonic` · `PyBullet` · `MAVLink / pymavlink` · `OpenCV` · `RealSense D455 / ArUco` |
| **ML & Scientific Computing** | `Python` · `PyTorch` · `TensorFlow / Keras` · `scikit-learn` · `LightGBM` · `LangGraph` · `Gradio` |
| **Systems & Engineering** | `C++` · `FastAPI` · `Next.js` · `Linux` · `Docker` · `Git` · `pytest` · `ruff` |
