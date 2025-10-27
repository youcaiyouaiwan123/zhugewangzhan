<template>
  <div class="about-section" id="about">
    <div class="container">
      <!-- 标题区域 -->
      <div class="section-header">
        <div class="header-badge">
          <span class="badge-icon">🚀</span>
          <span class="badge-text">ABOUT US</span>
        </div>
        <h2 class="section-title">
          <span class="title-main">关于我们</span>
          <span class="title-sub">专业科技服务，助力企业创新</span>
        </h2>
        <p class="section-description">
          成都鑫远航科技服务有限公司专注于为企业提供全方位科技服务，
          通过专业的技术支持和优质的服务，助力企业在科技创新道路上取得成功。
        </p>
      </div>

      <!-- 公司介绍卡片 -->
      <div class="company-intro">
        <div class="intro-grid">
          <div class="intro-card">
            <div class="card-icon">📊</div>
            <h3>十余年经验</h3>
            <p>专业从事知识产权服务、评估评价、项目申报、认证咨询</p>
          </div>
          <div class="intro-card">
            <div class="card-icon">👥</div>
            <h3>专业团队</h3>
            <p>拥有权威从业资格证和丰富行业经验的专业团队</p>
          </div>
          <div class="intro-card">
            <div class="card-icon">🎯</div>
            <h3>全程服务</h3>
            <p>从项目咨询到实施的全程服务，为企业可持续发展护航</p>
          </div>
        </div>
      </div>

      <!-- 核心优势 -->
      <div class="core-advantages">
        <h3 class="advantages-title">核心优势</h3>
        <div class="advantages-container">
          <div class="advantage-card" v-for="(advantage, index) in advantages" :key="index">
            <div class="advantage-number">{{ String(index + 1).padStart(2, '0') }}</div>
            <div class="advantage-content">
              <div class="advantage-icon">
                <component :is="advantage.icon" />
              </div>
              <h4>{{ advantage.title }}</h4>
              <p>{{ advantage.description }}</p>
            </div>
          </div>
        </div>
      </div>

      <!-- 业务范围 -->
      <div class="business-scope">
        <h3 class="scope-title">业务范围</h3>
        <div class="scope-content">
          <div class="scope-visual">
            <div class="central-hub">
              <div class="hub-icon">🏢</div>
              <span>知识产权服务</span>
            </div>
            <div class="scope-branches">
              <div class="branch-item branch-1">
                <div class="branch-icon">📋</div>
                <span>评估评价</span>
              </div>
              <div class="branch-item branch-2">
                <div class="branch-icon">📝</div>
                <span>项目申报</span>
              </div>
              <div class="branch-item branch-3">
                <div class="branch-icon">🏆</div>
                <span>认证咨询</span>
              </div>
            </div>
          </div>
          
          <div class="scope-info">
            <div class="info-text">
              <p>我们为企业提供专业的知识产权全链条服务，涵盖评估评价、项目申报、认证咨询等多个领域，助力企业在科技创新中获得竞争优势。</p>
            </div>
            <div class="service-features">
              <div class="feature-tag" v-for="feature in serviceFeatures" :key="feature">
                <span class="tag-icon">✓</span>
                <span>{{ feature }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { Star, Trophy, Lightning, User } from '@element-plus/icons-vue'

const advantages = [
  {
    icon: Star,
    title: '专业团队',
    description: '拥有多年行业经验的专业团队，为客户提供专业可靠的服务'
  },
  {
    icon: Trophy,
    title: '优质服务',
    description: '以客户需求为导向，提供个性化的解决方案和贴心服务'
  },
  {
    icon: Lightning,
    title: '创新驱动',
    description: '紧跟科技发展趋势，不断创新服务模式和技术手段'
  },
  {
    icon: User,
    title: '质量保证',
    description: '严格的质量管理体系，确保服务质量和客户满意度'
  }
]

const serviceFeatures = [
  '以服务为基础',
  '以客户为宗旨',
  '以创新为动力',
  '以质量为保证'
]
</script>

<style scoped>
.about-section {
  padding: 120px 0;
  background: transparent;
  position: relative;
  overflow: hidden;
}

.about-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.1) 0%, rgba(118, 75, 162, 0.1) 100%);
  z-index: 1;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 30px;
  position: relative;
  z-index: 2;
}

/* 标题区域 */
.section-header {
  text-align: center;
  margin-bottom: 80px;
  animation: fadeInUp 1s ease-out;
}

