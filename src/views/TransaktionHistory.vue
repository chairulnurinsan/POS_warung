<template>
  <div class="container">
    <header>
      <h1>
        <i class="fas fa-history"></i>
        Riwayat Transaksi
      </h1>
      <div class="header-info">
        <div class="transaction-count">
          <i class="fas fa-receipt"></i>
          Total Transaksi: {{ transactions.length }}
        </div>
        <div class="total-revenue">
          <i class="fas fa-money-bill-wave"></i>
          Total Pendapatan: {{ formatCurrency(totalRevenue) }}
        </div>
      </div>
    </header>
    
    <!-- Filter Controls -->
    <div class="filter-controls">
      <div class="search-box">
        <i class="fas fa-search"></i>
        <input 
          type="text" 
          v-model="searchQuery" 
          placeholder="Cari ID transaksi..."
          @input="filterTransactions"
        >
      </div>
      <button class="btn btn-secondary" @click="loadTransactions">
        <i class="fas fa-sync-alt"></i>
        Refresh
      </button>
    </div>
    
    <div class="transaction-list">
      <div v-if="filteredTransactions.length === 0" class="empty-transaction">
        <i class="fas fa-receipt"></i>
        <p>Belum ada transaksi</p>
        <p v-if="searchQuery">Tidak ditemukan transaksi dengan ID "{{ searchQuery }}"</p>
        <p v-else>Lakukan pembelian di halaman Home untuk melihat riwayat transaksi</p>
      </div>
      
      <div v-else class="transaction-items">
        <div v-for="transaction in filteredTransactions" :key="transaction.id" class="transaction-card">
          <div class="transaction-header">
            <div class="transaction-id">
              <i class="fas fa-receipt"></i>
              <h3>{{ transaction.id }}</h3>
            </div>
            <span class="transaction-date">{{ formatDate(transaction.date) }}</span>
          </div>
          
          <div class="transaction-details">
            <div class="detail-row">
              <span><i class="fas fa-box"></i> Total Items:</span>
              <span>{{ transaction.totalItems || 0 }}</span>
            </div>
            <div class="detail-row">
              <span><i class="fas fa-money-bill"></i> Subtotal:</span>
              <span>{{ formatCurrency(transaction.subtotal || 0) }}</span>
            </div>
            <div class="detail-row">
              <span><i class="fas fa-percentage"></i> Pajak (10%):</span>
              <span>{{ formatCurrency(transaction.tax || 0) }}</span>
            </div>
            <div class="detail-row">
              <span><i class="fas fa-tag"></i> Diskon:</span>
              <span>{{ transaction.discount ? formatCurrency(transaction.discount) : 'Rp 0' }}</span>
            </div>
            <div class="detail-row total-row">
              <span><i class="fas fa-wallet"></i> Total Pembayaran:</span>
              <span class="total-amount">{{ formatCurrency(transaction.totalAmount) }}</span>
            </div>
          </div>
          
          <div class="transaction-items-list" v-if="transaction.items && transaction.items.length > 0">
            <div class="items-header">
              <i class="fas fa-list"></i>
              <span>Detail Items:</span>
            </div>
            <div v-for="item in transaction.items" :key="item.id" class="transaction-item">
              <span class="item-name">{{ item.name }}</span>
              <span class="item-qty">{{ item.quantity }} x {{ formatCurrency(item.price) }}</span>
              <span class="item-total">{{ formatCurrency(item.price * item.quantity) }}</span>
            </div>
          </div>
          
          <div class="transaction-footer">
            <span class="payment-method">
              <i class="fas fa-credit-card"></i>
              {{ transaction.paymentMethod || 'Tunai' }}
            </span>
            <button class="btn-small" @click="viewReceipt(transaction)">
              <i class="fas fa-print"></i>
              Cetak Nota
            </button>
          </div>
        </div>
      </div>
    </div>
    
    <div class="back-home">
      <router-link to="/" class="btn btn-primary">
        <i class="fas fa-arrow-left"></i>
        Kembali ke POS
      </router-link>
      <button class="btn btn-danger" @click="clearHistory" v-if="transactions.length > 0">
        <i class="fas fa-trash"></i>
        Hapus Semua Riwayat
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TransactionHistory',
  data() {
    return {
      transactions: [],
      filteredTransactions: [],
      searchQuery: '',
      totalRevenue: 0
    }
  },
  created() {
    this.loadTransactions();
  },
  mounted() {
    // Reload when aplikasi menambah transaksi baru dari halaman Home
    window.addEventListener('pos-transactions-updated', this.loadTransactions)
  },
  beforeUnmount() {
    window.removeEventListener('pos-transactions-updated', this.loadTransactions)
  },
  methods: {
    loadTransactions() {
      // Coba load dari localStorage dulu
      const savedTransactions = localStorage.getItem('pos-transactions');
      
      if (savedTransactions) {
        this.transactions = JSON.parse(savedTransactions);
      } else {
        // Fallback ke data dummy jika localStorage kosong
        this.transactions = [
          { 
            id: 'TRX-2023-00125', 
            date: new Date('2023-10-15').toISOString(), 
            totalItems: 5, 
            subtotal: 113636,
            tax: 11364,
            totalAmount: 125000,
            items: [
              { id: 1, name: 'Nasi Goreng', price: 25000, quantity: 2 },
              { id: 4, name: 'Es Teh Manis', price: 5000, quantity: 3 }
            ],
            paymentMethod: 'Tunai'
          },
          { 
            id: 'TRX-2023-00124', 
            date: new Date('2023-10-14').toISOString(), 
            totalItems: 3, 
            subtotal: 68182,
            tax: 6818,
            totalAmount: 75000,
            items: [
              { id: 3, name: 'Ayam Goreng', price: 18000, quantity: 1 },
              { id: 6, name: 'Kopi Hitam', price: 8000, quantity: 2 }
            ],
            paymentMethod: 'QRIS'
          },
          { 
            id: 'TRX-2023-00123', 
            date: new Date('2023-10-13').toISOString(), 
            totalItems: 2, 
            subtotal: 40909,
            tax: 4091,
            totalAmount: 45000,
            items: [
              { id: 2, name: 'Mie Goreng', price: 20000, quantity: 1 },
              { id: 7, name: 'Keripik Kentang', price: 10000, quantity: 1 }
            ],
            paymentMethod: 'Kartu Kredit'
          }
        ];
        // Simpan ke localStorage untuk pertama kali
        this.saveTransactions();
      }
      
      this.filterTransactions();
      this.calculateTotalRevenue();
    },
    
    saveTransactions() {
      localStorage.setItem('pos-transactions', JSON.stringify(this.transactions));
    },
    
    filterTransactions() {
      if (!this.searchQuery.trim()) {
        this.filteredTransactions = [...this.transactions].reverse(); // Tampilkan terbaru pertama
      } else {
        const query = this.searchQuery.toLowerCase();
        this.filteredTransactions = this.transactions
          .filter(tx => 
            tx.id.toLowerCase().includes(query) ||
            (tx.paymentMethod && tx.paymentMethod.toLowerCase().includes(query))
          )
          .reverse();
      }
    },
    
    calculateTotalRevenue() {
      this.totalRevenue = this.transactions.reduce((sum, tx) => sum + tx.totalAmount, 0);
    },
    
    formatCurrency(amount) {
      return 'Rp ' + amount.toLocaleString('id-ID');
    },
    
    formatDate(dateString) {
      const date = new Date(dateString);
      return date.toLocaleDateString('id-ID', {
        weekday: 'long',
        year: 'numeric',
        month: 'long',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      });
    },
    
    viewReceipt(transaction) {
      alert(`Cetak nota untuk transaksi: ${transaction.id}\nTotal: ${this.formatCurrency(transaction.totalAmount)}`);
      // Di sini bisa ditambahkan logika untuk mencetak nota
    },
    
    clearHistory() {
      if (confirm('Apakah Anda yakin ingin menghapus semua riwayat transaksi? Tindakan ini tidak dapat dibatalkan.')) {
        localStorage.removeItem('pos-transactions');
        this.transactions = [];
        this.filteredTransactions = [];
        this.totalRevenue = 0;
        this.searchQuery = '';
      }
    }
  }
}
</script>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

