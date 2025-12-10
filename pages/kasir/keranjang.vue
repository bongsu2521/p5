<template>
  <div class="kasir-app">
    <!-- Header -->
    <header class="app-header">
      <div class="header-left">
        <img src="/logo.png" alt="Logo SMK" class="logo-img" />
        <div class="header-text">
          <div class="line1">Kasir SMK</div>
          <div class="line2">Negeri 71</div>
        </div>
      </div>

      <div class="header-right" @click="toggleDropdown" ref="userDropdown">
        <!-- Ikon Keranjang -->
        <router-link to="/kasir/keranjang" class="cart-icon">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="#1677ff" stroke-width="2">
            <circle cx="9" cy="21" r="1"></circle>
            <circle cx="20" cy="21" r="1"></circle>
            <path d="M1 1h4l2.68 12.39A2 2 0 0 0 9.62 15h9.76a2 2 0 0 0 1.94-1.61L23 6H6"></path>
          </svg>
        </router-link>

        <!-- Foto Profil + Dropdown -->
        <div class="user-info">
          <span>{{ userName }}</span>
          <img
            :src="userAvatar"
            alt="Profile"
            class="avatar"
            @error="fallbackAvatar"
          />
          <div v-if="showDropdown" class="dropdown-menu">
            <button @click="goToProfile">Profil</button>
            <button @click="logout">Logout</button>
          </div>
        </div>
      </div>
    </header>

    <!-- Layout Utama -->
    <div class="app-layout">
      <!-- Sidebar -->
      <aside class="sidebar">
        <nav>
          <router-link to="/kasir" exact class="menu-item">
            <svg xmlns="http://www.w3.org/2000/svg" class="menu-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path d="M5 8h14V6H5v2z"/>
              <path d="M5 8v10c0 1.1.9 2 2 2h10c1.1 0 2-.9 2-2V8H5z"/>
            </svg>
            <span>Kategori</span>
          </router-link>

          <router-link to="/kasir/produk" exact class="menu-item">
            <svg xmlns="http://www.w3.org/2000/svg" class="menu-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path d="M9 17H5c-1.1 0-2-.9-2-2V9c0-1.1.9-2 2-2h4m14 12v-2M9 17v-2m14 2H9M9 7h14v2H9V7z"/>
            </svg>
            <span>Produk</span>
          </router-link>

          <router-link to="/kasir/transaksi" class="menu-item">
            <svg xmlns="http://www.w3.org/2000/svg" class="menu-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <rect x="2" y="5" width="20" height="14" rx="2" ry="2"/>
              <path d="M6 10h12v4H6z"/>
            </svg>
            <span>Transaksi</span>
          </router-link>

          <router-link to="/kasir/laporan" class="menu-item">
            <svg xmlns="http://www.w3.org/2000/svg" class="menu-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9M9 9a2 2 0 00-2-2H5a2 2 0 00-2 2v6h8z"/>
              <path d="M15 19h2a2 2 0 002-2v-6a2 2 0 00-2-2h-2M15 9h2M15 9a2 2 0 00-2-2H9a2 2 0 00-2 2v6h8z"/>
            </svg>
            <span>Laporan</span>
          </router-link>
        </nav>
      </aside>

      <!-- Konten -->
      <main class="main-content">
        <div class="flex justify-between items-center mb-6">
          <h2>Keranjang</h2>
          <div class="flex gap-2">
            <button @click="clearCart" class="btn btn-secondary">Bersihkan Keranjang</button>
            <button @click="goToTransaksi" class="btn btn-primary">Lihat Invoice</button>
          </div>
        </div>

        <!-- Daftar Produk di Keranjang -->
        <div class="cart-items">
          <div v-for="(item, index) in cartItems" :key="item.id || index" class="cart-item">
            <div class="item-checkbox">
              <input
                type="checkbox"
                :id="'item-' + index"
                v-model="selectedItems"
                :value="item"
              />
            </div>
            <div class="item-image">
              <img :src="resolveImageUrl(item.gambar)" alt="Gambar Produk" />
            </div>
            <div class="item-details">
              <h3 class="item-name">{{ item.nama_produk }}</h3>
              <p class="item-price">{{ formatRupiah(item.harga_jual) }}</p>
            </div>
            <div class="item-quantity">
              <button @click="decreaseQuantity(index)" class="qty-btn">-</button>
              <span class="qty-value">{{ item.quantity }}</span>
              <button @click="increaseQuantity(index)" class="qty-btn">+</button>
            </div>
            <div class="item-total">
              {{ formatRupiah(item.total) }}
            </div>
            <button @click="removeItem(index)" class="item-remove">
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" class="w-4 h-4">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
              </svg>
            </button>
          </div>
        </div>

        <!-- Ringkasan Total + Tombol Konfirmasi -->
        <div class="cart-summary">
          <div class="summary-row">
            <span>Total Item:</span>
            <span>{{ totalSelectedItems }}</span>
          </div>
          <div class="summary-row">
            <span>Total Harga:</span>
            <span>{{ formatRupiah(totalPriceSelected) }}</span>
          </div>

          <div class="flex justify-end mt-4">
            <button
              @click="confirmCheckout"
              :disabled="selectedItems.length === 0"
              class="btn btn-confirm"
              :class="{ 'opacity-50 cursor-not-allowed': selectedItems.length === 0 }"
            >
              Konfirmasi
            </button>
          </div>
        </div>
      </main>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'

