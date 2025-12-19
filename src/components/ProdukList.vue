<template>
  <section class="products-section">
    <h2 class="section-title">
      <i class="fas fa-boxes"></i>
      Daftar Produk
    </h2>
    <!-- Slot untuk menyisipkan elemen di bawah judul, mis. kotak pencarian -->
    <slot name="after-title"></slot> 
    
    <div class="category-filter">
      <button 
        v-for="category in categories" 
        :key="category.key"
        class="category-btn" 
        :class="{ active: selectedCategory === category.key }"
        @click="selectCategory(category.key)"
      >
        {{ category.name }}
      </button>
    </div>
    
    <div class="products-grid">
      <div 
        v-for="product in filteredProducts" 
        :key="product.id"
        class="product-card"
        @click="$emit('add-to-cart', product.id)"
      >
        <div class="product-image">
          <i :class="`fas ${product.icon}`"></i>
        </div>
        <div class="product-name">{{ product.name }}</div>
        <div class="product-price">{{ formatCurrency(product.price) }}</div>
        <button class="add-to-cart-btn" @click.stop="$emit('add-to-cart', product.id)">
          <i class="fas fa-cart-plus"></i> Tambah
        </button>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ProductList',
  props: {
    products: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      categories: [
        { key: 'all', name: 'Semua' },
        { key: 'food', name: 'Makanan' },
        { key: 'drink', name: 'Minuman' },
        { key: 'snack', name: 'Snack' },
        { key: 'other', name: 'Lainnya' }
      ],
      selectedCategory: 'all'
    }
  },
  computed: {
    filteredProducts() {
      if (this.selectedCategory === 'all') {
        return this.products;
      }
      return this.products.filter(product => product.category === this.selectedCategory);
    }
  },
  methods: {
    formatCurrency(amount) {
      return 'Rp ' + amount.toLocaleString('id-ID');
    },
    selectCategory(category) {
      this.selectedCategory = category;
      this.$emit('category-changed', category);
    }
  }
}
</script>

<style scoped>
.products-section {
  background-color: white;
  border-radius: 10px;
  padding: 25px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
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

.category-filter {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 20px;
}

.category-btn {
  padding: 8px 15px;
  border: none;
  background-color: #e9ecef;
  border-radius: 20px;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.3s;
}

.category-btn:hover {
  background-color: #dee2e6;
}

.category-btn.active {
  background-color: #4CAF50;
  color: white;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 20px;
  max-height: 500px;
  overflow-y: auto;
  padding-right: 10px;
}

.product-card {
  background-color: #f8f9fa;
  border-radius: 8px;
  padding: 15px;
  cursor: pointer;
  transition: all 0.3s;
  border: 1px solid #e9ecef;
  display: flex;
  flex-direction: column;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  border-color: #4CAF50;
}

.product-image {
  height: 100px;
  background-color: #e9ecef;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 10px;
  color: #6c757d;
  font-size: 40px;
}

.product-name {
  font-weight: 600;
  margin-bottom: 5px;
}

.product-price {
  color: #4CAF50;
  font-weight: 700;
  font-size: 1.1rem;
  margin-bottom: 10px;
}

.add-to-cart-btn {
  margin-top: auto;
  padding: 8px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-weight: 600;
  transition: background-color 0.3s;
}

.add-to-cart-btn:hover {
  background-color: #45a049;
}
</style>