<template>
  <section class="cart-section">
    <h2 class="section-title">
      <i class="fas fa-shopping-cart"></i>
      Keranjang Belanja
    </h2>
    
    <div class="cart-items">
      <div v-if="cart.length === 0" class="empty-cart-message">
        <i class="fas fa-shopping-cart"></i>
        <p>Keranjang belanja masih kosong</p>
        <p>Tambahkan produk dari daftar di samping</p>
      </div>
      <div v-else>
        <div v-for="item in cart" :key="item.id" class="cart-item">
          <div class="cart-item-info">
            <div class="cart-item-name">{{ item.name }}</div>
            <div class="cart-item-price">{{ formatCurrency(item.price) }}</div>
          </div>
          <div class="cart-item-controls">
            <button class="quantity-btn minus-btn" @click="$emit('update-quantity', item.id, item.quantity - 1)">-</button>
            <span class="item-quantity">{{ item.quantity }}</span>
            <button class="quantity-btn plus-btn" @click="$emit('update-quantity', item.id, item.quantity + 1)">+</button>
            <button class="remove-item-btn" @click="confirmRemove(item)" :title="`Hapus ${item.name}`" aria-label="Hapus item">
              <i class="fas fa-trash-alt"></i>
            </button>
          </div>
        </div>
      </div>
    </div>
    
    <div class="cart-summary">
      <div class="summary-row">
        <span>Subtotal</span>
        <span>{{ formatCurrency(subtotal) }}</span>
      </div>
      <div class="summary-row">
        <span>Pajak (10%)</span>
        <span>{{ formatCurrency(tax) }}</span>
      </div>
      <div class="summary-row total">
        <span>Total</span>
        <span>{{ formatCurrency(total) }}</span>
      </div>
      
      <div class="action-buttons">
        <button class="btn btn-secondary" @click="$emit('clear-cart')">
          <i class="fas fa-trash-alt"></i>
          Kosongkan
        </button>
        <button class="btn btn-primary" @click="$emit('checkout')">
          <i class="fas fa-receipt"></i>
          Proses Pembayaran
        </button>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ShoppingCart',
  props: {
    cart: {
      type: Array,
      required: true
    },
    subtotal: {
      type: Number,
      required: true
    },
    tax: {
      type: Number,
      required: true
    },
    total: {
      type: Number,
      required: true
    }
  },
  methods: {
    formatCurrency(amount) {
      return 'Rp ' + amount.toLocaleString('id-ID');
    }
  }
}
</script>

<style scoped>
.cart-section {
  background-color: white;
  border-radius: 10px;
  padding: 25px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  display: flex;
  flex-direction: column;
}

.section-title {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
  padding-bottom: 15px;
  border-bottom: 2px solid #f0f0f0;
  color: #2c3e50;
}

.section-title i {
  color: #4CAF50;
}

.cart-items {
  flex: 1;
  overflow-y: auto;
  margin-bottom: 20px;
  max-height: 350px;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 0;
  border-bottom: 1px solid #e9ecef;
}

.cart-item-info {
  display: flex;
  flex-direction: column;
  gap: 5px;
  flex: 1;
}

.cart-item-name {
  font-weight: 600;
}

.cart-item-price {
  color: #4CAF50;
  font-weight: 600;
}

.cart-item-controls {
  display: flex;
  align-items: center;
  gap: 10px;
}

.quantity-btn {
  width: 30px;
  height: 30px;
  border: none;
  background-color: #f0f0f0;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
}

.quantity-btn:hover {
  background-color: #e0e0e0;
}

.item-quantity {
  font-weight: 600;
  min-width: 30px;
  text-align: center;
}

.remove-item-btn {
  background-color: #ff6b6b;
  color: white;
  border: none;
  border-radius: 5px;
  padding: 5px 10px;
  cursor: pointer;
  font-size: 0.9rem;
}

.cart-summary {
  background-color: #f8f9fa;
  border-radius: 8px;
  padding: 20px;
  margin-top: auto;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
}

.summary-row.total {
  font-size: 1.3rem;
  font-weight: 700;
  color: #2c3e50;
  border-top: 2px solid #dee2e6;
  padding-top: 15px;
  margin-top: 15px;
}

.action-buttons {
  display: flex;
  gap: 15px;
  margin-top: 20px;
}

.btn {
  flex: 1;
  padding: 15px;
  border: none;
  border-radius: 8px;
  font-weight: 700;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.btn-primary {
  background-color: #4CAF50;
  color: white;
}

.btn-primary:hover {
  background-color: #45a049;
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
}

.btn-secondary:hover {
  background-color: #5a6268;
}

.empty-cart-message {
  text-align: center;
  color: #6c757d;
  padding: 40px 0;
}

.empty-cart-message i {
  font-size: 3rem;
  margin-bottom: 15px;
  color: #dee2e6;
}
</style>