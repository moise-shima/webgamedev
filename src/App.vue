<script setup>
import { ref, reactive, watch, onUnmounted } from 'vue';
import GameHUD from './components/GameHUD.vue';
import GameBoard from './components/GameBoard.vue';
import GameOver from './components/GameOver.vue';

// --- GAME STATE ---
const score = ref(0);
const highScore = ref(parseInt(localStorage.getItem('pixelsurvivor_highscore') || '0', 10));
const health = ref(100);
const isGameOver = ref(false);
const isGameActive = ref(false);
const difficulty = ref('normal'); // 'easy', 'normal', 'hard'
const survivalTime = ref(0);
const multiplier = ref(1.0);

const hazards = ref([]);
const player = reactive({
  x: 400,
  y: 300,
  radius: 13,
  speed: 6
});

// Control settings based on difficulty
const diffSettings = {
  easy: { startInterval: 1300, baseSpeed: 2.0, damageMod: 0.8 },
  normal: { startInterval: 850, baseSpeed: 3.5, damageMod: 1.0 },
  hard: { startInterval: 500, baseSpeed: 5.0, damageMod: 1.3 }
};

let currentSpawnInterval = 1000;
let baseHazardSpeed = 3.0;

// Key state tracker
const keysPressed = reactive({
  w: false, a: false, s: false, d: false,
  ArrowUp: false, ArrowDown: false, ArrowLeft: false, ArrowRight: false
});

// --- TIMERS & LOOPS ---
let scoreTimerId = null;
let spawnTimerId = null;
let animationFrameId = null;

// --- WATCHERS (DIFFICULTY SCALING) ---
// Scale difficulty every 10 points
watch(() => score.value, (newScore) => {
  if (newScore > 0 && newScore % 10 === 0) {
    increaseDifficulty();
  }
});

// --- CONTROLS LISTENERS ---
const handleKeyDown = (e) => {
  if (!isGameActive.value) return;
  if (e.key in keysPressed) {
    keysPressed[e.key] = true;
    // Prevent scrolling with arrows/space
    if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', ' '].includes(e.key)) {
      e.preventDefault();
    }
  }
};

const handleKeyUp = (e) => {
  if (e.key in keysPressed) {
    keysPressed[e.key] = false;
  }
};

// --- GAME LOGIC ---
const selectDifficulty = (diff) => {
  difficulty.value = diff;
};

const startGame = () => {
  // Clear any existing loops
  stopGameLoops();

  // Initialize values
  score.value = 0;
  health.value = 100;
  survivalTime.value = 0;
  multiplier.value = 1.0;
  isGameOver.value = false;
  isGameActive.value = true;
  hazards.value = [];
  
  player.x = 400;
  player.y = 300;

  // Set difficulty specific params
  const config = diffSettings[difficulty.value];
  currentSpawnInterval = config.startInterval;
  baseHazardSpeed = config.baseSpeed;
  player.speed = difficulty.value === 'easy' ? 6.5 : (difficulty.value === 'hard' ? 5.5 : 6.0);

  // Set up listeners
  window.addEventListener('keydown', handleKeyDown);
  window.addEventListener('keyup', handleKeyUp);

  // Start Loops
  startScoreTimer();
  startSpawnTimer();
  tickAnimation();
};

const stopGameLoops = () => {
  if (scoreTimerId) clearInterval(scoreTimerId);
  if (spawnTimerId) clearInterval(spawnTimerId);
  if (animationFrameId) cancelAnimationFrame(animationFrameId);
  
  scoreTimerId = null;
  spawnTimerId = null;
  animationFrameId = null;

  window.removeEventListener('keydown', handleKeyDown);
  window.removeEventListener('keyup', handleKeyUp);
};

const startScoreTimer = () => {
  scoreTimerId = setInterval(() => {
    score.value += 1;
    survivalTime.value += 1;
  }, 1000);
};

const startSpawnTimer = () => {
  if (spawnTimerId) clearInterval(spawnTimerId);
  spawnTimerId = setInterval(() => {
    spawnHazard();
  }, currentSpawnInterval);
};

