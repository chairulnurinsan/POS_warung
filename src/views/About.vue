<template>
  <div class="container">
    <header>
      <h1>
        <i class="fas fa-info-circle"></i>
        Tentang Aplikasi POS
      </h1>
    </header>
    
    <div class="about-content">
      <div class="about-card">
        <h2><i class="fas fa-cash-register"></i> Sistem POS Sederhana</h2>
        <p>Aplikasi Point of Sale (POS) ini dibangun menggunakan Vue.js dan Vue Router untuk menyediakan sistem kasir yang sederhana dan efisien.</p>
        
        <div class="features">
          <h3><i class="fas fa-star"></i> Fitur Utama:</h3>
          <ul>
            <li><i class="fas fa-check-circle"></i> Manajemen produk dengan kategori</li>
            <li><i class="fas fa-check-circle"></i> Sistem keranjang belanja</li>
            <li><i class="fas fa-check-circle"></i> Perhitungan otomatis subtotal, pajak, dan total</li>
            <li><i class="fas fa-check-circle"></i> Riwayat transaksi</li>
            <li><i class="fas fa-check-circle"></i> Responsive design</li>
          </ul>
        </div>
        
        <!-- <div class="tech-stack">
          <h3><i class="fas fa-code"></i> Teknologi yang digunakan:</h3>
          <div class="tech-icons">
            <span class="tech-icon vue">Vue.js</span>
            <span class="tech-icon router">Vue Router</span>
            <span class="tech-icon fontawesome">Font Awesome</span>
            <span class="tech-icon css">CSS3</span>
          </div>
        </div> -->
      </div>
    </div>
    
    <div class="back-home">
      <router-link to="/" class="btn btn-primary">
        <i class="fas fa-arrow-left"></i>
        Kembali ke POS
      </router-link>
    </div>
  </div>
</template>

<script>
export default {
  name: 'About'
}
</script>

<style scoped>
header {
  background: linear-gradient(135deg, #2c3e50, #4a6491);
  color: white;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 20px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

header h1 {
  display: flex;
  align-items: center;
  gap: 15px;
  font-size: 1.8rem;
}

.about-content {
  background-color: white;
  border-radius: 10px;
  padding: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.about-card h2 {
  color: #2c3e50;
  margin-bottom: 15px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.about-card p {
  color: #555;
  line-height: 1.6;
  margin-bottom: 25px;
}

.features {
  margin: 25px 0;
}

.features h3 {
  color: #4CAF50;
  margin-bottom: 15px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.features ul {
  list-style: none;
  padding-left: 0;
}

.features li {
  padding: 8px 0;
  display: flex;
  align-items: center;
  gap: 10px;
  color: #555;
}

.features li i {
  color: #4CAF50;
}

.tech-stack {
  margin-top: 30px;
}

.tech-stack h3 {
  color: #2c3e50;
  margin-bottom: 15px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.tech-icons {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
}

.tech-icon {
  padding: 10px 20px;
  border-radius: 20px;
  font-weight: 600;
  color: white;
}

.tech-icon.vue {
  background-color: #42b883;
}

.tech-icon.router {
  background-color: #4fc08d;
}

.tech-icon.fontawesome {
  background-color: #339af0;
}

.tech-icon.css {
  background-color: #2965f1;
}

.back-home {
  margin-top: 30px;
  text-align: center;
}

.btn {
  padding: 12px 25px;
  border: none;
  border-radius: 8px;
  font-weight: 700;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  text-decoration: none;
}

.btn-primary {
  background-color: #4CAF50;
  color: white;
}

.btn-primary:hover {
  background-color: #45a049;
}
</style>