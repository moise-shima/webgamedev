<script setup>
import { computed } from 'vue';

const props = defineProps({
  score: {
    type: Number,
    required: true
  },
  highScore: {
    type: Number,
    required: true
  },
  health: {
    type: Number,
    required: true
  },
  difficulty: {
    type: String,
    required: true
  },
  survivalTime: {
    type: Number,
    required: true
  },
  multiplier: {
    type: Number,
    required: true
  }
});

// Computed color for the health bar
const healthColorClass = computed(() => {
  if (props.health > 60) return 'health-full';
  if (props.health > 25) return 'health-warning';
  return 'health-low';
});

// Format time to MM:SS
const formattedTime = computed(() => {
  const mins = Math.floor(props.survivalTime / 60);
  const secs = props.survivalTime % 60;
  return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
});
</script>

<template>
  <div class="hud-container">
    <!-- Left panel: Health & Shield -->
    <div class="hud-panel health-panel">
      <div class="hud-label">HP SYSTEM</div>
      <div class="health-bar-container">
        <div 
          class="health-bar-fill" 
          :class="healthColorClass" 
          :style="{ width: `${health}%` }"
        ></div>
        <div class="health-value">{{ Math.round(health) }}%</div>
      </div>
    </div>

    <!-- Center panel: Time & Stats -->
    <div class="hud-panel stats-panel">
      <div class="stat-item">
        <span class="hud-label">SURVIVED</span>
        <span class="stat-val neon-cyan">{{ formattedTime }}</span>
      </div>
      <div class="stat-divider"></div>
      <div class="stat-item">
        <span class="hud-label">DIFFICULTY</span>
        <span class="stat-val difficulty-text" :class="difficulty">{{ difficulty.toUpperCase() }}</span>
      </div>
      <div class="stat-divider"></div>
      <div class="stat-item">
        <span class="hud-label">SPEED</span>
        <span class="stat-val neon-pink">x{{ multiplier.toFixed(1) }}</span>
      </div>
    </div>

    <!-- Right panel: Score board -->
    <div class="hud-panel score-panel">
      <div class="score-item">
        <div class="hud-label">SCORE</div>
        <div class="score-val">{{ score }}</div>
      </div>
      <div class="score-item">
        <div class="hud-label">HIGH SCORE</div>
        <div class="score-val hi-score">{{ highScore }}</div>
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
@import '../assets/styles/variables';

.hud-container {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  gap: 20px;
  width: 100%;
  max-width: 800px;
  margin-bottom: 15px;
  user-select: none;
  
  @media (max-width: 768px) {
    grid-template-columns: 1fr;
    gap: 10px;
  }
}

.hud-panel {
  @include glass-panel;
  padding: 12px 20px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.hud-label {
  font-family: $font-hud;
  font-size: 0.7rem;
  color: $color-text-muted;
  letter-spacing: 2px;
  margin-bottom: 4px;
}

/* Health Bar styling */
.health-bar-container {
  position: relative;
  height: 24px;
  background: rgba(0, 0, 0, 0.4);
  border-radius: 4px;
  border: 1px solid rgba($color-secondary, 0.2);
  overflow: hidden;
}

.health-bar-fill {
  height: 100%;
  transition: width 0.15s ease-out, background-color 0.3s ease;
  
  &.health-full {
    background: linear-gradient(90deg, darken($color-health-full, 10%) 0%, $color-health-full 100%);
    box-shadow: 0 0 10px rgba($color-health-full, 0.4);
  }
  
  &.health-warning {
    background: linear-gradient(90deg, darken($color-health-warning, 10%) 0%, $color-health-warning 100%);
    box-shadow: 0 0 10px rgba($color-health-warning, 0.4);
  }
  
  &.health-low {
    background: linear-gradient(90deg, darken($color-health-low, 10%) 0%, $color-health-low 100%);
    box-shadow: 0 0 10px rgba($color-health-low, 0.6);
    animation: pulse 1s infinite alternate;
  }
}

.health-value {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-family: $font-hud;
  font-size: 0.75rem;
  font-weight: 700;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.8);
}

/* Stats panel styling */
.stats-panel {
  flex-direction: row;
  align-items: center;
  gap: 15px;
  padding: 8px 20px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  
  .stat-val {
    font-family: $font-hud;
    font-size: 1rem;
    font-weight: 700;
    
    &.neon-cyan {
      @include neon-text($color-secondary);
      color: $color-secondary;
    }
    
    &.neon-pink {
      @include neon-text($color-primary);
      color: $color-primary;
    }
    
    &.difficulty-text {
      font-size: 0.9rem;
      &.easy { color: #5dade2; }
      &.normal { color: #f4d03f; }
      &.hard { color: #e74c3c; }
    }
  }
}

.stat-divider {
  width: 1px;
  height: 24px;
  background: rgba(255, 255, 255, 0.1);
}

/* Score Panel styling */
.score-panel {
  flex-direction: row;
  justify-content: space-around;
  text-align: center;
}

.score-item {
  display: flex;
  flex-direction: column;
}

.score-val {
  font-family: $font-hud;
  font-size: 1.2rem;
  font-weight: 900;
  color: #fff;
  @include neon-text($color-secondary);
  
  &.hi-score {
    color: #e5c158;
    @include neon-text(#e5c158);
  }
}

@keyframes pulse {
  0% { opacity: 0.8; }
  100% { opacity: 1; }
}
</style>