.header-badge {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  background: rgba(255, 255, 255, 0.1);
  padding: 12px 24px;
  border-radius: 50px;
  margin-bottom: 30px;
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.badge-icon {
  font-size: 1.5rem;
}

.badge-text {
  font-size: 1rem;
  font-weight: 600;
  letter-spacing: 2px;
  color: white;
}

.section-title {
  margin-bottom: 30px;
}

.title-main {
  display: block;
  font-size: 3.5rem;
  font-weight: 800;
  background: linear-gradient(135deg, #ffffff 0%, #e3f2fd 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 15px;
}

.title-sub {
  display: block;
  font-size: 1.3rem;
  color: rgba(255, 255, 255, 0.8);
  font-weight: 400;
  font-style: italic;
}

.section-description {
  font-size: 1.2rem;
  color: rgba(255, 255, 255, 0.9);
  line-height: 1.8;
  max-width: 800px;
  margin: 0 auto;
}

/* 公司介绍卡片 */
.company-intro {
  margin-bottom: 80px;
  animation: fadeInUp 1s ease-out 0.2s both;
}

.intro-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
}

.intro-card {
  background: rgba(255, 255, 255, 0.1);
  padding: 40px 30px;
  border-radius: 20px;
  text-align: center;
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.intro-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
  transition: left 0.5s;
}

.intro-card:hover::before {
  left: 100%;
}

.intro-card:hover {
  transform: translateY(-10px);
  background: rgba(255, 255, 255, 0.15);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
}

.card-icon {
  font-size: 3rem;
  margin-bottom: 20px;
  display: block;
}

.intro-card h3 {
  font-size: 1.5rem;
  color: white;
  margin-bottom: 15px;
  font-weight: 600;
}

.intro-card p {
  color: rgba(255, 255, 255, 0.9);
  line-height: 1.6;
  margin: 0;
}

/* 核心优势 */
.core-advantages {
  margin-bottom: 80px;
  animation: fadeInUp 1s ease-out 0.4s both;
}

.advantages-title {
  text-align: center;
  font-size: 2.5rem;
  color: white;
  margin-bottom: 60px;
  font-weight: 700;
  position: relative;
}

.advantages-title::after {
  content: '';
  position: absolute;
  bottom: -15px;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 4px;
  background: linear-gradient(90deg, #667eea, #764ba2);
  border-radius: 2px;
}

.advantages-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 30px;
}

.advantage-card {
  background: rgba(255, 255, 255, 0.1);
  padding: 40px 30px;
  border-radius: 20px;
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.advantage-card:hover {
  transform: translateY(-10px);
  background: rgba(255, 255, 255, 0.15);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
}

.advantage-number {
  position: absolute;
  top: 20px;
  right: 20px;
  font-size: 3rem;
  font-weight: 800;
  color: rgba(255, 255, 255, 0.1);
  line-height: 1;
}

.advantage-content {
  position: relative;
  z-index: 2;
}

.advantage-icon {
  width: 70px;
  height: 70px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 25px;
  box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
}

.advantage-icon .el-icon {
  font-size: 2rem;
  color: white;
}

.advantage-card h4 {
  font-size: 1.4rem;
  color: white;
  margin-bottom: 15px;
  font-weight: 600;
}

.advantage-card p {
  color: rgba(255, 255, 255, 0.9);
  line-height: 1.6;
  margin: 0;
}

/* 业务范围 */
.business-scope {
  animation: fadeInUp 1s ease-out 0.6s both;
}

.scope-title {
  text-align: center;
  font-size: 2.5rem;
  color: white;
  margin-bottom: 60px;
  font-weight: 700;
  position: relative;
}

.scope-title::after {
  content: '';
  position: absolute;
  bottom: -15px;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 4px;
  background: linear-gradient(90deg, #667eea, #764ba2);
  border-radius: 2px;
}

.scope-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.scope-visual {
  position: relative;
  height: 400px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.central-hub {
  position: absolute;
  width: 150px;
  height: 150px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: 600;
  font-size: 1rem;
  box-shadow: 0 15px 40px rgba(102, 126, 234, 0.4);
  z-index: 3;
}

.hub-icon {
  font-size: 2.5rem;
  margin-bottom: 8px;
}

.scope-branches {
  position: relative;
  width: 100%;
  height: 100%;
}

.branch-item {
  position: absolute;
  width: 120px;
  height: 120px;
  background: rgba(255, 255, 255, 0.15);
  border-radius: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: 600;
  font-size: 0.9rem;
  backdrop-filter: blur(20px);
  border: 2px solid rgba(255, 255, 255, 0.3);
  transition: all 0.4s ease;
  animation: float 6s ease-in-out infinite;
}

.branch-item:hover {
  transform: scale(1.1);
  background: rgba(255, 255, 255, 0.25);
  box-shadow: 0 10px 30px rgba(255, 255, 255, 0.2);
}

.branch-icon {
  font-size: 2rem;
  margin-bottom: 8px;
}

.branch-1 {
  top: 20px;
  left: 50%;
  transform: translateX(-50%);
  animation-delay: 0s;
}

.branch-2 {
  bottom: 20px;
  left: 20px;
  animation-delay: 2s;
}

.branch-3 {
  bottom: 20px;
  right: 20px;
  animation-delay: 4s;
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-10px); }
}

.scope-info {
  padding: 20px 0;
}

.info-text p {
  font-size: 1.2rem;
  color: rgba(255, 255, 255, 0.9);
  line-height: 1.8;
  margin-bottom: 40px;
}

.service-features {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

.feature-tag {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 15px 20px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 50px;
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  transition: all 0.3s ease;
}

.feature-tag:hover {
  background: rgba(255, 255, 255, 0.15);
  transform: translateX(5px);
}

.tag-icon {
  color: #64b5f6;
  font-weight: bold;
  font-size: 1.2rem;
}

.feature-tag span:last-child {
  color: white;
  font-weight: 500;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 1024px) {
  .scope-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .scope-visual {
    height: 300px;
  }
  
  .central-hub {
    width: 120px;
    height: 120px;
    font-size: 0.9rem;
  }
  
  .branch-item {
    width: 100px;
    height: 100px;
    font-size: 0.8rem;
  }
}

@media (max-width: 768px) {
  .about-section {
    padding: 80px 0;
  }
  
  .title-main {
    font-size: 2.5rem;
  }
  
  .intro-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  .advantages-container {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  .service-features {
    grid-template-columns: 1fr;
    gap: 15px;
  }
  
  .scope-visual {
    height: 250px;
  }
  
  .central-hub {
    width: 100px;
    height: 100px;
    font-size: 0.8rem;
  }
  
  .branch-item {
    width: 80px;
    height: 80px;
    font-size: 0.7rem;
  }
  
  .hub-icon, .branch-icon {
    font-size: 1.5rem;
  }
}
</style>