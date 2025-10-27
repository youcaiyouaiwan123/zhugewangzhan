<template>
  <div class="contact-section" id="contact">
    <div class="container">
      <!-- 标题区域 -->
      <div class="section-header">
        <div class="header-badge">
          <span class="badge-icon">📞</span>
          <span class="badge-text">CONTACT</span>
        </div>
        <h2 class="section-title">
          <span class="title-main">联系我们</span>
          <span class="title-sub">开启合作之旅，共创美好未来</span>
        </h2>
        <p class="section-description">
          我们期待与您的合作，为您提供专业的科技服务解决方案。
          无论您有任何疑问或需求，我们的专业团队都将竭诚为您服务。
        </p>
      </div>

      <!-- 主要内容区域 -->
      <div class="contact-content">
        <!-- 联系信息卡片 -->
        <div class="contact-info-grid">
          <div class="contact-card" v-for="(contact, index) in contactInfo" :key="index">
            <div class="card-icon">
              <span v-html="contact.icon"></span>
            </div>
            <div class="card-content">
              <h3>{{ contact.title }}</h3>
              <div class="contact-details">
                <p v-for="detail in contact.details" :key="detail">{{ detail }}</p>
              </div>
            </div>
            <div class="card-decoration"></div>
          </div>
        </div>

        <!-- 微信二维码和地图区域 -->
        <div class="additional-info">
          <!-- 微信二维码 -->
          <div class="qr-section">
            <div class="qr-card">
              <div class="qr-header">
                <h3>关注我们</h3>
                <p>扫码获取更多服务信息</p>
              </div>
              <div class="qr-image-container">
                <img src="/wx.png" alt="微信二维码" class="qr-image" />
                <div class="qr-overlay">
                  <span class="qr-text">微信扫一扫</span>
                </div>
              </div>
            </div>
          </div>

          <!-- 地图位置 -->
          <div class="location-section">
            <div class="location-card">
              <div class="location-header">
                <h3>📍 公司位置</h3>
                <p>欢迎您的到访</p>
              </div>
              <div class="location-content">
                <div class="location-info">
                  <h4>成都鑫远航科技服务有限公司</h4>
                  <p class="address">成都市高新区益州大道666号</p>
                  <p class="phone">客服热线：13693451875</p>
                </div>
                <div class="map-actions">
                  <a href="https://map.baidu.com/search/成都市高新区益州大道666号" target="_blank" class="map-btn">
                    <span class="btn-icon">🗺️</span>
                    <span>百度地图</span>
                  </a>
                  <a href="https://ditu.amap.com/search?query=成都市高新区益州大道666号" target="_blank" class="map-btn">
                    <span class="btn-icon">📍</span>
                    <span>高德地图</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ContactSection',
  data() {
    return {
      contactInfo: [
        {
          title: '公司地址',
          icon: '📍',
          details: ['成都市高新区益州大道666号']
        },
        {
          title: '联系电话',
          icon: '📞',
          details: ['13693451875']
        },
        {
          title: '电子邮箱',
          icon: '✉️',
          details: ['1203221569@qq.com']
        },
        {
          title: '工作时间',
          icon: '🕒',
          details: ['周一至周五：9:00-18:00', '周六：9:00-12:00']
        }
      ]
    }
  }
}
</script>

<style scoped>
.contact-section {
  padding: 120px 0;
  background: transparent;
  position: relative;
  overflow: hidden;
}

.contact-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: 
    radial-gradient(circle at 30% 70%, rgba(102, 126, 234, 0.2) 0%, transparent 50%),
    radial-gradient(circle at 70% 30%, rgba(118, 75, 162, 0.2) 0%, transparent 50%);
  animation: float 15s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0px) rotate(0deg); }
  50% { transform: translateY(-15px) rotate(1deg); }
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

/* 主要内容区域 */
.contact-content {
  display: flex;
  flex-direction: column;
  gap: 80px;
}

/* 联系信息网格 */
.contact-info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
}

.contact-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 24px;
  padding: 40px 30px;
  position: relative;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  height: 100%;
}

.contact-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #667eea, #764ba2);
  transition: all 0.3s ease;
}

.contact-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 30px 60px rgba(0, 0, 0, 0.2);
  border-color: rgba(255, 255, 255, 0.2);
}

