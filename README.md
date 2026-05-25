# 🏏 Gully Score — Premium Street Cricket Scorer

[![Live Demo](https://img.shields.io/badge/demo-live%20app-22C55E?style=for-the-badge&logo=google-chrome&logoColor=white)](https://meetakashn.github.io/Gully_Score/)

A sleek, modern, and high-performance cricket scoring web application designed explicitly for gully, street, and backyard cricket setups. Built with Flutter, this app features a production-ready, dark-themed user interface packed with fluid physics animations, dynamic match configurations, and an integrated real-time coin-toss simulator.

👉 **🔗 Live Link:** [https://meetakashn.github.io/Gully_Score/](https://meetakashn.github.io/Gully_Score/)

---

## ✨ Core Production Features

* **Dynamic Match Settings:** Choose instantly from popular quick-overs presets or type custom parameters on the fly.
* **Flexible Team Sizes:** Completely decoupled from rigid 11-player limits. Easily scale match rules for any gully format, from 2-player short games up to standard 11-player squads.
* **Haptic & Motion Feedback Framework:** Equipped with customized mechanical layout triggers, heavy haptic vibration feedback hooks, and continuous animation timers.
* **Integrated Coin Toss Module:** A custom-rendered, 3D-space rotating coin simulator tracking independent matrix coordinate geometry to deliver pure randomized Heads/Tails results.
* **Intuitive Innings Transition:** Dynamic telemetry logic calculates exact remaining targets, ball counters, and triggers perfect automated transitions the second the target threshold is reached.

---

## 🚀 Future Deployment Workflow

If you make modifications to the codebase and need to push a brand new production build live to GitHub Pages, execute the following commands sequentially from the root of your project:

### 1. Recompile the Web Engine
Compile a fresh, optimized release payload, passing your repository path as the base directory argument:
```bash
flutter build web --release --base-href "/Gully_Score/"