const spawnHazard = () => {
  // Define hazard type
  const types = ['meteor', 'comet', 'plasma'];
  // Pick random type weighted slightly differently
  const randType = Math.random();
  let type = 'meteor';
  let size = 14;
  let damage = 20;

  if (randType > 0.75) {
    type = 'comet'; // fast, small
    size = 8;
    damage = 15;
  } else if (randType > 0.5) {
    type = 'plasma'; // glowing purple plasma orb, medium
    size = 11;
    damage = 10;
  }

  // Random starting wall: 0=Top, 1=Right, 2=Bottom, 3=Left
  const wall = Math.floor(Math.random() * 4);
  let x = 0, y = 0;
  let vx = 0, vy = 0;
  
  // Calculate raw speed with scaling multiplier
  const speed = baseHazardSpeed * multiplier.value;
  const jitter = (Math.random() - 0.5) * (speed * 0.5);

  switch (wall) {
    case 0: // Top
      x = Math.random() * 800;
      y = -20;
      vx = jitter;
      vy = speed * (type === 'comet' ? 1.4 : 1.0);
      break;
    case 1: // Right
      x = 820;
      y = Math.random() * 600;
      vx = -speed * (type === 'comet' ? 1.4 : 1.0);
      vy = jitter;
      break;
    case 2: // Bottom
      x = Math.random() * 800;
      y = 620;
      vx = jitter;
      vy = -speed * (type === 'comet' ? 1.4 : 1.0);
      break;
    case 3: // Left
      x = -20;
      y = Math.random() * 600;
      vx = speed * (type === 'comet' ? 1.4 : 1.0);
      vy = jitter;
      break;
  }

  hazards.value.push({
    id: Date.now() + Math.random(),
    x, y, vx, vy, size, type, damage
  });
};

const increaseDifficulty = () => {
  multiplier.value += 0.15;
  // Reduce spawn interval by 10% (floor at 200ms to avoid freezing)
  const config = diffSettings[difficulty.value];
  currentSpawnInterval = Math.max(200, currentSpawnInterval * 0.9);
  startSpawnTimer();
};

const triggerGameOver = () => {
  stopGameLoops();
  isGameOver.value = true;
  
  // Save High Score
  if (score.value > highScore.value) {
    highScore.value = score.value;
    localStorage.setItem('pixelsurvivor_highscore', score.value.toString());
  }

  // Clear key states
  Object.keys(keysPressed).forEach(key => keysPressed[key] = false);
};

// --- ANIMATION STEP ---
const tickAnimation = () => {
  if (!isGameActive.value || isGameOver.value) return;

  // 1. Move Player
  let dx = 0;
  let dy = 0;
  if (keysPressed.w || keysPressed.ArrowUp) dy -= 1;
  if (keysPressed.s || keysPressed.ArrowDown) dy += 1;
  if (keysPressed.a || keysPressed.ArrowLeft) dx -= 1;
  if (keysPressed.d || keysPressed.ArrowRight) dx += 1;

  if (dx !== 0 && dy !== 0) {
    const len = Math.hypot(dx, dy);
    dx /= len;
    dy /= len;
  }

  player.x += dx * player.speed;
  player.y += dy * player.speed;

  // Constrain to grid boundaries
  player.x = Math.max(player.radius + 6, Math.min(800 - player.radius - 6, player.x));
  player.y = Math.max(player.radius + 6, Math.min(600 - player.radius - 6, player.y));

  // 2. Move Hazards & Check Collisions
  const activeHazards = [];
  const damageMod = diffSettings[difficulty.value].damageMod;

  for (let i = 0; i < hazards.value.length; i++) {
    const h = hazards.value[i];
    h.x += h.vx;
    h.y += h.vy;

    // Check if off-screen (with buffer)
    const isOffScreen = h.x < -40 || h.x > 840 || h.y < -40 || h.y > 640;
    
    // Check collision
    const dist = Math.hypot(player.x - h.x, player.y - h.y);
    const minDist = player.radius + h.size;

    if (dist < minDist) {
      // Collision detected! Apply damage
      health.value = Math.max(0, health.value - (h.damage * damageMod));
      
      // If health runs out, trigger game over and stop processing
      if (health.value <= 0) {
        triggerGameOver();
        return;
      }
      
      // Do NOT add to activeHazards (destroy it so it only hits once)
      continue;
    }

    if (!isOffScreen) {
      activeHazards.push(h);
    }
  }

  hazards.value = activeHazards;

  // Request next frame
  animationFrameId = requestAnimationFrame(tickAnimation);
};

// Cleanup on unmount
onUnmounted(() => {
  stopGameLoops();
});
</script>

