<p align="center">
  <img src="assets/banner.svg" alt="Jayendra Singh — Robotics, Computer Vision, and Applied ML" width="100%">
</p>

<h3 align="center">Building robotics simulation-to-hardware pipelines, real-time vision, and applied ML tools</h3>

<p align="center">
  <a href="https://huggingface.co/Jayendra16">
    <img src="https://img.shields.io/badge/Hugging_Face-Jayendra16-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face">
  </a>
  <a href="https://www.linkedin.com/in/16jayendrasingh/">
    <img src="https://img.shields.io/badge/LinkedIn-16jayendrasingh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="mailto:16jayendrasingh@gmail.com">
    <img src="https://img.shields.io/badge/Email-16jayendrasingh%40gmail.com-0D9488?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
  <a href="https://github.com/16jayendrasingh-star?tab=repositories">
    <img src="https://img.shields.io/badge/GitHub-Projects-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Projects">
  </a>
</p>

---

### About Me

I'm an engineering student in India focused on robotics, simulation-to-hardware systems, computer vision, and applied ML. I enjoy taking systems end-to-end — from Gazebo simulation and multi-agent planning to real indoor quadrotor flights — and hunting down subtle bugs in open-source robotics tooling like **ArduPilot** (`pymavlink`, `MAVProxy`) and **JdeRobot**. Most of my work lives in Python and C++, backed by focused regression tests.

---

### Selected Work

| Project | What It Does | Proof / Highlights | Links |
| :--- | :--- | :--- | :--- |
| **Pluto Swarm Framework** | ROS 2 Jazzy multi-quadrotor sim & real-hardware framework (Gazebo Harmonic, RealSense D455 ArUco, CBS+ planner, failsafe supervisor) | Sim + real indoor flights, **~500 tests** | [Code](https://github.com/16jayendrasingh-star/pluto-swarm-sim-main) |
| **ResearchMind** | 4-stage multi-agent web research workflow (`Search → Scrape → Write → Critique`) | Streamlit BYOK UI + CLI runner + **8 unit tests** | [Code](https://github.com/16jayendrasingh-star/Multi-agent-RAG) · [Live](https://multi-agent-rag-by-jayendra.streamlit.app/) |
| **Real-Time Digit Classifier** | MNIST CNN with polarity-inversion preprocessing & standalone Gradio server | **99.12% test accuracy** (10k images), curves & confusion matrix | [Code](https://github.com/16jayendrasingh-star/Real-Time-Digit-Classifier) · [Space](https://huggingface.co/spaces/Jayendra16/Real-Time-Digit-Classifier) |
| **Breeze Weather** | Zero-dependency ES6 weather dashboard with ~60fps canvas weather particles | Modular `css/` + `js/`, `localStorage` keys, Node tests | [Code](https://github.com/16jayendrasingh-star/breeze-weather-app) · [Live](https://16jayendrasingh-star.github.io/breeze-weather-app/) |

---

### Stack

**Robotics & Simulation:** `ROS 2 (Humble / Jazzy)` · `Gazebo Harmonic` · `PyBullet` · `MAVLink / pymavlink` · `Docker`  
**Vision & ML:** `OpenCV` · `ArUco / RealSense D455` · `TensorFlow / Keras` · `LangChain / LangGraph`  
**Core:** `Python` · `C++` · `Linux` · `Git` · `pytest`

---

### Open Source

- **[ArduPilot/MAVProxy#1841](https://github.com/ArduPilot/MAVProxy/pull/1841)** *(merged)* — Fixed `MISSION_ITEM_INT` altitude scaling in `mavproxy_wp.get_loc()` (preventing a 100× altitude drop on `wp split`) and added unit tests.
- **[ArduPilot/pymavlink#1389](https://github.com/ArduPilot/pymavlink/pull/1389)** *(merged)* — Fixed trailing-zero stripping in `tools/extract_parms.py` (hex integers, scientific notation, and `0x0` `IndexError`) and added unit tests.
- **[ArduPilot/MAVProxy#1850](https://github.com/ArduPilot/MAVProxy/pull/1850)** *(open)* — Fixed `SECURE_COMMAND` reply replay/operation validation, `GET_PUBLIC_KEYS` offset indexing, 32-byte key validation, and the 4-key payload limit with regression tests.
- **[ArduPilot/pymavlink#1410](https://github.com/ArduPilot/pymavlink/pull/1410)** *(open)* — Prevented out-of-bounds reads on truncated `FMT` records in `dfindexer/dfindexer.c` with regression tests.
- **[JdeRobot/RoboticsAcademy#4225](https://github.com/JdeRobot/RoboticsAcademy/issues/4225)** *(closed)* — Reported `cpp-ros2` starter template compilation errors (undeclared `timer_` member and missing `std::chrono_literals`).
- **[JdeRobot/jderobot-commsmanager#8](https://github.com/JdeRobot/jderobot-commsmanager/issues/8)** *(open)* — Reported `unsubscribe()` / `subscribeOnce()` listener-removal bugs with a standalone Node.js reproduction.

<!-- Replace with direct links as you open and merge PRs:
- **[JdeRobot/RoboticsAcademy#XXXX](https://github.com/JdeRobot/RoboticsAcademy/pull/XXXX)** — Brief description
-->

<!-- Uncomment once you have a steady contribution streak:
<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=16jayendrasingh-star&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</p>
-->
