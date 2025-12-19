<template>
  <div class="container">
    <Header :transaction-id="transactionId" :cashier-name="cashierName" @edit-cashier="editCashier" />
    
    <div class="pos-container">
      <ProductList 
        :products="filteredProducts" 
        @add-to-cart="addToCart"
        @category-changed="onCategoryChange"
      >
        <template #after-title>
          <div class="product-controls">
            <input v-model="searchQuery" type="text" placeholder="Cari produk atau kategori..." class="product-search" />
            <button v-if="searchQuery" class="btn btn-secondary clear-search" @click="searchQuery = ''" title="Hapus pencarian">✕</button>
          </div>
        </template>
      </ProductList>
      
      <ShoppingCart 
        :cart="cart"
        :subtotal="subtotal"
        :tax="tax"
        :total="total"
        @update-quantity="updateQuantity"
        @remove-item="removeFromCart"
        @clear-cart="clearCart"
        @checkout="checkout"
      />
    </div>
    
    <Footer />
    
    <!-- Notification -->
    <div v-if="notification.show" class="notification">
      {{ notification.message }}
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import Header from '@/components/Header.vue'
import ProductList from '@/components/ProdukList.vue'
import ShoppingCart from '@/components/ShopppingCart.vue'
import Footer from '@/components/Footer.vue'