header {
  background: linear-gradient(135deg, #2c3e50, #4a6491);
  color: white;
  padding: 25px;
  border-radius: 15px;
  margin-bottom: 25px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

header h1 {
  display: flex;
  align-items: center;
  gap: 15px;
  font-size: 2rem;
  margin-bottom: 15px;
}

.header-info {
  display: flex;
  gap: 30px;
  flex-wrap: wrap;
}

.header-info > div {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 20px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  font-size: 0.95rem;
}

.filter-controls {
  display: flex;
  gap: 15px;
  margin-bottom: 25px;
  flex-wrap: wrap;
}

.search-box {
  flex: 1;
  position: relative;
  min-width: 300px;
}

.search-box i {
  position: absolute;
  left: 15px;
  top: 50%;
  transform: translateY(-50%);
  color: #6c757d;
}

.search-box input {
  width: 100%;
  padding: 12px 20px 12px 45px;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  font-size: 1rem;
}

.search-box input:focus {
  outline: none;
  border-color: #4CAF50;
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
  background: linear-gradient(135deg, #4CAF50, #45a049);
  color: white;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(76, 175, 80, 0.3);
}

.btn-secondary {
  background: #6c757d;
  color: white;
}

.btn-secondary:hover {
  background: #5a6268;
  transform: translateY(-2px);
}

.btn-danger {
  background: linear-gradient(135deg, #dc3545, #c82333);
  color: white;
}

.btn-danger:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(220, 53, 69, 0.3);
}

.transaction-list {
  background-color: white;
  border-radius: 15px;
  padding: 30px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.08);
  min-height: 500px;
  margin-bottom: 30px;
}

.empty-transaction {
  text-align: center;
  color: #6c757d;
  padding: 80px 20px;
}

.empty-transaction i {
  font-size: 5rem;
  margin-bottom: 25px;
  color: #dee2e6;
  opacity: 0.7;
}

.empty-transaction p:first-of-type {
  font-size: 1.3rem;
  font-weight: 600;
  margin-bottom: 10px;
  color: #495057;
}

.empty-transaction p:last-of-type {
  font-size: 1rem;
  color: #6c757d;
}

.transaction-card {
  background: white;
  border-radius: 12px;
  padding: 25px;
  margin-bottom: 20px;
  border-left: 5px solid #4CAF50;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
  transition: all 0.3s ease;
  border: 1px solid #e9ecef;
}

.transaction-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
}

.transaction-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 15px;
  border-bottom: 2px solid #f8f9fa;
  flex-wrap: wrap;
  gap: 15px;
}