// Barcode scanner buffer
let barcodeBuffer = ''
let barcodeTimer = null

const router = useRouter()

// Data
const cartItems = ref([])
const allProducts = ref([])
const selectedItems = ref([])

// User
const userName = ref('Kasir')
const userAvatar = ref('/logo.png')

// Dropdown
const showDropdown = ref(false)
const userDropdown = ref(null)

// === UTILS ===
function resolveImageUrl(path) {
  if (!path) return '/placeholder.jpg'
  if (path.startsWith('http')) return path
  return `http://localhost:8000/storage/${path}` // ✅ DIPERBAIKI: pakai backtick
}

function formatRupiah(angka) {
  if (angka == null) angka = 0
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0
  }).format(angka)
}

// === BARCODE SCAN ===
function handleBarcodeInput(e) {
  if (['INPUT', 'TEXTAREA', 'SELECT'].includes(e.target.tagName)) return

  const key = e.key

  if (key === 'Enter' && barcodeBuffer.trim()) {
    const scannedCode = barcodeBuffer.trim()

    // Coba ambil dari localStorage dulu
    let productList = JSON.parse(localStorage.getItem('allProducts') || '[]')
    if (productList.length === 0) {
      productList = allProducts.value || []
    }

    const product = productList.find(p => 
      p.barcode != null && 
      p.barcode !== '' && 
      p.barcode.toString().trim() === scannedCode
    )

    if (product) {
      const success = addToCart(product, product.stok)
      if (success) {
        alert(`${product.nama_produk} berhasil ditambahkan ke keranjang!`)
      }
    } else {
      alert('Produk tidak ditemukan! Pastikan barcode sudah terdaftar.')
    }

    barcodeBuffer = ''
    if (barcodeTimer) clearTimeout(barcodeTimer)
    return
  }

  if (key.length === 1) {
    barcodeBuffer += key
    if (barcodeTimer) clearTimeout(barcodeTimer)
    barcodeTimer = setTimeout(() => {
      barcodeBuffer = ''
    }, 300)
  }
}

function addToCart(product, stokSaatIni) {
  if (stokSaatIni <= 0) {
    alert('Stok produk habis! Tidak bisa menambahkan ke keranjang.')
    return false
  }

  let cart = JSON.parse(localStorage.getItem('cart') || '[]')
  const existing = cart.find(item => item.id === product.id)

  if (existing) {
    if (existing.quantity >= stokSaatIni) {
      alert('Stok tidak mencukupi untuk menambahkan lagi.')
      return false
    }
    existing.quantity += 1
    existing.total = existing.quantity * existing.harga_jual
  } else {
    cart.push({
      id: product.id,
      nama_produk: product.nama_produk,
      harga_jual: product.harga_jual,
      modal: product.modal,
      gambar: product.gambar,
      quantity: 1,
      total: product.harga_jual,
      stok_total: stokSaatIni
    })
  }

  localStorage.setItem('cart', JSON.stringify(cart))
  loadCartFromStorage()
  return true
}

