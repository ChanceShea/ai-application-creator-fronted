<script setup lang="ts">
import { ConfigProvider } from 'ant-design-vue'
import BasicLayout from './layouts/BasicLayout.vue'
</script>

<template>
  <ConfigProvider
    :theme="{
      token: {
        colorPrimary: '#d4ff00',
        colorInfo: '#d4ff00',
        colorSuccess: '#22c55e',
        colorWarning: '#ff7700',
        colorError: '#ff3333',
        borderRadius: 0,
        colorBgContainer: '#141414',
        colorBgElevated: '#141414',
        colorBgLayout: '#0a0a0a',
        colorBgSpotlight: '#1a1a1a',
        colorText: '#ffffff',
        colorTextSecondary: 'rgba(255,255,255,0.6)',
        colorTextPlaceholder: 'rgba(255,255,255,0.4)',
        colorBorder: 'rgba(255,255,255,0.15)',
        colorBorderSecondary: 'rgba(255,255,255,0.1)',
        controlOutline: 'rgba(212, 255, 0, 0.2)',
        wireframe: false,
      },
      components: {
        Button: {
          colorPrimary: '#d4ff00',
          colorPrimaryHover: '#e8ff66',
          colorPrimaryActive: '#b8e600',
          colorText: '#0a0a0a',
          controlOutline: 'rgba(212, 255, 0, 0.2)',
          borderRadius: 0,
        },
        Input: {
          borderRadius: 0,
        },
        Card: {
          borderRadiusLG: 0,
        },
      },
    }"
  >
    <BasicLayout />
  </ConfigProvider>
</template>

<style scoped></style>
