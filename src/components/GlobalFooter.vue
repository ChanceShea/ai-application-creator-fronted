<template>
  <a-layout-footer class="footer">
    <div class="footer-top-border"></div>

    <div class="footer-main">
      <div class="footer-content">
        <div class="footer-left">
          <div class="footer-logo">
            <div class="footer-logo-mark">
              <span class="footer-logo-char">AI</span>
            </div>
            <div class="footer-logo-text">
              <span class="footer-logo-title">应用生成器</span>
              <span class="footer-logo-sub">BUILD SOMETHING RAW</span>
            </div>
          </div>

          <p class="footer-description">拒绝平庸，追求极致。用代码创造真实的价值。</p>
        </div>

        <div class="footer-right">
          <div class="footer-links">
            <div class="footer-link-group">
              <h3 class="footer-link-title">导航</h3>
              <a href="/" class="footer-link">首页</a>
              <a href="/about" class="footer-link">关于</a>
            </div>

            <div class="footer-link-group">
              <h3 class="footer-link-title">资源</h3>
              <a href="https://www.codefather.cn" target="_blank" class="footer-link">其他产品</a>
            </div>
          </div>

          <div class="footer-cta">
            <div class="cta-box">
              <span class="cta-label">准备开始了吗？</span>
              <button class="cta-btn">
                立即体验
                <span class="cta-btn-icon">↗</span>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="footer-bottom">
      <div class="footer-bottom-content">
        <div class="copyright">
          <span class="copyright-text">© 2026 AI Application Creator</span>
          <span class="copyright-dot">·</span>
          <span class="copyright-year">RAW EDITION</span>
        </div>

        <div class="footer-bottom-links">
          <a href="#" class="footer-bottom-link">隐私政策</a>
          <a href="#" class="footer-bottom-link">使用条款</a>
        </div>
      </div>
    </div>

    <div class="footer-decor">
      <div class="decor-line decor-line-1"></div>
      <div class="decor-line decor-line-2"></div>
      <div class="decor-line decor-line-3"></div>
    </div>
  </a-layout-footer>
</template>

<script lang="ts" setup></script>

<style scoped>
.footer {
  background: var(--bg-darker);
  border-top: var(--border-thick) solid var(--accent-lime);
  padding: 0;
  position: relative;
  overflow: hidden;
}

.footer-top-border {
  height: 1px;
  background: linear-gradient(
    90deg,
    transparent,
    var(--border-color),
    var(--accent-red),
    var(--border-color),
    transparent
  );
}

.footer-main {
  padding: 80px 40px 60px;
  max-width: 1400px;
  margin: 0 auto;
}

.footer-content {
  display: flex;
  justify-content: space-between;
  gap: 80px;
}

.footer-left {
  flex: 1;
  max-width: 500px;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 24px;
}

.footer-logo-mark {
  width: 64px;
  height: 64px;
  background: var(--accent-orange);
  display: flex;
  align-items: center;
  justify-content: center;
  border: var(--border-thick) solid var(--text-white);
  box-shadow: var(--shadow-hard);
  flex-shrink: 0;
}

.footer-logo-char {
  font-family: var(--font-mono);
  font-weight: 700;
  font-size: 22px;
  color: var(--bg-dark);
}

.footer-logo-text {
  display: flex;
  flex-direction: column;
  line-height: 1;
}

.footer-logo-title {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 24px;
  color: var(--text-white);
  letter-spacing: -0.5px;
}

.footer-logo-sub {
  font-family: var(--font-mono);
  font-size: 11px;
  color: var(--accent-orange);
  text-transform: uppercase;
  letter-spacing: 3px;
  margin-top: 6px;
}

.footer-description {
  font-family: var(--font-display);
  font-size: 16px;
  color: var(--text-muted);
  line-height: 1.8;
  margin: 0;
}

.footer-right {
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  gap: 40px;
}

.footer-links {
  display: flex;
  gap: 60px;
}

