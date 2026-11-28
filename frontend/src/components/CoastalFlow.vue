<template>
  <svg class="coastal-flow" viewBox="0 0 480 210" fill="none" aria-hidden="true" focusable="false">
    <path class="flow-back" d="M-30 160C80 200 80 0 220 70S350 230 510 85" />
    <path class="flow-middle" d="M-30 185C80 225 80 25 220 95S350 255 510 110" />
    <path class="flow-front" d="M-30 210C80 250 80 50 220 120S350 280 510 135" />
  </svg>
</template>

<style scoped>
.coastal-flow { width: 100%; height: 100%; pointer-events: none; }
path { stroke-width: 22px; stroke-linecap: round; transform-origin: center; animation: drift 9s ease-in-out infinite alternate; }
.flow-back { stroke: #d8e8eb; }
.flow-middle { stroke: #a8ced9; animation-delay: -2s; }
.flow-front { stroke: #69a8bf; animation-delay: -4s; }
@keyframes drift { from { transform: translateY(-5px) rotate(-2deg); } to { transform: translateY(5px) rotate(2deg); } }
@media (prefers-reduced-motion: reduce) { path { animation: none; } }
</style>
