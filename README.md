<p align="center">
  <img src="assets/header.svg" width="100%" alt="Dhafer Hamza Sfaxi, AI and software engineer. A schematic four-legged amphibious robot walking above water.">
</p>
<p align="center">
  Istanbul, Türkiye ·
  <a href="https://dhafer-hamza-sfaxi-portfolio.vercel.app">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/dhafer-hamza-sfaxi-ba0862253/">LinkedIn</a> ·
  <a href="mailto:dhaferhamzasfaxi1@gmail.com">Email</a>
</p>

I build intelligent systems end to end: safety and control software, embedded firmware, simulation and automated tests, LLM agents, cloud platforms and data pipelines.

- **Sea Lion amphibious robot**, a research project with Amity University Dubai: I build its AI autonomy module as a freelance contractor. I joined the project in 2026 while Research Assistant to Dr. George Tsaramirsis at the University of Wollongong in Dubai.
- **Technical Lead** at NovaFekra AI Solutions in 2026. I built NovaArc, an agentic IDE, and class24.ai.
- I work in Arabic, English and French.

---

## Boot log

```text
$ ./dhafer --status

[ OK ] location       Istanbul, Türkiye
[ OK ] languages      Arabic, English, French
[ OK ] databases      5+ years
[ OK ] ai_automation  3 years
[ OK ] ai_agents      2 years
[ RUN] sea_lion       AI autonomy module (freelance contractor)
[ .. ] bsc_software   AI specialization, Istanbul Atlas University
[ .. ] drone          autonomous drone, starting now
[WAIT] next_mission   open to AI engineering and robotics autonomy roles
```

## Project hangar

Robots, AI products and experiments. Blue cards are open: read the code, open an issue, send a pull request.

<table>
  <tr><td width="50%"><a href="#sea-lion-ai-autonomy-for-an-amphibious-robot"><img src="assets/cards/sea-lion.svg" width="100%" alt="Sea Lion: active. Amphibious robot: walks and swims. Autonomy, safety code, digital twin."></a></td><td width="50%"><a href="#the-drone-first-sketch"><img src="assets/cards/drone.svg" width="100%" alt="Autonomous Drone: starting. My next build. A drone that flies on its own. Notes will land here."></a></td></tr>
  <tr><td width="50%"><a href="https://github.com/dhafer-H-S/NovaArc-robotics"><img src="assets/cards/novaarc.svg" width="100%" alt="NovaArc: open source. Prompt to running app, in the browser. Built at NovaFekra. Apache 2.0."></a></td><td width="50%"><a href="https://github.com/dhafer-H-S/NovaArc-robotics"><img src="assets/cards/robotics.svg" width="100%" alt="NovaArc Robotics: open source. Robot idea to parts, wiring, firmware and simulation."></a></td></tr>
  <tr><td width="50%"><img src="assets/cards/class24.svg" width="100%" alt="class24.ai: built 2026. AI learning platform: tutor, RAG, adaptive testing, auto-grading."></td><td width="50%"><img src="assets/cards/art.svg" width="100%" alt="Art Gallerie Life: running. AI automation for creative tasks and customer service of an art store."></td></tr>
  <tr><td width="50%"><img src="assets/cards/dersly.svg" width="100%" alt="Dersly: in development. A new AI study application."></td><td width="50%"><img src="assets/cards/forma.svg" width="100%" alt="Forma AI: project. AI and computer-vision fitness app with an AI coach."></td></tr>
  <tr><td width="50%"><img src="assets/cards/video.svg" width="100%" alt="AI Video Coder: project. An agent that turns an idea into a coded video and renders it."></td><td width="50%"><a href="https://github.com/dhafer-H-S/GreenThumb"><img src="assets/cards/farming.svg" width="100%" alt="Smart Farming: public code. Crop and fertilizer advice, plant disease detection from leaf photos."></a></td></tr>
</table>

---

## The drone: first sketch

My next build is an autonomous drone. This is a starting idea, not a finished design. It reuses the rule from Sea Lion: the AI proposes, fixed code decides, the pilot can always take over.

```mermaid
flowchart LR
    C["Camera and sensors"] --> P["Perception"]
    P --> A["AI planner<br/>proposes a route"]
    A --> V{"Safety checks<br/>fixed code"}
    V -- pass --> F["Flight controller"]
    V -- fail --> H["Hold or land"]
    R["Pilot remote"] --> F
    F --> M["Motors"]
```

**Ideas on the table**

- Find and follow a target with on-board vision.
- Fly an inspection route and report what it sees.
- Send a drone ahead to scout for a ground or water robot.
- Test every behaviour in simulation before the first real flight.

---

## News and current work

