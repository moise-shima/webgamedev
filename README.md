# PixelSurvivor — Mini Survival Game

A fast-paced Synthwave-themed browser survival game built from scratch using Vue 3, Vite, and SASS.

## Student Information

- **Student Name:** Moise Shima
- **Student ID:** [Insert Student ID Here]
- **Submission Email:** codeleirbag@gmail.com
- **Due Date:** 1st June 2026

## Project Links

- **GitHub Repository:** [https://github.com/moise-shima/webgamedev.git](https://github.com/moise-shima/webgamedev.git)
- **Live Netlify Deployment:** [https://moise-gamedev.netlify.app](https://moise-gamedev.netlify.app) *(Deploy your repository to Netlify and adjust this link if your URL differs)*

---

## 🕹️ Chosen Interaction Model

For **PixelSurvivor**, I selected the **Keyboard Control (WASD + Arrow Keys)** interaction scheme. 

**Justification:**
This model is highly suited for a youth coding camp and non-technical audience because it leverages the classic retro-arcade controls that almost everyone is immediately familiar with. It requires zero learning curve, provides instantaneous tactile feedback, and works reliably across any desktop browser without requiring mouse calibration or gesture recognition. It creates a satisfying and active loop of piloting the ship to dodge fast hazards.

---

## 🚀 Technical Challenges & Solutions

### Challenge 1: Multi-Frame Collision damage Overlap
During early playtests, when the player collided with a hazard, the player's health would drain from 100 to 0 in a fraction of a second. This happened because collision detection evaluated to `true` over multiple consecutive frames while the hazard's SVG volume intersected the player's ship.
- **Solution:** I updated the game engine loop to immediately remove the colliding hazard from the active `hazards` array the exact frame a collision is detected. This awards the player a single instance of damage per obstacle and guarantees a fair, fun 60-second play loop.

### Challenge 2: Environment Path Resolution
The local build and compilation tools (Node.js and Git) were initially not installed in the Windows environment, blocking the initialization of the Vite Vue template.
- **Solution:** I leveraged the Windows Package Manager (`winget`) to install Node.js (LTS) and Git. I bypassed the temporary script execution restriction in PowerShell and dynamically prepended the new binary installation folders to the execution process's `$env:Path` so that compilation (`npm run build`) could run seamlessly.

---

## ⚡ Game Features & Vue Concepts Used

1. **Live HUD Dashboard (`GameHUD.vue`):** Uses Vue `ref` and `computed` properties to display reactive values (health percentage bar, high-score memory, live difficulty multipliers, and MM:SS clock timer).
2. **Smooth 60fps Physics Loop (`App.vue` & `GameBoard.vue`):** Combines `setInterval` (for score ticking, difficulty watch scaling, and hazard spawns) with `requestAnimationFrame` for fluid keyboard-piloting physics.
3. **Difficulty Scaling:** An active Vue `watch` on the score triggers every 10 points, scaling hazard velocities and lowering spawn intervals dynamically to increase pressure.
4. **SVG Droid Ship (Bonus):** Custom spaceship graphics built completely using raw vector shapes (`<polygon>`, `<circle>`, `<rect>`) styled with SASS neon gradients and flame thruster animations.
5. **Scoreboard Database (Bonus):** High score records are automatically stored in the browser's `localStorage` and persist through page reloads.
6. **Difficulty Settings Toggle (Bonus):** Allows players to select **Easy**, **Normal**, or **Hard** modes, modifying hazard speed bases, spawn rates, and core damage factors.

---

## 🛠️ Local Development & Deployment

### Local Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/moise-shima/webgamedev.git
   cd webgamedev
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the local development server:
   ```bash
   npm run dev
   ```
4. Build the production build:
   ```bash
   npm run build
   ```

### Netlify Deployment
1. Log in to your **Netlify** account.
2. Click **Add new site** > **Import an existing project**.
3. Link your GitHub account and select the `webgamedev` repository.
4. Configure the Build settings:
   - **Build Command:** `npm run build`
   - **Publish Directory:** `dist`
5. Click **Deploy Site**.
