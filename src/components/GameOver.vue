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
  survivalTime: {
    type: Number,
    required: true
  }
});

const emit = defineEmits(['restart']);

const isNewHighScore = computed(() => {
  return props.score >= props.highScore && props.score > 0;
});

// Format time to MM:SS
const formattedTime = computed(() => {
  const mins = Math.floor(props.survivalTime / 60);
  const secs = props.survivalTime % 60;
  return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
});
</script>

<template>
  <div class="overlay-container">
    <div class="game-over-box">
      <!-- Title -->
      <h1 class="title neon-pink">SYSTEM OUTAGE</h1>
      <p class="subtitle">PixelSurvivor Shield Depleted</p>

      <!-- Achievement Banner -->
      <div v-if="isNewHighScore" class="high-score-banner neon-cyan-border">
        <span class="banner-text neon-cyan">NEW RECORD DETECTED</span>
      </div>

      <!-- Stats Grid -->
      <div class="stats-grid">
        <div class="stat-card">
          <span class="card-label">FINAL SCORE</span>
          <span class="card-value" :class="{ 'neon-cyan': isNewHighScore, 'neon-pink': !isNewHighScore }">
            {{ score }}
          </span>
        </div>
        
        <div class="stat-card">
          <span class="card-label">TIME ALIVE</span>
          <span class="card-value">{{ formattedTime }}</span>
        </div>

        <div class="stat-card full-width">
          <span class="card-label">RECORD SCORE</span>
          <span class="card-value yellow">{{ highScore }}</span>
        </div>
      </div>

      <!-- Restart Action -->
      <button class="restart-btn" @click="emit('restart')">
        Reboot System
      </button>
    </div>
  </div>
</template>

<style lang="scss" scoped>
@import '../assets/styles/variables';

.overlay-container {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(4, 2, 10, 0.85);
  backdrop-filter: blur(8px);
  @include flex-center;
  z-index: 100;
  animation: fadeIn 0.4s ease;
}

.game-over-box {
  @include glass-panel;
  padding: 40px;
  width: 90%;
  max-width: 460px;
  text-align: center;
  border: 1px solid rgba($color-primary, 0.3);
  @include glow-shadow($color-primary);
  animation: scaleIn 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.title {
  font-family: $font-hud;
  font-size: 2.2rem;
  font-weight: 900;
  margin-bottom: 5px;
  letter-spacing: 2px;
}

.neon-pink {
  color: $color-primary;
  @include neon-text($color-primary);
}

.subtitle {
  color: $color-text-muted;
  font-size: 1rem;
  margin-bottom: 25px;
  letter-spacing: 1px;
}

/* New Record Banner */
.high-score-banner {
  background: rgba($color-secondary, 0.1);
  border: 1px solid $color-secondary;
  border-radius: 6px;
  padding: 10px 0;
  margin-bottom: 25px;
  @include glow-shadow($color-secondary);
  animation: pulseBorder 1.5s infinite alternate;
}

.banner-text {
  font-family: $font-hud;
  font-size: 0.9rem;
  font-weight: 700;
  letter-spacing: 2px;
  color: $color-secondary;
}

.neon-cyan {
  @include neon-text($color-secondary);
}

/* Stats grid style */
.stats-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
  margin-bottom: 30px;
}

.stat-card {
  background: rgba(0, 0, 0, 0.3);
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 8px;
  padding: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  
  &.full-width {
    grid-column: span 2;
  }
}

.card-label {
  font-size: 0.75rem;
  color: $color-text-muted;
  font-family: $font-hud;
  letter-spacing: 1px;
  margin-bottom: 6px;
}

.card-value {
  font-family: $font-hud;
  font-size: 1.5rem;
  font-weight: 700;
  color: #fff;
  
  &.yellow {
    color: #e5c158;
    @include neon-text(#e5c158);
  }
  
  &.neon-cyan {
    color: $color-secondary;
    @include neon-text($color-secondary);
  }
  
  &.neon-pink {
    color: $color-primary;
    @include neon-text($color-primary);
  }
}

/* Reboot button */
.restart-btn {
  @include btn-style($color-secondary);
  font-size: 1.1rem;
  padding: 12px 30px;
  width: 100%;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes scaleIn {
  from { transform: scale(0.9); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}

@keyframes pulseBorder {
  0% { border-color: rgba($color-secondary, 0.6); }
  100% { border-color: rgba($color-secondary, 1); }
}
</style>
