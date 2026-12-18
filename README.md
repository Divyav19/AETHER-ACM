# 🛰️ AETHER — Autonomous Constellation Manager

\<p align="center">   \<img src="./docs/banner.png" alt="AETHER — Autonomous Constellation Manager" width="100%"> \</p>

\<h3 align="center">   Intelligent Orbital Intelligence. Autonomous Collision Avoidance. Safer Space Operations. \</h3>

\<p align="center">   A real-time spacecraft operations platform that transforms orbital data into actionable intelligence through physics-based simulation, predictive collision detection, and autonomous maneuver planning. \</p>

\<p align="center">   \<a href="[https://frontend-silk-one-18fssednq0.vercel.app](https://frontend-silk-one-18fssednq0.vercel.app)">     \<img src="[https://img.shields.io/badge/🚀\_LIVE_DEMO-Explore_AETHER-111827?style=for-the-badge](https://img.shields.io/badge/🚀_LIVE_DEMO-Explore_AETHER-111827?style=for-the-badge)" alt="Live Demo">   \</a>   \<a href="[https://aether-acm-backend.onrender.com/docs](https://aether-acm-backend.onrender.com/docs)">     \<img src="[https://img.shields.io/badge/⚡\_API_DOCS-Backend_API-009688?style=for-the-badge](https://img.shields.io/badge/⚡_API_DOCS-Backend_API-009688?style=for-the-badge)" alt="Backend API">   \</a>   \<a href="[https://github.com/Divyav19/nasaIITD](https://github.com/Divyav19/nasaIITD)">     \<img src="[https://img.shields.io/badge/GITHUB-Source_Code-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GITHUB-Source_Code-181717?style=for-the-badge\&logo=github)" alt="GitHub">   \</a> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react](https://img.shields.io/badge/React-19-61DAFB?style=flat-square\&logo=react)" alt="React">   \<img src="[https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square\&logo=python)" alt="Python">   \<img src="[https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square\&logo=fastapi)" alt="FastAPI">   \<img src="[https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square\&logo=vite)" alt="Vite">   \<img src="[https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square\&logo=docker)" alt="Docker">   \<img src="[https://img.shields.io/badge/License-MIT-green?style=flat-square](https://img.shields.io/badge/License-MIT-green?style=flat-square)" alt="MIT License"> \</p>

---

## 🌍 Experience AETHER

| Platform            | Access                                                                    |
| ------------------- | ------------------------------------------------------------------------- |
| 🚀 Live Application | [Launch AETHER](https://frontend-silk-one-18fssednq0.vercel.app)          |
| ⚡ Backend API       | [Explore API Documentation](https://aether-acm-backend.onrender.com/docs) |
| 💻 Source Code      | [GitHub Repository](https://github.com/Divyav19/nasaIITD)                 |

**Deployment:** Frontend hosted on Vercel and backend hosted on Render.

*Note: The backend uses Render's free tier. Its first request after inactivity may take approximately 30 seconds while the service starts.*

---

## 🌌 1. What is AETHER?

Space is becoming increasingly crowded.

Thousands of active satellites, inactive spacecraft, and millions of pieces of orbital debris continuously travel around Earth. As the number of objects in orbit increases, so does the complexity of maintaining safe spacecraft operations.

Even a small collision in orbit can create additional debris, potentially threatening other spacecraft and increasing the difficulty of future space missions.

Traditional monitoring systems primarily focus on tracking objects and identifying potential risks. However, identifying a threat is only one part of the problem. Mission operators also need to understand the risk, evaluate possible responses, and determine how to execute a safe maneuver.

**This is where AETHER comes in.**

AETHER (Autonomous Constellation Manager) is a full-stack orbital intelligence and spacecraft operations platform designed to simulate, monitor, analyze, and manage satellite constellations in real time.

It combines live orbital data, numerical physics simulation, spatial collision screening, predictive conjunction analysis, and autonomous maneuver planning into a unified operational environment.

Rather than simply showing where satellites are located, AETHER aims to answer three critical questions:

- **What is happening?** — Monitor spacecraft positions, orbital trajectories, and surrounding debris.
- **What could happen next?** — Predict close approaches and identify potential collision threats.
- **What should happen now?** — Evaluate and schedule suitable collision-avoidance maneuvers.

Our objective is to move from passive orbital monitoring toward intelligent, predictive, and increasingly autonomous space operations.

---

## 🚀 2. Core Capabilities

AETHER integrates multiple computational and operational systems into one platform.

| Capability                 | What It Does                                                                         | Technical Approach                                |
| -------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------- |
| 🌐 Live Orbital Data       | Retrieves real orbital information for satellites and debris.                        | CelesTrak TLE ingestion                           |
| 🪐 Orbital Physics Engine  | Propagates satellite trajectories while accounting for Earth's oblateness.           | J2-perturbed RK4 integration                      |
| 🎯 Collision Detection     | Screens large orbital object populations for potentially dangerous close approaches. | KD-Tree spatial indexing                          |
| 🛡️ Autonomous Evasion     | Plans collision-avoidance burns and recovery maneuvers.                              | Tsiolkovsky rocket equation and maneuver planning |
| ⚡ Real-Time Dashboard      | Streams updated orbital and risk information to the frontend.                        | WebSocket communication                           |
| 🧠 Explainable AI Insights | Provides predicted conjunction information and maneuver strategy assessments.        | TCA prediction and multi-strategy scoring         |
| 🌡️ Fleet Risk Heatmap     | Visualizes orbital risk across the monitored constellation.                          | Fleet-level thermal risk visualization            |

---

## 🧠 3. What Makes AETHER Different?

AETHER is designed around a complete operational workflow rather than a standalone orbital visualization.

### From tracking to decision-making

**Traditional monitoring approach:**

Track satellite → Display position → Identify possible threat → Depend on manual analysis.

**AETHER's approach:**

Live orbital data → Physics-based propagation → Collision screening → Risk analysis → Maneuver planning → Continuous monitoring.

This integrated approach brings together the major stages of orbital safety management.

### Key differentiators

- **Physics-driven predictions:** Uses numerical orbital propagation instead of relying exclusively on static orbital positions.
- **Scalable collision screening:** Uses KD-Tree spatial indexing to reduce the computational cost of searching large object populations.
- **Proactive risk management:** Focuses on identifying potential conjunctions before they become critical.
- **Autonomous maneuver planning:** Evaluates evasion and recovery strategies to support faster operational decisions.
- **Explainable intelligence:** Provides reasoning-oriented insights rather than treating maneuver recommendations as unexplained outputs.
- **Continuous situational awareness:** Uses real-time communication to keep the operational dashboard updated.

---

## 🪐 4. Orbital Intelligence Engine

At the heart of AETHER is its orbital computation and analysis pipeline.

### 4.1 Real-Time TLE Ingestion

AETHER retrieves Two-Line Element (TLE) data from CelesTrak.

TLEs contain orbital parameters used to describe the motion of Earth-orbiting objects.

The system uses orbital information covering:

- Iridium satellite constellation
- NOAA satellites
- Cosmos-2251 debris
- International Space Station (ISS)

This provides the orbital input required for subsequent simulation and analysis.

### 4.2 J2-Perturbed RK4 Propagation

Orbital motion is influenced not only by Earth's gravitational attraction but also by the fact that Earth is not a perfect sphere.

AETHER incorporates Earth's oblateness through the J2 perturbation model.

It uses the fourth-order Runge-Kutta (RK4) numerical integration method to propagate orbital states over time.

This helps model orbital trajectories more realistically than a simplified two-body approximation.

### 4.3 KD-Tree Collision Detection

Monitoring thousands of orbital objects creates a computational challenge.

Checking every possible pair independently can become expensive as the object population grows.

AETHER uses a KD-Tree spatial indexing approach to accelerate candidate-neighbor screening.

The collision detection pipeline helps identify objects that may approach one another closely enough to require further conjunction analysis.

### 4.4 Autonomous Collision Avoidance

Identifying a potential collision is not enough. The system must also evaluate possible responses.

AETHER incorporates maneuver-planning logic to schedule:

- Collision-avoidance burns.
- Fuel-aware maneuver calculations.
- Post-maneuver orbital recovery.
- Multi-strategy maneuver scoring.

The Tsiolkovsky rocket equation provides the basis for calculating the relationship between velocity change and propellant requirements.

The objective is to support safe and efficient maneuver planning while maintaining operational awareness of the spacecraft's orbital trajectory.

---

## ⚡ 5. Real-Time Mission Operations

AETHER uses WebSocket-based communication to deliver continuously updated information to its dashboard.

Instead of depending entirely on repeated manual refreshes, the frontend can receive live updates from the backend.

This supports:

- Updated satellite states.
- Changing orbital positions.
- Collision-risk information.
- Maneuver-related updates.
- Fleet-level situational awareness.

The result is a more responsive environment for monitoring and understanding orbital activity.

---

## 🧠 6. Explainable AI & Risk Intelligence

AETHER goes beyond displaying orbital information by incorporating intelligence into the decision-making workflow.

Its explainable insights include:

- **Time of Closest Approach (TCA):** Predicts when two monitored objects are expected to reach their closest separation.
- **Multi-Strategy Scoring:** Evaluates different maneuver strategies using the system's scoring logic.
- **Anti-Gravity Phasing:** Provides an additional maneuver strategy within the platform's planning framework.
- **Risk Visualization:** Highlights potential threats and makes fleet-level risk easier to interpret.

The goal is to make orbital analysis more understandable and to help translate complex orbital calculations into useful operational insights.

---

## 🌡️ 7. Fleet-Wide Risk Visualization

Managing a constellation requires more than monitoring individual satellites.

AETHER includes a fleet heatmap designed to provide a broader view of risk across the monitored orbital population.

This helps operators understand where potential risks are concentrated and which parts of the constellation may require closer attention.

By combining individual conjunction information with fleet-level visualization, AETHER provides both detailed and high-level operational awareness.

---

## 🏗️ 8. Technology Stack

AETHER uses a modern full-stack architecture combining frontend visualization, backend computation, and real-time communication.

| Layer                   | Technology   | Purpose                                   |
| ----------------------- | ------------ | ----------------------------------------- |
| Frontend                | React 19     | Interactive operational dashboard         |
| Build Tool              | Vite 8       | Frontend development and build            |
| Backend                 | Python 3.11+ | Orbital computation and application logic |
| API Framework           | FastAPI      | Backend API services                      |
| Real-Time Communication | WebSockets   | Live data streaming                       |
| Numerical Integration   | RK4          | Orbital state propagation                 |
| Spatial Indexing        | KD-Tree      | Efficient collision candidate screening   |
| Orbital Data            | CelesTrak    | Satellite and debris TLE information      |
| Deployment              | Vercel       | Frontend hosting                          |
| Deployment              | Render       | Backend hosting                           |
| Containerization        | Docker       | Container-ready deployment                |

---

## 🔄 9. System Workflow

The AETHER operational pipeline connects orbital data acquisition with collision analysis and maneuver planning.

```text
           LIVE ORBITAL DATA
              CelesTrak
                  |
                  ▼
           TLE DATA INGESTION
                  |
                  ▼
          ORBITAL STATE INITIALIZATION
                  |
                  ▼
           J2-PERTURBED RK4
           ORBITAL PROPAGATION
                  |
                  ▼
          KD-TREE SPATIAL SCREENING
                  |
                  ▼
          CONJUNCTION IDENTIFICATION
                  |
                  ▼
          TCA AND RISK ANALYSIS
                  |
                  ▼
         MANEUVER STRATEGY EVALUATION
                  |
                  ▼
          AUTONOMOUS EVASION PLANNING
                  |
                  ▼
          REAL-TIME DASHBOARD
                  |
                  ▼
          CONTINUOUS MONITORING
```

This workflow connects the complete process, from receiving orbital information to evaluating potential collision threats and planning responses.

---

## 🌍 10. Deployment

AETHER is deployed as a separate frontend and backend application.

**Frontend — Vercel**

[https://frontend-silk-one-18fssednq0.vercel.app](https://frontend-silk-one-18fssednq0.vercel.app)

**Backend — Render**

[https://aether-acm-backend.onrender.com/docs](https://aether-acm-backend.onrender.com/docs)

The frontend communicates with the backend through API endpoints and WebSocket connections.

The backend provides the computation and orbital analysis services required by the application.

---

## 🎯 11. Project Vision

As humanity becomes increasingly dependent on satellites for communication, navigation, weather forecasting, scientific research, and Earth observation, orbital safety is becoming an increasingly important challenge.

AETHER explores how orbital physics, efficient computation, predictive intelligence, and autonomous planning can work together to address this challenge.

Our vision is to build a unified platform that makes spacecraft operations more intelligent, responsive, and scalable.

**We don't just want to visualize space. We want to make space operations smarter.**

---

## 👩‍💻 12. Project

**AETHER — Autonomous Constellation Manager**

GitHub: [Divyav19/nasaIITD](https://github.com/Divyav19/nasaIITD)

Live Application: [Launch AETHER](https://frontend-silk-one-18fssednq0.vercel.app)

Backend Documentation: [FastAPI Swagger UI](https://aether-acm-backend.onrender.com/docs)

---

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

\<p align="center">
&#x20; \<b>🛰️ AETHER — Making Orbital Operations Intelligent, Predictive, and Autonomous.\</b>
\</p>
