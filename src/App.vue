<template>
  <el-container>
    <el-header>
      <CompanyHeader />
    </el-header>
    <el-main>
      <HeroBanner />
      <AboutSection />
      <ServicesSection />
      <ContactSection />
    </el-main>
    <el-footer>
      <p>&copy; 2025 成都鑫远航科技服务有限公司. All rights reserved.</p>
    </el-footer>
  </el-container>
</template>

<script setup lang="ts">
import CompanyHeader from './components/CompanyHeader.vue'
import HeroBanner from './components/HeroBanner.vue'
import AboutSection from './components/AboutSection.vue'
import ServicesSection from './components/ServicesSection.vue'
import ContactSection from './components/ContactSection.vue'
</script>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