.contact-card:hover::before {
  height: 6px;
  background: linear-gradient(90deg, #764ba2, #667eea);
}

.card-icon {
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2.5rem;
  margin-bottom: 25px;
  transition: all 0.3s ease;
  box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
}

.contact-card:hover .card-icon {
  transform: scale(1.1) rotate(5deg);
  box-shadow: 0 15px 40px rgba(102, 126, 234, 0.4);
}

.card-content h3 {
  font-size: 1.8rem;
  color: rgba(255, 255, 255, 0.95);
  margin-bottom: 15px;
  font-weight: 700;
}

.contact-details p {
  color: rgba(255, 255, 255, 0.8);
  font-size: 1.1rem;
  margin-bottom: 8px;
  line-height: 1.6;
  transition: all 0.3s ease;
}

.contact-details p:hover {
  color: rgba(255, 255, 255, 1);
  transform: translateX(5px);
}

.card-decoration {
  position: absolute;
  bottom: 20px;
  right: 20px;
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.1), rgba(118, 75, 162, 0.1));
  border-radius: 50%;
  opacity: 0.5;
  transition: all 0.3s ease;
}

.contact-card:hover .card-decoration {
  transform: scale(1.2);
  opacity: 0.8;
}

/* 附加信息区域 */
.additional-info {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: start;
}

/* 微信二维码区域 */
.qr-section {
  display: flex;
  justify-content: center;
}

.qr-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 24px;
  padding: 40px;
  text-align: center;
  transition: all 0.3s ease;
  max-width: 400px;
  width: 100%;
}

.qr-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.15);
  border-color: rgba(255, 255, 255, 0.2);
}

.qr-header {
  margin-bottom: 30px;
}

.qr-header h3 {
  font-size: 2rem;
  color: rgba(255, 255, 255, 0.95);
  margin-bottom: 10px;
  font-weight: 700;
}

.qr-header p {
  color: rgba(255, 255, 255, 0.7);
  font-size: 1.1rem;
}

.qr-image-container {
  position: relative;
  display: inline-block;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.2);
}

.qr-image {
  width: 200px;
  height: 200px;
  display: block;
  transition: transform 0.3s ease;
}

.qr-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.9), rgba(118, 75, 162, 0.9));
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.qr-image-container:hover .qr-overlay {
  opacity: 1;
}

.qr-image-container:hover .qr-image {
  transform: scale(1.1);
}

.qr-text {
  color: white;
  font-size: 1.2rem;
  font-weight: 600;
}

/* 地图位置区域 */
.location-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 24px;
  padding: 40px;
  transition: all 0.3s ease;
  height: 100%;
}

.location-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.15);
  border-color: rgba(255, 255, 255, 0.2);
}

.location-header {
  margin-bottom: 30px;
}

.location-header h3 {
  font-size: 2rem;
  color: rgba(255, 255, 255, 0.95);
  margin-bottom: 10px;
  font-weight: 700;
}

.location-header p {
  color: rgba(255, 255, 255, 0.7);
  font-size: 1.1rem;
}

.location-content {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.location-info h4 {
  font-size: 1.5rem;
  color: rgba(255, 255, 255, 0.95);
  margin-bottom: 15px;
  font-weight: 600;
}

.location-info .address {
  color: rgba(255, 255, 255, 0.8);
  font-size: 1.2rem;
  margin-bottom: 10px;
  line-height: 1.6;
}

.location-info .phone {
  color: rgba(255, 255, 255, 0.7);
  font-size: 1.1rem;
  line-height: 1.6;
}

.map-actions {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
}

.map-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: rgba(255, 255, 255, 0.9);
  padding: 12px 20px;
  border-radius: 12px;
  text-decoration: none;
  font-weight: 600;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
}

.map-btn:hover {
  background: rgba(255, 255, 255, 0.15);
  border-color: rgba(255, 255, 255, 0.3);
  transform: translateY(-2px);
  color: rgba(255, 255, 255, 1);
}

.btn-icon {
  font-size: 1.1rem;
}

/* 响应式设计 */
@media (max-width: 1200px) {
  .additional-info {
    grid-template-columns: 1fr;
    gap: 40px;
  }
}

@media (max-width: 768px) {
  .contact-section {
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
  
  .contact-content {
    gap: 60px;
  }
  
  .contact-info-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  .contact-card {
    padding: 30px 20px;
    margin: 0 10px;
  }
  
  .card-icon {
    width: 60px;
    height: 60px;
    font-size: 2rem;
  }
  
  .card-content h3 {
    font-size: 1.5rem;
  }
  
  .qr-card {
    padding: 30px 20px;
    margin: 0 10px;
  }
  
  .qr-image {
    width: 150px;
    height: 150px;
  }
  
  .location-card {
    padding: 30px 20px;
    margin: 0 10px;
  }
  
  .map-actions {
    flex-direction: column;
  }
  
  .map-btn {
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .title-main {
    font-size: 2rem;
  }
  
  .contact-card {
    padding: 25px 15px;
  }
  
  .card-icon {
    width: 50px;
    height: 50px;
    font-size: 1.8rem;
  }
  
  .qr-header h3,
  .location-header h3 {
    font-size: 1.5rem;
  }
  
  .qr-image {
    width: 120px;
    height: 120px;
  }
}
</style>