<template>
  <div class="services-section" id="services">
    <div class="container">
      <!-- 标题区域 -->
      <div class="section-header">
        <div class="header-badge">
          <span class="badge-icon">⚡</span>
          <span class="badge-text">SERVICES</span>
        </div>
        <h2 class="section-title">
          <span class="title-main">服务领域</span>
          <span class="title-sub">专业科技服务，助力企业创新发展</span>
        </h2>
        <p class="section-description">
          我们专注于为企业提供全方位的科技服务解决方案，
          从知识产权保护到项目申报，从评估评价到认证咨询，全程护航企业发展。
        </p>
      </div>

      <!-- 服务卡片网格 -->
      <div class="services-grid">
        <div class="service-card" v-for="(service, index) in services" :key="index">
          <div class="card-header">
            <div class="service-icon">
              <span v-html="service.icon"></span>
            </div>
            <div class="service-number">{{ String(index + 1).padStart(2, '0') }}</div>
          </div>
          <div class="card-content">
            <h3>{{ service.title }}</h3>
            <p class="service-subtitle">{{ service.subtitle }}</p>
            <div class="service-features">
              <div class="feature-item" v-for="feature in service.features" :key="feature">
                <span class="feature-icon">✓</span>
                <span>{{ feature }}</span>
              </div>
            </div>
          </div>
          
        </div>
      </div>

      <!-- 合作伙伴区域 -->
      <div class="partners-section">
        <div class="partners-header">
          <h3>合作共赢未来</h3>
          <p class="partners-subtitle">WIN FUTURE TOGETHER</p>
        </div>
        <div class="partners-content">
          <div class="partners-image-container">
            <img src="/hezuodanwei.png" alt="合作单位" class="partners-image" />
            <div class="image-overlay">
              <div class="overlay-content">
                <h4>携手共创美好未来</h4>
                <p>与众多知名企业建立长期合作关系，共同推动科技创新发展</p>
              </div>
            </div>
          </div>
          <div class="partners-stats">
            <div class="stat-item">
              <div class="stat-number">500+</div>
              <div class="stat-label">合作企业</div>
            </div>
            <div class="stat-item">
              <div class="stat-number">10000+</div>
              <div class="stat-label">成功案例</div>
            </div>
            <div class="stat-item">
              <div class="stat-number">100%</div>
              <div class="stat-label">客户满意度</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ServicesSection',
  data() {
    return {
      services: [
        {
          title: '知识产权服务',
          subtitle: 'Intellectual Property Services',
          icon: '🛡️',
          features: [
            '计算机软件著作权登记服务',
            '作品著作权登记服务',
            '软件著作权认证服务',
            '发明、实用新型、外观专利代理'
          ]
        },
        {
          title: '评估评价',
          subtitle: 'Assessment & Evaluation',
          icon: '📊',
          features: [
            '软件企业评估',
            '软件产品评估',
            '软件企业信用评价',
            '科技成果评价'
          ]
        },
        {
          title: '项目申报',
          subtitle: 'Project Declaration',
          icon: '📋',
          features: [
            '科技型中小企业',
            '国家高新技术企业认定',
            '四川省创新型中小企业认定',
            '等级、国家级专精特新企业认定'
          ]
        },
        {
          title: '认证咨询',
          subtitle: 'Certification Consulting',
          icon: '🔐',
          features: [
            '信息安全服务资质 (CCRC)',
            '能力成熟度集成模型 (CMMI)',
            '数据管理能力成熟度评估模型(DCMM)'
          ]
        }
      ]
    }
  }
}
</script>

<style scoped>
.services-section {
  padding: 120px 0;
  background: transparent;
  position: relative;
  overflow: hidden;
}

.services-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: 
    radial-gradient(circle at 20% 80%, rgba(120, 119, 198, 0.3) 0%, transparent 50%),
    radial-gradient(circle at 80% 20%, rgba(255, 119, 198, 0.3) 0%, transparent 50%),
    radial-gradient(circle at 40% 40%, rgba(120, 219, 255, 0.2) 0%, transparent 50%);
  animation: float 20s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0px) rotate(0deg); }
  33% { transform: translateY(-20px) rotate(1deg); }
  66% { transform: translateY(10px) rotate(-1deg); }
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 20px;
  position: relative;
  z-index: 1;
}

/* 标题区域 */
.section-header {
  text-align: center;
  margin-bottom: 100px;
  position: relative;
}

.header-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  padding: 12px 24px;
  border-radius: 50px;
  margin-bottom: 30px;
  transition: all 0.3s ease;
}

.header-badge:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.badge-icon {
  font-size: 1.2rem;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.1); }
}

.badge-text {
  color: rgba(255, 255, 255, 0.9);
  font-weight: 600;
  letter-spacing: 2px;
  font-size: 0.9rem;
}

.section-title {
  margin-bottom: 30px;
}

.title-main {
  display: block;
  font-size: 4rem;
  font-weight: 800;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 10px;
  line-height: 1.2;
}

.title-sub {
  display: block;
  font-size: 1.3rem;
  color: rgba(255, 255, 255, 0.7);
  font-weight: 300;
  letter-spacing: 1px;
}

.section-description {
  font-size: 1.2rem;
  color: rgba(255, 255, 255, 0.8);
  max-width: 800px;
  margin: 0 auto;
  line-height: 1.8;
  font-weight: 300;
}

/* 服务卡片网格 */
.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 30px;
  margin-bottom: 120px;
}

