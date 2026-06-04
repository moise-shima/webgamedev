<script setup>
const props = defineProps({
  player: {
    type: Object,
    required: true
  },
  hazards: {
    type: Array,
    required: true
  },
  isGameActive: {
    type: Boolean,
    required: true
  }
});
</script>

<template>
  <div class="board-wrapper">
    <div class="board-frame">
      <svg 
        viewBox="0 0 800 600" 
        class="game-board"
        preserveAspectRatio="xMidYMid meet"
      >
        <!-- Custom Filter Defs for Neon Glows -->
        <defs>
          <filter id="glow-cyan" x="-50%" y="-50%" width="200%" height="200%">
            <feGaussianBlur stdDeviation="3" result="blur" />
            <feMerge>
              <feMergeNode in="blur" />
              <feMergeNode in="SourceGraphic" />
            </feMerge>
          </filter>
          
          <filter id="glow-pink" x="-50%" y="-50%" width="200%" height="200%">
            <feGaussianBlur stdDeviation="4" result="blur" />
            <feMerge>
              <feMergeNode in="blur" />
              <feMergeNode in="SourceGraphic" />
            </feMerge>
          </filter>
          
          <filter id="glow-purple" x="-50%" y="-50%" width="200%" height="200%">
            <feGaussianBlur stdDeviation="5" result="blur" />
            <feMerge>
              <feMergeNode in="blur" />
              <feMergeNode in="SourceGraphic" />
            </feMerge>
          </filter>
          
          <!-- Cybergrid background pattern -->
          <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
            <path 
              d="M 40 0 L 0 0 0 40" 
              fill="none" 
              stroke="rgba(112, 0, 255, 0.12)" 
              stroke-width="1"
            />
          </pattern>
        </defs>

        <!-- Grid Background -->
        <rect width="100%" height="100%" fill="url(#grid)" class="background-rect" />
        
        <!-- Subtle border glow -->
        <rect x="2" y="2" width="796" height="596" fill="none" stroke="rgba(0, 255, 255, 0.3)" stroke-width="4" rx="8" />

        <!-- RENDER HAZARDS -->
        <g v-for="hazard in hazards" :key="hazard.id" :transform="`translate(${hazard.x}, ${hazard.y})`">
          
          <!-- Type 1: METEOR (Rocky Asteroid) -->
          <g v-if="hazard.type === 'meteor'">
            <!-- Rocky body -->
            <polygon 
              points="-14,-8 -7,-16 8,-14 15,-3 12,9 -2,15 -14,6" 
              fill="#3d3545" 
              stroke="#eb5757" 
              stroke-width="1.5"
              filter="url(#glow-pink)"
            />
            <!-- Crack detail -->
            <path d="M-5,-5 L2,2 M3,-7 L-2,-1" stroke="#eb5757" stroke-width="1" />
          </g>

          <!-- Type 2: COMET (Fast Ice/Energy Ball with Tail) -->
          <g v-else-if="hazard.type === 'comet'">
            <!-- Comet Tail -->
            <path 
              d="M-22,0 L-4,-6 L4,-2 L12,0 L4,2 L-4,6 Z" 
              fill="rgba(0, 255, 255, 0.5)" 
              filter="url(#glow-cyan)"
            />
            <!-- Core -->
            <circle 
              r="7" 
              fill="#ffffff" 
              stroke="#00ffff" 
              stroke-width="1.5" 
              filter="url(#glow-cyan)"
            />
          </g>

          <!-- Type 3: PLASMA (Glowing Purple Orb) -->
          <g v-else-if="hazard.type === 'plasma'">
            <!-- Energy waves -->
            <circle 
              r="11" 
              fill="rgba(112, 0, 255, 0.25)" 
              stroke="#7000ff" 
              stroke-width="1"
              stroke-dasharray="3 2"
            />
            <!-- Core -->
            <circle 
              r="8" 
              fill="#9b59b6" 
              stroke="#ffffff" 
              stroke-width="1.5" 
              filter="url(#glow-purple)"
            />
          </g>
        </g>

        <!-- RENDER PLAYER -->
        <g 
          v-if="isGameActive"
          :transform="`translate(${player.x}, ${player.y})`" 
          class="player-group"
        >
          <!-- Thruster Flames -->
          <polygon 
            points="-8,8 0,22 8,8" 
            fill="#ffcc00" 
            opacity="0.8" 
            class="thruster-flame"
          />
          <polygon 
            points="-4,8 0,16 4,8" 
            fill="#ff3300" 
            opacity="0.9" 
            class="thruster-flame-inner"
          />

          <!-- Ship Wings -->
          <rect x="-19" y="0" width="5" height="9" fill="#7000ff" rx="1.5" />
          <rect x="14" y="0" width="5" height="9" fill="#7000ff" rx="1.5" />

          <!-- Main Fuselage -->
          <polygon 
            points="0,-16 -13,7 13,7" 
            fill="#ff007f" 
            stroke="#ffffff" 
            stroke-width="1.5" 
            filter="url(#glow-pink)"
          />

          <!-- Cockpit / Power Core -->
          <circle 
            cx="0" 
            cy="-2" 
            r="4.5" 
            fill="#00ffff" 
            filter="url(#glow-cyan)"
          />
        </g>
      </svg>
    </div>
  </div>
</template>

<style lang="scss" scoped>
@import '../assets/styles/variables';

.board-wrapper {
  width: 100%;
  max-width: 800px;
  display: flex;
  justify-content: center;
}

.board-frame {
  width: 100%;
  aspect-ratio: 4 / 3;
  @include glass-panel;
  overflow: hidden;
  padding: 4px;
}

.game-board {
  width: 100%;
  height: 100%;
  display: block;
  background-color: rgba(5, 2, 15, 0.95);
  border-radius: 8px;
}

.background-rect {
  transition: fill 0.3s ease;
}

/* Ship animations */
.thruster-flame {
  transform-origin: 0px 8px;
  animation: flicker 0.1s infinite alternate;
}
.thruster-flame-inner {
  transform-origin: 0px 8px;
  animation: flicker 0.08s infinite alternate-reverse;
}

@keyframes flicker {
  0% { transform: scaleY(0.85) scaleX(0.95); opacity: 0.7; }
  100% { transform: scaleY(1.15) scaleX(1.05); opacity: 1; }
}

.player-group {
  transition: transform 0.05s linear;
}
</style>