<template>
  <div class="game-wrapper">
    <!-- Header Banner / Title -->
    <div class="game-header">
      <h1 class="logo neon-cyan">PIXEL<span class="neon-pink">SURVIVOR</span></h1>
    </div>

    <!-- HUD (Heads-Up Display) -->
    <GameHUD 
      :score="score"
      :high-score="highScore"
      :health="health"
      :difficulty="difficulty"
      :survival-time="survivalTime"
      :multiplier="multiplier"
    />

    <!-- Game Arena Frame -->
    <div class="arena-container">
      <!-- Game Board Layer -->
      <GameBoard 
        :player="player"
        :hazards="hazards"
        :is-game-active="isGameActive"
      />

      <!-- Pre-game Menu Overlay -->
      <div v-if="!isGameActive && !isGameOver" class="menu-overlay">
        <div class="menu-box">
          <h2 class="menu-title neon-cyan">SELECT DIFFICULTY</h2>
          
          <div class="difficulty-options">
            <button 
              class="diff-btn easy" 
              :class="{ active: difficulty === 'easy' }"
              @click="selectDifficulty('easy')"
            >
              Easy
            </button>
            <button 
              class="diff-btn normal" 
              :class="{ active: difficulty === 'normal' }"
              @click="selectDifficulty('normal')"
            >
              Normal
            </button>
            <button 
              class="diff-btn hard" 
              :class="{ active: difficulty === 'hard' }"
              @click="selectDifficulty('hard')"
            >
              Hard
            </button>
          </div>

          <p class="controls-guide">
            Use <strong>WASD</strong> or <strong>Arrow Keys</strong> to pilot the drone core. 
            Dodge incoming energy orbs and spatial debris!
          </p>

          <button class="start-btn" @click="startGame">
            INITIALIZE MISSION
          </button>
        </div>
      </div>

      <!-- Game Over Modal Overlay -->
      <GameOver 
        v-if="isGameOver"
        :score="score"
        :high-score="highScore"
        :survival-time="survivalTime"
        @restart="startGame"
      />
    </div>
  </div>
</template>

<style lang="scss">
// Global app styling context (import variables for local scopes)
@import './assets/styles/variables';

.game-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  max-width: 800px;
  height: 95vh;
  justify-content: center;
  padding: 10px;
}

.game-header {
  margin-bottom: 10px;
  text-align: center;
  
  .logo {
    font-family: $font-hud;
    font-size: 2.2rem;
    font-weight: 900;
    letter-spacing: 4px;
    
    .neon-pink {
      color: $color-primary;
      @include neon-text($color-primary);
    }
  }
  .neon-cyan {
    color: $color-secondary;
    @include neon-text($color-secondary);
  }
}

.arena-container {
  position: relative;
  width: 100%;
  max-width: 800px;
}

/* Menu overlay styles */
.menu-overlay {
  position: absolute;
  top: 4px;
  left: 4px;
  right: 4px;
  bottom: 4px;
  background: rgba(4, 2, 10, 0.9);
  backdrop-filter: blur(8px);
  border-radius: 8px;
  @include flex-center;
  z-index: 50;
  animation: fadeIn 0.3s ease;
}

.menu-box {
  @include glass-panel;
  border-color: rgba($color-secondary, 0.2);
  padding: 30px;
  width: 90%;
  max-width: 440px;
  text-align: center;
}

.menu-title {
  font-family: $font-hud;
  font-size: 1.4rem;
  letter-spacing: 2px;
  margin-bottom: 20px;
  color: $color-secondary;
  @include neon-text($color-secondary);
}

.difficulty-options {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 10px;
  margin-bottom: 25px;
}

.diff-btn {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: $color-text-muted;
  padding: 10px 0;
  border-radius: 6px;
  font-family: $font-hud;
  font-weight: 700;
  cursor: pointer;
  transition: all $transition-speed ease;

  &.easy:hover, &.easy.active {
    background: rgba(93, 173, 226, 0.2);
    border-color: #5dade2;
    color: #5dade2;
    box-shadow: 0 0 10px rgba(93, 173, 226, 0.4);
  }

  &.normal:hover, &.normal.active {
    background: rgba(244, 208, 63, 0.2);
    border-color: #f4d03f;
    color: #f4d03f;
    box-shadow: 0 0 10px rgba(244, 208, 63, 0.4);
  }

  &.hard:hover, &.hard.active {
    background: rgba(231, 76, 60, 0.2);
    border-color: #e74c3c;
    color: #e74c3c;
    box-shadow: 0 0 10px rgba(231, 76, 60, 0.4);
  }
}

.controls-guide {
  color: $color-text-muted;
  font-size: 0.95rem;
  line-height: 1.5;
  margin-bottom: 30px;
  
  strong {
    color: #fff;
    font-family: $font-hud;
  }
}

.start-btn {
  @include btn-style($color-primary);
  font-size: 1.1rem;
  padding: 12px 24px;
  width: 100%;
}
</style>