.service-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 24px;
  padding: 0;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  position: relative;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.service-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #667eea, #764ba2);
  transition: all 0.3s ease;
}

.service-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 30px 60px rgba(0, 0, 0, 0.2);
  border-color: rgba(255, 255, 255, 0.2);
}

.service-card:hover::before {
  height: 6px;
  background: linear-gradient(90deg, #764ba2, #667eea);
}

.card-header {
  padding: 40px 30px 20px;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.service-icon {
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2.5rem;
  transition: all 0.3s ease;
  box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
}

.service-card:hover .service-icon {
  transform: scale(1.1) rotate(5deg);
  box-shadow: 0 15px 40px rgba(102, 126, 234, 0.4);
}

.service-number {
  font-size: 1.5rem;
  font-weight: 800;
  color: rgba(255, 255, 255, 0.3);
  line-height: 1;
}

.card-content {
  padding: 0 30px;
  flex: 1;
}

.card-content h3 {
  font-size: 1.8rem;
  color: rgba(255, 255, 255, 0.95);
  margin-bottom: 8px;
  font-weight: 700;
}

.service-subtitle {
  color: rgba(255, 255, 255, 0.6);
  font-size: 1rem;
  margin-bottom: 25px;
  font-style: italic;
  font-weight: 300;
}

.service-features {
  margin-bottom: 30px;
}

.feature-item {
  display: flex;
  align-items: center;
  margin-bottom: 12px;
  color: rgba(255, 255, 255, 0.8);
  transition: all 0.3s ease;
}

.feature-item:hover {
  color: rgba(255, 255, 255, 1);
  transform: translateX(5px);
}

.feature-icon {
  width: 20px;
  height: 20px;
  background: linear-gradient(135deg, #667eea, #764ba2);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 15px;
  font-size: 0.8rem;
  color: white;
  font-weight: bold;
  flex-shrink: 0;
}

.card-footer {
  padding: 20px 30px 40px;
}

.learn-more-btn {
  width: 100%;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: rgba(255, 255, 255, 0.9);
  padding: 15px 20px;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: space-between;
  backdrop-filter: blur(10px);
}

.learn-more-btn:hover {
  background: rgba(255, 255, 255, 0.15);
  border-color: rgba(255, 255, 255, 0.3);
  transform: translateY(-2px);
}

.btn-arrow {
  transition: transform 0.3s ease;
}

.learn-more-btn:hover .btn-arrow {
  transform: translateX(5px);
}

/* 合作伙伴区域 */
.partners-section {
  margin-top: 80px;
}

.partners-header {
  text-align: center;
  margin-bottom: 60px;
}

.partners-header h3 {
  font-size: 3rem;
  font-weight: 800;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 10px;
}

.partners-subtitle {
  color: rgba(255, 255, 255, 0.6);
  font-size: 1.2rem;
  letter-spacing: 2px;
  font-weight: 300;
}

.partners-content {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 60px;
  align-items: center;
}

.partners-image-container {
  position: relative;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);
}

.partners-image {
  width: 100%;
  height: auto;
  display: block;
  transition: transform 0.3s ease;
}

.partners-image-container:hover .partners-image {
  transform: scale(1.05);
}

.image-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.8) 0%, rgba(118, 75, 162, 0.8) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.partners-image-container:hover .image-overlay {
  opacity: 1;
}

.overlay-content {
  text-align: center;
  color: white;
  padding: 40px;
}

.overlay-content h4 {
  font-size: 1.8rem;
  margin-bottom: 15px;
  font-weight: 700;
}

.overlay-content p {
  font-size: 1.1rem;
  line-height: 1.6;
  opacity: 0.9;
}

.partners-stats {
  display: flex;
  flex-direction: column;
  gap: 40px;
}

.stat-item {
  text-align: center;
  padding: 30px;
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  transition: all 0.3s ease;
}

.stat-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.1);
  border-color: rgba(255, 255, 255, 0.2);
}

.stat-number {
  font-size: 3rem;
  font-weight: 800;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 10px;
}

.stat-label {
  color: rgba(255, 255, 255, 0.7);
  font-size: 1.1rem;
  font-weight: 500;
}

/* 响应式设计 */
@media (max-width: 1200px) {
  .partners-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .partners-stats {
    flex-direction: row;
    justify-content: center;
  }
}

@media (max-width: 768px) {
  .services-section {
    padding: 80px 0;
  }
  
  .section-header {
    margin-bottom: 60px;
  }
  
  .title-main {
    font-size: 2.5rem;
  }
  
  .title-sub {
    font-size: 1.1rem;
  }
  
  .services-grid {
    grid-template-columns: 1fr;
    gap: 20px;
    margin-bottom: 80px;
  }
  
  .service-card {
    margin: 0 10px;
  }
  
  .card-header {
    padding: 30px 20px 15px;
  }
  
  .card-content {
    padding: 0 20px;
  }
  
  .card-footer {
    padding: 15px 20px 30px;
  }
  
  .partners-stats {
    flex-direction: column;
    gap: 20px;
  }
  
  .stat-item {
    padding: 20px;
  }
  
  .stat-number {
    font-size: 2.5rem;
  }
}

@media (max-width: 480px) {
  .title-main {
    font-size: 2rem;
  }
  
  .service-icon {
    width: 60px;
    height: 60px;
    font-size: 2rem;
  }
  
  .card-content h3 {
    font-size: 1.5rem;
  }
  
  .partners-header h3 {
    font-size: 2rem;
  }
}
</style>