| When | What | State |
|---|---|---|
| 2026 to present | **Sea Lion**: autonomy and safety software for an amphibious robot | 🟢 Active |
| Now | **Sea Lion skill layer**: typed skill plans, validator, behaviour tree | 🟡 In progress |
| Next | **Autonomous drone**: new build, first sketch above | 🟠 Starting |
| Next | **Sea Lion hardware bring-up**: from simulation to the real robot | ⚪ Not started |
| Open now | **[NovaArc](https://github.com/dhafer-H-S/NovaArc-robotics)**: public under Apache 2.0, pull requests welcome | 🔵 Open source |
| 2026 | **NovaArc** and **class24.ai**, built as Technical Lead at NovaFekra AI Solutions | ✅ Past role |

## Break the robot

Pick a failure. Click to see what stops it.

<details>
<summary><b>The IMU dies while underwater</b></summary>
<br>
In simulation, the robot reaches a safe state in 0.15 s.<br><br>
<img src="assets/sea-lion-safe-stop.gif" width="360" alt="Simulation of an IMU failure underwater">
</details>

<details>
<summary><b>The AI model proposes a bad plan</b></summary>
<br>
The model never sends motor commands. It only proposes a typed skill plan, and fixed code checks it first. This skill layer is still in progress.
</details>

<details>
<summary><b>The software stops talking to the firmware</b></summary>
<br>
The Teensy 4.1 firmware has its own watchdogs and a latching kill.
</details>

<details>
<summary><b>The pilot wants control back</b></summary>
<br>
The mode supervisor sits between every command source and the robot. It can always fall back to the pilot or to the safe state.
</details>

---

## Sea Lion: AI autonomy for an amphibious robot

Sea Lion is a research project with Amity University Dubai: an amphibious robot for search, rescue and underwater inspection. Each of its four legs carries a thruster, and rotating the leg re-aims the thrust, so the same joints serve walking on land and swimming underwater. Mission scenarios: shallow water, beach landing, flooded infrastructure and submerged tunnel inspection, with a design target of 30 m depth.

I build its autonomy and safety software and test it in simulation before it runs on hardware.

<table>
  <tr>
    <td align="center"><img src="assets/sea-lion-walk.gif" width="270" alt="Simulation of the crawl gait on land"><br><sub>Crawl gait on land</sub></td>
    <td align="center"><img src="assets/sea-lion-safe-stop.gif" width="270" alt="Simulation of an IMU failure underwater"><br><sub>IMU fails underwater: safe state in 0.15 s</sub></td>
    <td align="center"><img src="assets/sea-lion-swim.gif" width="270" alt="Simulation of the swim with a float module"><br><sub>Legs fold, then a 2.1 m swim</sub></td>
  </tr>
</table>

<sub>All three are MuJoCo simulation runs of the digital twin, not tests of the real robot.</sub>

```mermaid
flowchart LR
    M["On-board model<br/>proposes a typed skill plan"] --> V["Validator<br/>fixed code"]
    V --> BT["Behaviour tree<br/>one skill at a time"]
    BT --> S["Mode supervisor<br/>SAFE / MANUAL / ASSISTED / AI"]
    P["Pilot gamepad"] --> S
    S --> H["ROS 2 hardware node"]
    H --> F["Teensy 4.1 firmware<br/>watchdogs, latching kill"]
    F --> A["8 leg actuators (CAN)<br/>4 thrusters"]
    T["MuJoCo digital twin<br/>built from the CAD"] -. tests .-> S
    T -. tests .-> H
```

The AI never sends motor commands directly. It proposes a plan, fixed code checks it, and the supervisor can always fall back to the pilot or to the safe state.

| Part | Result |
|---|---|
| Mode supervisor and teleoperation | 77 tests pass |
| Firmware logic in C++17 | 19 tests, 3,504 checks pass |
| ROS 2 Humble stack (12 packages) | from 613 tests with 3 failures to 634 tests with 0 failures |
| Digital twin from the CAD assembly | 2,041 of 2,041 solids matched |
| Simulation campaign | 65 logged runs at 100 Hz, each with a pass or fail verdict |

Status: the supervisor, firmware logic, hardware node and digital twin are built and tested in simulation. The skill layer is in progress. Hardware bring-up comes next.

---

## NovaArc: an agentic IDE that runs in the browser

NovaArc is a full IDE in one browser tab: code editor, terminal, package manager, dev server and live preview. An LLM agent holds the same controls as the developer. The user describes what to build. The agent writes the files, installs the packages, starts the server, reads the errors and fixes them.

```mermaid
flowchart LR
    U["Developer<br/>prompt, voice, slash commands"] --> CM["Chat mode<br/>Agent / Plan / Ask"]
    CM --> LLM["LLM stream<br/>Vercel AI SDK, Claude"]
    LLM --> SP["Streaming action parser<br/>novaArcArtifact / novaArcAction"]
    SP --> FS["File writes"]
    SP --> SH["Shell commands"]
    FS --> WC["WebContainer<br/>Node.js, npm, dev server in the browser"]
    SH --> WC
    WC --> PV["Editor, terminal, live preview"]
    WC -- "build or runtime error" --> AF["Auto-fix loop<br/>routed to a reasoning model"]
    AF --> LLM
```

**How it works**

| Layer | Design |
|---|---|
| Agent protocol | The model answers with tagged blocks (`novaArcArtifact`, `novaArcAction`). A streaming parser turns them into typed actions (file write, shell command) while the tokens arrive, and handles chunks split at any character, incomplete artifacts and malformed streams such as duplicate or unclosed action tags. Each action runs at once in the runtime. |
| Runtime | Projects run in WebContainers: a Node.js runtime, npm and a dev server inside the browser, with no local setup. Heavier previews and builds run in Cloudflare Containers. |
| Self-repair | Build and runtime errors go back to the model as hidden auto-fix turns. These turns are routed to a reasoning model so that a fix converges and does not loop. |
| Chat modes | Agent builds at once. Plan interviews the user with clickable questions, writes a plan and builds only after approval. Ask explains and advises, and never writes files or runs commands. |
| Editor | CodeMirror 6 with multi-language support, Shiki highlighting and an xterm.js terminal. |
| Collaboration | Multi-user editing with Yjs CRDTs, synchronized through Cloudflare Durable Objects. |
| Platform | Remix and Vite on Cloudflare Pages, with Workers for containers and collaboration. D1 (SQLite) for relational data, KV for sessions and rate limits, R2 for assets. Accounts, plan limits and token usage tracking. |
| Input and languages | Voice input with the Web Speech API and Whisper on Workers AI as fallback. English and Arabic interfaces with right-to-left layout. |
| Tests | Vitest unit tests and Playwright end-to-end tests. |

Stack: TypeScript, Remix, React 18, Vite, UnoCSS, CodeMirror 6, xterm.js, WebContainer API, Vercel AI SDK, Yjs, Cloudflare Pages, Workers, Containers, Durable Objects, D1, KV, R2.

**Robotics module.** It takes a robot idea to a working build before any part is bought.

```mermaid
flowchart LR
    I["Robot idea"] --> B["Board classifier<br/>rule-based"]
    B --> PL["7-phase pipeline"]
    PL --> BOM["Bill of materials"]
    PL --> WI["Wiring"]
    PL --> FW["Firmware"]
    WI --> G{"Graph checks<br/>power, ground, unconnected parts"}
    G -- fails --> R["Bounded LLM repair loop"]
    R --> G
    G -- passes --> SIM["Simulation on an<br/>emulated AVR microcontroller"]
    FW --> SIM
```

<table>
  <tr>
    <td align="center"><img src="assets/novaarc-robotics-wiring-simulation.jpg" width="270" alt="NovaArc robotics module: wiring with live simulation"><br><sub>Generated wiring, simulated live</sub></td>
    <td align="center"><img src="assets/novaarc-robotics-bill-of-materials.jpg" width="270" alt="NovaArc robotics module: bill of materials"><br><sub>Generated bill of materials</sub></td>
    <td align="center"><img src="assets/novaarc-robotics-firmware.jpg" width="270" alt="NovaArc robotics module: firmware"><br><sub>Generated firmware</sub></td>
  </tr>
</table>

67 automated tests cover the build pipeline, the simulator, the parts library and the parts generator.

---

## class24.ai: AI learning platform

13+ task types and a 20-plugin suite for Moodle, Canvas and Blackboard: AI tutor, document-aware RAG assistant, adaptive testing, auto-grading and predictive analytics on multi-provider LLMs.

---

## Writing

Technical articles on my [portfolio](https://dhafer-hamza-sfaxi-portfolio.vercel.app): activation functions, attention mechanisms, a neural network from scratch, optimization, Bayesian hyperparameter tuning, C compilation internals.

---

## Stack

**Languages:** Python, TypeScript, JavaScript, C, C++17, Java, SQL<br>
**AI and ML:** PyTorch, TensorFlow, scikit-learn, OpenCV, LLM applications, RAG, AI agents<br>
**Robotics and embedded:** ROS 2, MuJoCo, CAN bus, Teensy, Arduino, NVIDIA Jetson<br>
**Web and backend:** React, Remix, Next.js, Node.js, FastAPI, Flask<br>
**Cloud and data:** Cloudflare Workers, Docker, PostgreSQL, MongoDB, SQLite, Pandas<br>
**Testing:** Vitest, Playwright, colcon test, simulation-based verification

## Education

- BSc Software Engineering, AI specialization. Istanbul Atlas University, in progress.
- Machine Learning and Data. Holberton School Tunisia, 2021 to 2024.
