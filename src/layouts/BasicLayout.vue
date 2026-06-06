<template>
  <a-layout class="basic-layout">
    <div class="background-layer">
      <div class="grid-pattern"></div>
      <div class="noise-overlay"></div>
      <div class="decor-elements">
        <div class="decor-circle decor-circle-1"></div>
        <div class="decor-circle decor-circle-2"></div>
        <div class="decor-cross decor-cross-1"></div>
        <div class="decor-cross decor-cross-2"></div>
      </div>
    </div>

    <GlobalHeader />

    <a-layout-content class="main-content">
      <div class="content-wrapper">
        <router-view />
      </div>
    </a-layout-content>

    <GlobalFooter />
  </a-layout>
</template>

<script lang="ts" setup>
import GlobalHeader from '@/components/GlobalHeader.vue'
import GlobalFooter from '@/components/GlobalFooter.vue'
</script>

<style scoped>
.basic-layout {
  min-height: 100vh;
  position: relative;
  background: var(--bg-dark);
  overflow-x: hidden;
}

.background-layer {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 0;
  pointer-events: none;
}

.grid-pattern {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image:
    linear-gradient(rgba(212, 255, 0, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(212, 255, 0, 0.03) 1px, transparent 1px);
  background-size: 60px 60px;
}

.grid-pattern::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background:
    radial-gradient(circle at 20% 30%, rgba(212, 255, 0, 0.08) 0%, transparent 50%),
    radial-gradient(circle at 80% 70%, rgba(255, 51, 51, 0.06) 0%, transparent 50%);
}

.noise-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  opacity: 0.04;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
}

.decor-elements {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
}

.decor-circle {
  position: absolute;
  border: 3px solid var(--accent-lime);
  border-radius: 50%;
  opacity: 0.1;
}

.decor-circle-1 {
  width: 300px;
  height: 300px;
  top: 20%;
  left: -150px;
  animation: float 20s ease-in-out infinite;
}

.decor-circle-2 {
  width: 200px;
  height: 200px;
  bottom: 30%;
  right: -100px;
  border-color: var(--accent-red);
  animation: float 25s ease-in-out infinite reverse;
}

.decor-cross {
  position: absolute;
  opacity: 0.08;
}

.decor-cross::before,
.decor-cross::after {
  content: '';
  position: absolute;
  background: var(--accent-lime);
}

.decor-cross::before {
  width: 3px;
  height: 60px;
  left: 50%;
  transform: translateX(-50%);
}

.decor-cross::after {
  width: 60px;
  height: 3px;
  top: 50%;
  transform: translateY(-50%);
}

.decor-cross-1 {
  top: 15%;
  right: 15%;
  transform: rotate(45deg);
}

.decor-cross-2 {
  bottom: 25%;
  left: 10%;
  transform: rotate(-20deg);
}

.main-content {
  position: relative;
  z-index: 1;
  padding: 0;
  flex: 1;
}

.content-wrapper {
  max-width: 1400px;
  margin: 0 auto;
  padding: 60px 40px;
  min-height: calc(100vh - 120px);
}

@keyframes float {
  0%,
  100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-30px) rotate(5deg);
  }
}

@media (max-width: 968px) {
  .content-wrapper {
    padding: 40px 20px;
  }

  .decor-circle-1 {
    width: 200px;
    height: 200px;
    left: -100px;
  }

  .decor-circle-2 {
    width: 150px;
    height: 150px;
    right: -75px;
  }
}
</style>
