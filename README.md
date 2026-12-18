# 🛰️ AETHER — Autonomous Constellation Manager

<p align="center">
  <img src="./docs/banner.png" alt="AETHER ACM Banner" width="100%">
</p>

<h3 align="center">
  Real-Time Orbital Simulation Platform with AI-Driven Collision Avoidance
</h3>

<p align="center">
  An intelligent spacecraft operations platform combining orbital physics, predictive collision detection, and autonomous maneuver planning.
</p>

<p align="center">
  <a href="https://frontend-silk-one-18fssednq0.vercel.app">
    <img src="https://img.shields.io/badge/🚀_Live_Demo-Vercel-black?style=for-the-badge&logo=vercel" alt="Live Demo">
  </a>
  <a href="https://aether-acm-backend.onrender.com/docs">
    <img src="https://img.shields.io/badge/⚡_Backend_API-Render-46E3B7?style=for-the-badge&logo=render" alt="Backend API">
  </a>
  <a href="https://github.com/Divyav19/AETHER-ACM">
    <img src="https://img.shields.io/badge/GitHub-AETHER--ACM-181717?style=for-the-badge&logo=github" alt="GitHub">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat-square&logo=fastapi" alt="FastAPI">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react" alt="React">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite" alt="Vite">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker" alt="Docker">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License">
</p>

---

## 🌍 Live Demo

<p align="center">
  <strong>🚀 Experience AETHER Live</strong><br>
  <a href="https://frontend-silk-one-18fssednq0.vercel.app">Launch Application</a>
  <br><br>
  <strong>⚡ Backend API Documentation</strong><br>
  <a href="https://aether-acm-backend.onrender.com/docs">Explore API</a>
</p>

The frontend is deployed on **Vercel** and the backend API is hosted on **Render**.

*Note: The backend uses Render's free tier. The first request after inactivity may take approximately 30 seconds to wake up.*

---

## 🛰️ What is AETHER?

AETHER (Autonomous Constellation Manager) is a full-stack, real-time orbital simulation and spacecraft operations platform designed to make satellite constellation management more intelligent, predictive, and autonomous.

It ingests live Two-Line Element (TLE) data, performs physics-based orbital propagation, identifies potential collision threats, and evaluates autonomous collision-avoidance maneuvers.

**AETHER is more than an orbital visualization tool. It brings together the major stages of spacecraft monitoring, collision analysis, and maneuver planning in one integrated platform.**

| Capability | Details |
|---|---|
| 🌐 **Real TLE Ingestion** | Live orbital data from CelesTrak — Iridium, NOAA, Cosmos-2251 debris, and ISS |
| 🪐 **J2-Perturbed RK4** | Fourth-order Runge-Kutta integration incorporating Earth's oblateness |
| 🎯 **KD-Tree Conjunction Detection** | Efficient spatial screening of large orbital object populations |
| 🛡️ **Autonomous Evasion** | Tsiolkovsky-based fuel calculations, maneuver scheduling, and recovery planning |
| ⚡ **WebSocket Push Stream** | Real-time updates delivered to the operational dashboard |
| 🧠 **Explainable AI Insights** | TCA prediction, multi-strategy scoring, and anti-gravity phasing |
| 🌡️ **Fleet Heatmap** | Fleet-wide orbital risk visualization |

---

## 🚀 Project Vision

**We don't just track satellites. We aim to make space operations smarter, safer, and more autonomous.**