// === PROFIL ===
function loadUserProfile() {
  const name = localStorage.getItem('user_name') || 'Kasir'
  const avatarPath = localStorage.getItem('user_avatar')
  userName.value = name
  userAvatar.value = avatarPath
    ? resolveImageUrl(avatarPath)
    : '/login.png'
}

function fallbackAvatar() {
  userAvatar.value = '/logo.png'
}

// === DROPDOWN ===
function toggleDropdown() {
  showDropdown.value = !showDropdown.value
}

function clickOutside(e) {
  if (showDropdown.value && userDropdown.value && !userDropdown.value.contains(e.target)) {
    showDropdown.value = false
  }
}

function goToProfile() {
  showDropdown.value = false
  router.push('/kasir/profile')
}

function logout() {
  showDropdown.value = false
  localStorage.removeItem('token')
  localStorage.removeItem('user_id')
  localStorage.removeItem('user_role')
  localStorage.removeItem('user_name')
  localStorage.removeItem('user_avatar')
  router.push('/')
}

// === PRODUK & KERANJANG ===
async function loadProductsFromApi() {
  try {
    const res = await fetch('http://localhost:8000/api/produk')
    if (!res.ok) throw new Error('Gagal mengambil data produk')
    const data = await res.json()
    allProducts.value = data.data || []
    localStorage.setItem('allProducts', JSON.stringify(allProducts.value))
  } catch (err) {
    console.error('Gagal muat data produk:', err)
    alert('Gagal memuat daftar produk. Scan barcode mungkin tidak berfungsi.')
  }
}

function loadCartFromStorage() {
  const savedCart = localStorage.getItem('cart')
  if (!savedCart) {
    cartItems.value = []
    return
  }

  try {
    const parsed = JSON.parse(savedCart)
    const syncedCart = []

    for (const item of parsed) {
      const product = allProducts.value.find(p => p.id === item.id)

      if (product) {
        const maxAllowed = product.stok
        const finalQty = Math.min(item.quantity, maxAllowed)
        syncedCart.push({
          ...item,
          harga_jual: Number(item.harga_jual),
          quantity: finalQty,
          total: finalQty * Number(item.harga_jual),
          stok_total: product.stok
        })
      }
    }

    cartItems.value = syncedCart
    saveCartToStorage()
  } catch (e) {
    console.error('Error parsing cart:', e)
    cartItems.value = []
    localStorage.removeItem('cart')
  }
}

function saveCartToStorage() {
  localStorage.setItem('cart', JSON.stringify(cartItems.value))
}

// === OPERASI KERANJANG ===
function removeItem(index) {
  cartItems.value.splice(index, 1)
  saveCartToStorage()
}

function increaseQuantity(index) {
  const item = cartItems.value[index]
  const product = allProducts.value.find(p => p.id === item.id)

  if (!product) {
    alert('Produk tidak ditemukan di database.')
    return
  }

  if (item.quantity >= product.stok) {
    alert(`Stok ${item.nama_produk} hanya tersedia ${product.stok} pcs.`)
    return
  }

  item.quantity += 1
  item.total = item.quantity * item.harga_jual
  saveCartToStorage()
}

function decreaseQuantity(index) {
  if (cartItems.value[index].quantity > 1) {
    cartItems.value[index].quantity -= 1
    cartItems.value[index].total = cartItems.value[index].quantity * cartItems.value[index].harga_jual
    saveCartToStorage()
  } else {
    removeItem(index)
  }
}

function clearCart() {
  cartItems.value = []
  selectedItems.value = []
  saveCartToStorage()
}