.transaction-id {
  display: flex;
  align-items: center;
  gap: 12px;
}

.transaction-id i {
  color: #4CAF50;
  font-size: 1.2rem;
}

.transaction-header h3 {
  color: #2c3e50;
  font-size: 1.3rem;
  margin: 0;
}

.transaction-date {
  color: #6c757d;
  font-size: 0.95rem;
  background: #f8f9fa;
  padding: 6px 12px;
  border-radius: 20px;
}

.transaction-details {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 20px;
}

.detail-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px dashed #e9ecef;
}

.detail-row i {
  color: #6c757d;
  margin-right: 8px;
  width: 16px;
}

.detail-row.total-row {
  border-bottom: none;
  padding-top: 15px;
  border-top: 2px solid #f8f9fa;
  font-size: 1.1rem;
}

.total-amount {
  color: #4CAF50;
  font-weight: 800;
  font-size: 1.4rem;
}

.transaction-items-list {
  background: #f8f9fa;
  border-radius: 10px;
  padding: 20px;
  margin: 20px 0;
}

.items-header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 15px;
  color: #495057;
  font-weight: 600;
}

.items-header i {
  color: #6c757d;
}

.transaction-item {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 15px;
  padding: 10px;
  border-bottom: 1px solid #e9ecef;
}

.transaction-item:last-child {
  border-bottom: none;
}

.item-name {
  color: #2c3e50;
  font-weight: 500;
}

.item-qty {
  color: #6c757d;
  text-align: center;
}

.item-total {
  color: #4CAF50;
  font-weight: 600;
  text-align: right;
}

.transaction-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 15px;
  border-top: 2px solid #f8f9fa;
  flex-wrap: wrap;
  gap: 15px;
}

.payment-method {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #6c757d;
  font-weight: 500;
}

.payment-method i {
  color: #4CAF50;
}

.btn-small {
  padding: 8px 16px;
  background: #6c757d;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 0.9rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.3s;
}

.btn-small:hover {
  background: #5a6268;
  transform: translateY(-2px);
}

.back-home {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-top: 30px;
  flex-wrap: wrap;
}

@media (max-width: 768px) {
  .header-info {
    flex-direction: column;
    gap: 15px;
  }
  
  .filter-controls {
    flex-direction: column;
  }
  
  .search-box {
    min-width: 100%;
  }
  
  .transaction-header {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .transaction-item {
    grid-template-columns: 1fr;
    gap: 5px;
  }
  
  .item-qty, .item-total {
    text-align: left;
  }
  
  .back-home {
    flex-direction: column;
    align-items: stretch;
  }
  
  .btn {
    width: 100%;
  }
}
</style>