export default {
  name: 'Home',
  components: {
    Header,
    ProductList,
    ShoppingCart,
    Footer
  },
  setup() {
    // Data produk
    const products = ref([
      { id: 1, name: "Nasi Goreng", price: 25000, category: "food", icon: "fa-utensils" },
      { id: 2, name: "Mie Goreng", price: 20000, category: "food", icon: "fa-utensils" },
      { id: 3, name: "Ayam Goreng", price: 18000, category: "food", icon: "fa-drumstick-bite" },
      { id: 4, name: "Es Teh Manis", price: 5000, category: "drink", icon: "fa-glass-whiskey" },
      { id: 5, name: "Jus Jeruk", price: 12000, category: "drink", icon: "fa-wine-glass-alt" },
      { id: 6, name: "Kopi Hitam", price: 8000, category: "drink", icon: "fa-coffee" },
      { id: 7, name: "Keripik Kentang", price: 10000, category: "snack", icon: "fa-cookie" },
      { id: 8, name: "Coklat Batang", price: 15000, category: "snack", icon: "fa-candy-cane" },
      { id: 9, name: "Permen Karet", price: 3000, category: "snack", icon: "fa-gift" },
      { id: 10, name: "Air Mineral", price: 5000, category: "drink", icon: "fa-wine-bottle" },
      { id: 11, name: "Sate Ayam", price: 30000, category: "food", icon: "fa-utensil-spoon" },
      { id: 12, name: "Roti Bakar", price: 12000, category: "snack", icon: "fa-bread-slice" }
    ])

    // Pencarian produk
    const searchQuery = ref('')

    const filteredProducts = computed(() => {
      const q = searchQuery.value.trim().toLowerCase()
      if (!q) return products.value
      return products.value.filter(p => p.name.toLowerCase().includes(q) || (p.category && p.category.toLowerCase().includes(q)))
    })
    
    // Data keranjang
    const cart = ref([])
    
    // Nama kasir (bisa digunakan sebagai ID transaksi)
    const cashierName = ref('Admin')

    // ID Transaksi
    const transactionId = ref('')
    
    // Notifikasi
    const notification = ref({
      show: false,
      message: ''
    })
    
    // Hitung subtotal, pajak, dan total
    const subtotal = computed(() => {
      return cart.value.reduce((sum, item) => sum + (item.price * item.quantity), 0)
    })
    
    const tax = computed(() => {
      return subtotal.value * 0.1
    })
    
    const total = computed(() => {
      return subtotal.value + tax.value
    })
    
    // Format mata uang Rupiah
    const formatCurrency = (amount) => {
      return 'Rp ' + amount.toLocaleString('id-ID')
    }
    
    // Generate ID transaksi acak (fallback jika tidak pakai nama kasir)
    const generateTransactionId = () => {
      const prefix = 'TRX'
      const date = new Date()
      const year = date.getFullYear()
      const month = String(date.getMonth() + 1).padStart(2, '0')
      const day = String(date.getDate()).padStart(2, '0')
      const randomNum = Math.floor(Math.random() * 1000)
      return `${prefix}-${year}${month}${day}-${String(randomNum).padStart(3, '0')}`
    }
    
    // Tambah produk ke keranjang
    const addToCart = (productId) => {
      const product = products.value.find(p => p.id === productId)
      if (!product) return
      
      // Cek apakah produk sudah ada di keranjang
      const existingItem = cart.value.find(item => item.id === productId)
      
      if (existingItem) {
        existingItem.quantity += 1
      } else {
        cart.value.push({
          id: product.id,
          name: product.name,
          price: product.price,
          quantity: 1,
          icon: product.icon
        })
      }
      
      showNotification(`${product.name} ditambahkan ke keranjang`)
    }
    
    // Hapus item dari keranjang
    const removeFromCart = (productId) => {
      cart.value = cart.value.filter(item => item.id !== productId)
      showNotification("Produk dihapus dari keranjang")
    }
    
    // Update kuantitas item di keranjang
    const updateQuantity = (productId, newQuantity) => {
      if (newQuantity < 1) {
        removeFromCart(productId)
        return
      }
      
      const item = cart.value.find(item => item.id === productId)
      if (item) {
        item.quantity = newQuantity
        showNotification(`Jumlah ${item.name} diperbarui`)
      }
    }
    
    // Tampilkan notifikasi
    const showNotification = (message) => {
      notification.value = {
        show: true,
        message
      }
      
      // Sembunyikan notifikasi setelah 3 detik
      setTimeout(() => {
        notification.value.show = false
      }, 3000)
    }
    
    // Kosongkan keranjang
    const clearCart = () => {
      if (cart.value.length === 0) {
        showNotification("Keranjang sudah kosong.")
        return
      }
      
      if (confirm("Apakah Anda yakin ingin mengosongkan keranjang?")) {
        cart.value = []
        showNotification("Keranjang berhasil dikosongkan.")
      }
    }
    
    // Simpan transaksi ke localStorage
    const saveTransaction = (transaction) => {
      try {
        const saved = localStorage.getItem('pos-transactions')
        const transactions = saved ? JSON.parse(saved) : []
        transactions.push(transaction)
        localStorage.setItem('pos-transactions', JSON.stringify(transactions))
        // Beri tahu komponen lain bahwa transaksi diperbarui
        window.dispatchEvent(new Event('pos-transactions-updated'))
      } catch (e) {
        console.error('Gagal menyimpan transaksi ke localStorage', e)
      }
    }

    // Proses checkout
    const checkout = () => {
      if (cart.value.length === 0) {
        showNotification("Keranjang kosong. Tambahkan produk terlebih dahulu.")
        return
      }
      
      const totalAmount = total.value
      
      // Prepare transaction object
      const transaction = {
        id: transactionId.value || generateTransactionId(),
        date: new Date().toISOString(),
        totalItems: cart.value.reduce((s, i) => s + i.quantity, 0),
        subtotal: subtotal.value,
        tax: tax.value,
        totalAmount: total.value,
        items: cart.value.map(i => ({ ...i })),
        paymentMethod: 'Tunai'
      }
      
      // Simulasi proses pembayaran
      setTimeout(() => {
        // Simulate success
        alert(`Pembayaran berhasil!\n\nID Transaksi: ${transaction.id}\nTotal: ${formatCurrency(totalAmount)}\n\nTerima kasih telah berbelanja!`)
        
        // Simpan transaksi ke localStorage
        saveTransaction(transaction)
        showNotification("Transaksi berhasil disimpan ke riwayat.")
        
        // Reset keranjang
        cart.value = []
        
        // Generate ID transaksi baru
        transactionId.value = generateTransactionId()
      }, 500)
    }
    
    // Event handler untuk perubahan kategori
    const onCategoryChange = (category) => {
      console.log(`Kategori berubah menjadi: ${category}`)
    }

    // Edit nama kasir (dipanggil saat Header meminta edit)
    const editCashier = () => {
      const name = prompt('Masukkan nama kasir (kosong = gunakan ID acak):', cashierName.value)
      if (name === null) return // user canceled

      const trimmed = name.trim()
      if (trimmed) {
        cashierName.value = trimmed
        transactionId.value = trimmed
        showNotification(`Nama kasir diatur: ${trimmed}`)
      } else {
        // kosongkan => gunakan ID acak
        cashierName.value = ''
        transactionId.value = generateTransactionId()
        showNotification('Kembali menggunakan ID acak')
      }
    }
    
    // Inisialisasi
    onMounted(() => {
      // default: gunakan nama kasir sebagai ID transaksi
      transactionId.value = cashierName.value || generateTransactionId()
      
      // Tampilkan notifikasi sambutan
      setTimeout(() => {
        showNotification("Selamat datang di POS Sederhana! Klik produk untuk menambahkannya ke keranjang.")
      }, 1000)
    })
    
    return {
      products,
      filteredProducts,
      searchQuery,
      cart,
      cashierName,
      transactionId,
      notification,
      subtotal,
      tax,
      total,
      addToCart,
      removeFromCart,
      updateQuantity,
      clearCart,
      checkout,
      onCategoryChange,
      editCashier
    }
  }
}
</script>

<style scoped>
.pos-container {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 25px;
}

.product-controls {
  display: flex;
  gap: 8px;
  align-items: center;
  margin-bottom: 12px;
}

.product-search {
  flex: 1;
  padding: 10px 12px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  font-size: 1rem;
}

.clear-search {
  background: transparent;
  border: 1px solid #e0e0e0;
  padding: 8px 10px;
  border-radius: 8px;
  cursor: pointer;
}

@media (max-width: 1100px) {
  .pos-container {
    grid-template-columns: 1fr;
  }
  .product-controls {
    margin-bottom: 18px;
  }
}
</style>