// === COMPUTED ===
const totalSelectedItems = computed(() => {
  return selectedItems.value.reduce((sum, item) => sum + item.quantity, 0)
})

const totalPriceSelected = computed(() => {
  return selectedItems.value.reduce((sum, item) => sum + item.total, 0)
})

// === NAVIGASI ===
function goToTransaksi() {
  if (cartItems.value.length === 0) {
    alert('Keranjang kosong!')
    return
  }
  router.push('/kasir/transaksi')
}

async function confirmCheckout() {
  if (selectedItems.value.length === 0) {
    alert('Belum ada produk yang dipilih!')
    return
  }

  for (const item of selectedItems.value) {
    const product = allProducts.value.find(p => p.id === item.id)
    if (!product || item.quantity > product.stok) {
      alert(`Stok ${item.nama_produk} tidak mencukupi. Harap perbarui keranjang.`)
      return
    }
  }

  try {
    const response = await fetch('http://localhost:8000/api/produk/kurangi-stok', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json',
      },
      body: JSON.stringify({
        items: selectedItems.value.map(item => ({
          id: item.id,
          quantity: item.quantity
        }))
      })
    })

    const result = await response.json()

    if (!response.ok) {
      throw new Error(result.message || 'Gagal memperbarui stok')
    }

    const transaction = {
      id: Date.now(),
      date: new Date().toLocaleString('id-ID'),
      cashier: userName.value,
      items: [...selectedItems.value],
      grandTotal: totalPriceSelected.value,
      uang_dibayar: totalPriceSelected.value,
      kembalian: 0,
      payment: 'Tunai'
    }

    const history = JSON.parse(localStorage.getItem('transactions') || '[]')
    history.push(transaction)
    localStorage.setItem('transactions', JSON.stringify(history))

    cartItems.value = []
    selectedItems.value = []
    localStorage.removeItem('cart')

    router.push('/kasir/transaksi')
  } catch (error) {
    console.error('Error saat konfirmasi checkout:', error)
    alert('Terjadi kesalahan: ' + error.message)
  }
}

// === LIFECYCLE ===
onMounted(async () => {
  loadUserProfile()
  await loadProductsFromApi()
  loadCartFromStorage()
  document.addEventListener('click', clickOutside)
  document.addEventListener('keypress', handleBarcodeInput)
})

onUnmounted(() => {
  document.removeEventListener('click', clickOutside)
  document.removeEventListener('keypress', handleBarcodeInput)
})
</script>

<style scoped>
.kasir-app {
  min-height: 100vh;
  background: #f5f7fa;
  display: flex;
  flex-direction: column;
}

/* === HEADER === */
.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 24px;
  background: white;
  border-bottom: 1px solid #e8e8e8;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
}

.header-left {
  display: flex;
  align-items: center;
  gap: 14px;
}

.logo-img {
  width: 40px;
  height: 40px;
  border-radius: 8px;
  object-fit: cover;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.header-text .line1 {
  font-weight: 700;
  font-size: 17px;
  color: #1f2937;
  margin: 0;
}

.header-text .line2 {
  font-size: 15px;
  color: #4b5563;
  margin: 0;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 20px;
  position: relative;
}

.cart-icon {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  background: #f0f9ff;
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  transition: all 0.25s ease;
  box-shadow: 0 2px 6px rgba(22, 119, 255, 0.15);
}

.cart-icon:hover {
  background: #e6f4ff;
  transform: scale(1.08);
  box-shadow: 0 4px 12px rgba(22, 119, 255, 0.3);
}

.cart-icon svg {
  width: 22px;
  height: 22px;
  stroke: #1677ff;
  stroke-width: 1.8;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  position: relative;
}

.user-info span {
  font-size: 15px;
  font-weight: 500;
  color: #1f2937;
}

.avatar {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  object-fit: cover;
  border: 1.5px solid #e0e7ff;
}

.dropdown-menu {
  position: absolute;
  top: 44px;
  right: 0;
  background: white;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.12);
  min-width: 130px;
  z-index: 1000;
  overflow: hidden;
}

