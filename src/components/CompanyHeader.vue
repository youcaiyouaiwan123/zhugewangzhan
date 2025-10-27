<template>
  <div class="modern-header">
    <div class="header-container">
      <div class="logo-section" @click="scrollToTop">
        <div class="logo-icon">🚀</div>
        <div class="company-info">
          <h1 class="company-name">鑫远航科技</h1>
          <p class="company-subtitle">XinYuanHang Technology</p>
        </div>
      </div>
      
      <nav class="nav-section">
        <a href="#" @click="scrollToTop" class="nav-item active">首页</a>
        <a href="#about" @click="scrollToSection('about')" class="nav-item">关于我们</a>
        <a href="#services" @click="scrollToSection('services')" class="nav-item">服务领域</a>
        <a href="#contact" @click="scrollToSection('contact')" class="nav-item">联系我们</a>
      </nav>
    </div>
  </div>
</template>

<script lang="ts" setup>
const scrollToSection = (sectionId: string) => {
  const element = document.getElementById(sectionId)
  if (element) {
    element.scrollIntoView({ 
      behavior: 'smooth',
      block: 'start'
    })
  }
}

const scrollToTop = () => {
  window.scrollTo({
    top: 0,
    behavior: 'smooth'
  })
}
</script>

<style scoped>
.modern-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  background: transparent;
  border: none;
  padding: 0;
  margin: 0;
}

.header-container {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 18px 30px;
  min-height: 80px;
}

.logo-section {
  display: flex;
  align-items: center;
  gap: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  padding: 8px;
  border-radius: 12px;
}

.logo-section:hover {
  transform: translateY(-2px);
  background: rgba(255, 255, 255, 0.05);
}

.logo-icon {
  font-size: 2.5rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 12px;
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.3);
}

.company-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.company-name {
  font-size: 1.8rem;
  font-weight: 700;
  color: #ffffff;
  margin: 0;
  text-shadow: 2px 2px 6px rgba(0, 0, 0, 0.8);
  background: linear-gradient(135deg, #ffffff 0%, #f0f8ff 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  filter: brightness(1.1);
}

.company-subtitle {
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.8);
  margin: 0;
  font-style: italic;
  letter-spacing: 1px;
}

.nav-section {
  display: flex;
  gap: 8px;
}

.nav-item {
  padding: 12px 24px;
  color: rgba(255, 255, 255, 0.9);
  text-decoration: none;
  border-radius: 25px;
  font-weight: 500;
  font-size: 0.95rem;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.nav-item::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
  transition: left 0.5s;
}

.nav-item:hover::before {
  left: 100%;
}

.nav-item:hover {
  background: rgba(255, 255, 255, 0.1);
  color: #ffffff;
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.2);
}

.nav-item.active {
  background: transparent;
  color: #ffffff;
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.nav-item.active:hover {
  transform: translateY(-2px);
  background: rgba(255, 255, 255, 0.1);
  border-color: rgba(255, 255, 255, 0.5);
}

@media (max-width: 768px) {
  .header-container {
    padding: 12px 20px;
    flex-direction: column;
    gap: 15px;
  }
  
  .company-name {
    font-size: 1.5rem;
  }
  
  .nav-section {
    gap: 5px;
    flex-wrap: wrap;
    justify-content: center;
  }
  
  .nav-item {
    padding: 8px 16px;
    font-size: 0.9rem;
  }
}
</style>