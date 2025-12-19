<template>
  <header class="pos-header">
    <div class="header-content">
      <div class="logo-section">
        <div class="logo">
          <i class="fas fa-cash-register"></i>
        </div>
        <div class="title">
          <h1>POS Modern</h1>
          <p>Sistem Kasir Digital</p>
        </div>
      </div>
      
      <div class="transaction-info">
        <div class="info-card">
          <i class="fas fa-receipt"></i>
          <div class="info-details">
            <span class="info-label">ID Transaksi</span>
            <span class="info-value">{{ transactionId }}</span>
          </div>
        </div>
        <div class="info-card">
          <i class="fas fa-calendar-alt"></i>
          <div class="info-details">
            <span class="info-label">Tanggal</span>
            <span class="info-value">{{ currentDate }}</span>
          </div>
        </div>
        <div class="info-card cashier-card" @click="$emit('edit-cashier')" role="button" tabindex="0" title="Klik untuk mengganti nama kasir">
          <i class="fas fa-user-tie"></i>
          <div class="info-details">
            <span class="info-label">Kasir</span>
            <span class="info-value">{{ cashierName || 'Admin' }}</span>
          </div>
        </div>
      </div>
    </div>
  </header>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'Header',
  props: {
    transactionId: {
      type: String,
      required: true
    }
  },
  setup() {
    const currentDate = computed(() => {
      const now = new Date()
      return now.toLocaleDateString('id-ID', {
        weekday: 'long',
        year: 'numeric',
        month: 'long',
        day: 'numeric'
      })
    })
    
    return {
      currentDate
    }
  }
}
</script>

<style scoped>
.pos-header {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  padding: 25px;
  margin-bottom: 20px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  animation: fadeIn 0.5s ease;
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
}

.logo-section {
  display: flex;
  align-items: center;
  gap: 20px;
}

.logo {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #667eea, #764ba2);
  border-radius: 15px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo i {
  font-size: 2rem;
  color: white;
}

.title h1 {
  font-size: 1.8rem;
  color: #2c3e50;
  margin-bottom: 5px;
  background: linear-gradient(135deg, #667eea, #764ba2);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.title p {
  color: #7f8c8d;
  font-size: 0.9rem;
}

.transaction-info {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
}

.info-card {
  background: #f8f9fa;
  border-radius: 12px;
  padding: 15px 20px;
  display: flex;
  align-items: center;
  gap: 12px;
  min-width: 180px;
  transition: all 0.3s ease;
}

.info-card:hover {
  background: white;
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.info-card i {
  font-size: 1.5rem;
  color: #667eea;
}

.info-details {
  display: flex;
  flex-direction: column;
}

.info-label {
  font-size: 0.8rem;
  color: #7f8c8d;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.info-value {
  font-size: 1rem;
  font-weight: 700;
  color: #2c3e50;
}

@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    text-align: center;
  }
  
  .logo-section {
    flex-direction: column;
    text-align: center;
  }
  
  .transaction-info {
    justify-content: center;
  }
  
  .info-card {
    min-width: 150px;
  }
}
</style>