.dropdown-menu button {
  display: block;
  width: 100%;
  padding: 10px 16px;
  background: none;
  border: none;
  text-align: left;
  cursor: pointer;
  font-size: 14px;
  color: #374151;
  transition: background 0.2s;
}

.dropdown-menu button:hover {
  background: #f8fafc;
}

/* === LAYOUT UTAMA === */
.app-layout {
  display: flex;
  flex: 1;
  height: calc(100vh - 68px);
}

.sidebar {
  width: 220px;
  background: white;
  border-right: 1px solid #eaeaea;
  padding: 20px 0;
  height: 100%;
  overflow-y: auto;
}

.sidebar .menu-item {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 13px 24px;
  color: #4b5563;
  text-decoration: none;
  font-weight: 500;
  font-size: 15px;
  transition: all 0.2s ease;
  position: relative;
}

.sidebar .menu-item:hover {
  background: #f8fafc;
  color: #1677ff;
}

.sidebar .menu-item.router-link-active {
  background: #e6f7ff;
  color: #1677ff;
  border-left: 3px solid #1677ff;
  padding-left: 21px;
}

.menu-icon {
  width: 24px;
  height: 24px;
  stroke: currentColor;
  stroke-width: 2;
  transition: stroke 0.2s ease;
}

.sidebar .menu-item.router-link-active .menu-icon {
  stroke: #1677ff;
}

.sidebar .menu-item:hover .menu-icon {
  stroke: #1677ff;
}

.main-content {
  flex: 1;
  padding: 28px;
  background: #f9fbfd;
  overflow-y: auto;
}

.main-content h2 {
  margin-top: 0;
  font-size: 26px;
  font-weight: 700;
  color: #1f2937;
  margin-bottom: 24px;
}

.btn-primary {
  background: #1677ff;
  color: white;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: 600;
  font-size: 15px;
  border: none;
  cursor: pointer;
  transition: background 0.2s;
  box-shadow: 0 2px 5px rgba(22, 119, 255, 0.2);
}

.btn-primary:hover {
  background: #096dd9;
}

.btn-secondary {
  background: #6c757d;
  color: white;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: 600;
  font-size: 15px;
  border: none;
  cursor: pointer;
}

.btn-secondary:hover {
  background: #5a6268;
}

.cart-items {
  background: white;
  border: 1px solid #eee;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 20px;
}

.cart-item {
  display: flex;
  align-items: center;
  padding: 12px;
  border-bottom: 1px solid #eee;
  gap: 12px;
}

.item-checkbox {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 30px;
}

.item-image img {
  width: 60px;
  height: 60px;
  object-fit: cover;
  border-radius: 4px;
}

.item-details {
  flex: 1;
}

.item-name {
  font-weight: 500;
  margin: 0;
}

.item-price {
  color: #1677ff;
  margin: 4px 0;
}

.item-quantity {
  display: flex;
  align-items: center;
  gap: 8px;
}

.qty-btn {
  width: 24px;
  height: 24px;
  background: #eee;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.qty-value {
  font-weight: 500;
}

.item-total {
  font-weight: 500;
  color: #1677ff;
}

.item-remove {
  width: 32px;
  height: 32px;
  border-radius: 6px;
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #dc2626;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.2s ease;
}

.item-remove:hover {
  background: #fee2e2;
  color: #b91c1c;
  border-color: #fca5a5;
  transform: scale(1.05);
}

.cart-summary {
  background: white;
  border: 1px solid #eee;
  border-radius: 8px;
  padding: 16px;
  margin-top: 20px;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  padding: 8px 0;
  border-bottom: 1px solid #eee;
}

.summary-row:last-child {
  border-bottom: none;
}

.btn-confirm {
  background: #dc3545;
  color: white;
  padding: 8px 16px;
  font-weight: 500;
}

.btn-confirm:hover {
  background: #c82333;
}
</style>