.footer-link-group {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.footer-link-title {
  font-family: var(--font-mono);
  font-size: 12px;
  font-weight: 700;
  color: var(--accent-lime);
  text-transform: uppercase;
  letter-spacing: 2px;
  margin: 0;
}

.footer-link {
  font-family: var(--font-display);
  font-size: 15px;
  color: var(--text-muted);
  text-decoration: none;
  transition: all 0.2s ease;
  padding: 4px 0;
  position: relative;
}

.footer-link::before {
  content: '';
  position: absolute;
  left: -12px;
  top: 50%;
  transform: translateY(-50%);
  width: 6px;
  height: 6px;
  background: var(--accent-lime);
  opacity: 0;
  transition: opacity 0.2s ease;
}

.footer-link:hover {
  color: var(--accent-lime);
  padding-left: 16px;
}

.footer-link:hover::before {
  opacity: 1;
}

.footer-cta {
  width: 100%;
}

.cta-box {
  background: var(--bg-card);
  border: var(--border-thick) solid var(--border-color);
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.cta-label {
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 2px;
}

.cta-btn {
  width: 100%;
  padding: 16px 24px;
  background: var(--accent-lime);
  border: var(--border-thick) solid var(--text-white);
  font-family: var(--font-mono);
  font-size: 14px;
  font-weight: 700;
  color: var(--bg-dark);
  text-transform: uppercase;
  letter-spacing: 2px;
  cursor: pointer;
  box-shadow: var(--shadow-hard);
  transition: all 0.15s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.cta-btn:hover {
  transform: translate(-3px, -3px);
  box-shadow: 9px 9px 0px rgba(0, 0, 0, 0.8);
}

.cta-btn:active {
  transform: translate(0, 0);
  box-shadow: 0 0 0 rgba(0, 0, 0, 0.8);
}

.cta-btn-icon {
  font-size: 16px;
  transition: transform 0.2s ease;
}

.cta-btn:hover .cta-btn-icon {
  transform: translate(4px, -4px);
}

.footer-bottom {
  border-top: 1px solid var(--border-color);
  padding: 24px 40px;
}

.footer-bottom-content {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.copyright {
  display: flex;
  align-items: center;
  gap: 8px;
}

.copyright-text {
  font-family: var(--font-mono);
  font-size: 13px;
  color: var(--text-muted);
}

.copyright-dot {
  color: var(--accent-red);
}

.copyright-year {
  font-family: var(--font-mono);
  font-size: 12px;
  font-weight: 700;
  color: var(--accent-lime);
  text-transform: uppercase;
  letter-spacing: 1px;
}

.footer-bottom-links {
  display: flex;
  gap: 24px;
}

.footer-bottom-link {
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--text-muted);
  text-decoration: none;
  text-transform: uppercase;
  letter-spacing: 1px;
  transition: color 0.2s ease;
}

.footer-bottom-link:hover {
  color: var(--accent-lime);
}

.footer-decor {
  position: absolute;
  bottom: 0;
  right: 0;
  pointer-events: none;
}

.decor-line {
  position: absolute;
  background: var(--accent-lime);
  opacity: 0.15;
}

.decor-line-1 {
  width: 200px;
  height: 3px;
  right: 0;
  bottom: 120px;
  transform: rotate(-45deg);
  transform-origin: right bottom;
}

.decor-line-2 {
  width: 150px;
  height: 3px;
  right: 40px;
  bottom: 80px;
  transform: rotate(-45deg);
  transform-origin: right bottom;
}

.decor-line-3 {
  width: 100px;
  height: 3px;
  right: 80px;
  bottom: 40px;
  transform: rotate(-45deg);
  transform-origin: right bottom;
}

@media (max-width: 968px) {
  .footer-main {
    padding: 60px 20px 40px;
  }

  .footer-content {
    flex-direction: column;
    gap: 50px;
  }

  .footer-links {
    gap: 40px;
  }

  .footer-bottom {
    padding: 20px;
  }

  .footer-bottom-content {
    flex-direction: column;
    gap: 16px;
    text-align: center;
  }
}
</style>
