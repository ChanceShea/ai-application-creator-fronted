<template>
  <a-layout-header class="header">
    <div class="header-container">
      <div class="header-left">
        <RouterLink to="/" class="logo-link">
          <div class="logo-wrapper">
            <div class="logo-mark">
              <span class="logo-char">AI</span>
            </div>
            <h1 class="site-title">
              <span class="title-part">应用</span>
              <span class="title-accent">生成器</span>
            </h1>
          </div>
        </RouterLink>
      </div>

      <div class="header-center">
        <nav class="nav-menu">
          <a
            v-for="item in menuItems"
            :key="item.key"
            :href="item.external ? item.url : '#'"
            :class="['nav-item', { active: selectedKeys[0] === item.key }]"
            @click.prevent="handleMenuClick(item)"
            :target="item.external ? '_blank' : '_self'"
          >
            <span class="nav-item-text">{{ item.label }}</span>
            <span class="nav-item-line"></span>
          </a>
        </nav>
      </div>

      <div class="header-right">
        <button class="login-btn">
          <span class="btn-text">登录</span>
          <span class="btn-icon">→</span>
        </button>
      </div>
    </div>

    <div class="header-border"></div>
  </a-layout-header>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

interface MenuItem {
  key: string
  label: string
  external: boolean
  url?: string
}

const selectedKeys = ref<string[]>(['/'])
const router = useRouter()

router.afterEach((to) => {
  selectedKeys.value = [to.path]
})

const menuItems = ref<MenuItem[]>([
  {
    key: '/',
    label: '首页',
    external: false,
  },
  {
    key: '/about',
    label: '关于',
    external: false,
  },
  {
    key: 'external',
    label: '其他产品',
    external: true,
    url: 'https://www.codefather.cn',
  },
])

// 处理菜单点击
const handleMenuClick = (item: MenuItem) => {
  selectedKeys.value = [item.key]
  if (item.external && item.url) {
    window.open(item.url, '_blank')
  } else if (item.key.startsWith('/')) {
    router.push(item.key)
  }
}
</script>

<style scoped>
.header {
  position: sticky;
  top: 0;
  z-index: 1000;
  background: var(--bg-darker);
  border-bottom: var(--border-thick) solid var(--accent-lime);
  height: auto;
  padding: 0;
}

.header-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24px 40px;
  max-width: 1400px;
  margin: 0 auto;
}

.header-left {
  flex-shrink: 0;
}

.logo-link {
  text-decoration: none;
  color: inherit;
}

.logo-wrapper {
  display: flex;
  align-items: center;
  gap: 16px;
}

.logo-mark {
  width: 56px;
  height: 56px;
  background: var(--accent-lime);
  display: flex;
  align-items: center;
  justify-content: center;
  border: var(--border-thick) solid var(--text-white);
  box-shadow: var(--shadow-hard);
  transition: all 0.2s ease;
}

.logo-mark:hover {
  transform: translate(-3px, -3px);
  box-shadow: 9px 9px 0px rgba(0, 0, 0, 0.8);
}

.logo-char {
  font-family: var(--font-mono);
  font-weight: 700;
  font-size: 20px;
  color: var(--bg-dark);
}

.site-title {
  display: flex;
  flex-direction: column;
  line-height: 1;
}

.title-part {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 20px;
  color: var(--text-white);
  letter-spacing: -0.5px;
}

.title-accent {
  font-family: var(--font-mono);
  font-weight: 400;
  font-size: 14px;
  color: var(--accent-lime);
  text-transform: uppercase;
  letter-spacing: 2px;
}

.header-center {
  flex: 1;
  display: flex;
  justify-content: center;
}

.nav-menu {
  display: flex;
  gap: 8px;
}

.nav-item {
  position: relative;
  padding: 12px 24px;
  font-family: var(--font-mono);
  font-size: 14px;
  color: var(--text-muted);
  text-decoration: none;
  text-transform: uppercase;
  letter-spacing: 1px;
  border: var(--border-thick) solid transparent;
  transition: all 0.2s ease;
  display: inline-flex;
  flex-direction: column;
  align-items: center;
}

.nav-item:hover {
  color: var(--accent-lime);
  background: rgba(212, 255, 0, 0.05);
}

.nav-item.active {
  color: var(--accent-lime);
  border-color: var(--accent-lime);
  background: rgba(212, 255, 0, 0.1);
}

.nav-item-text {
  position: relative;
  z-index: 1;
}

.nav-item-line {
  position: absolute;
  bottom: -3px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 3px;
  background: var(--accent-lime);
  transition: width 0.3s ease;
}

.nav-item:hover .nav-item-line,
.nav-item.active .nav-item-line {
  width: 100%;
}

.header-right {
  flex-shrink: 0;
}

.login-btn {
  position: relative;
  padding: 14px 32px;
  background: var(--accent-red);
  border: var(--border-thick) solid var(--text-white);
  font-family: var(--font-mono);
  font-size: 14px;
  font-weight: 700;
  color: var(--text-white);
  text-transform: uppercase;
  letter-spacing: 2px;
  cursor: pointer;
  box-shadow: var(--shadow-hard);
  transition: all 0.15s ease;
  display: inline-flex;
  align-items: center;
  gap: 12px;
}

.login-btn:hover {
  transform: translate(-3px, -3px);
  box-shadow: 9px 9px 0px rgba(0, 0, 0, 0.8);
}

.login-btn:active {
  transform: translate(0, 0);
  box-shadow: 0 0 0 rgba(0, 0, 0, 0.8);
}

.btn-text {
  position: relative;
  z-index: 1;
}

.btn-icon {
  font-size: 18px;
  transition: transform 0.2s ease;
}

.login-btn:hover .btn-icon {
  transform: translateX(4px);
}

.header-border {
  height: 1px;
  background: linear-gradient(
    90deg,
    transparent,
    var(--border-color),
    var(--accent-lime),
    var(--border-color),
    transparent
  );
}

@media (max-width: 968px) {
  .header-container {
    padding: 16px 20px;
  }

  .header-center {
    display: none;
  }
}
</style>
