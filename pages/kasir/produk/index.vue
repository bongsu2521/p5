produk/index.vue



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
        <!-- ✅ Ikon keranjang biru Shopee-style -->
        <router-link to="/kasir/keranjang" class="cart-icon">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="#1677ff" stroke-width="2">
            <circle cx="9" cy="21" r="1"></circle>
            <circle cx="20" cy="21" r="1"></circle>
            <path d="M1 1h4l2.68 12.39A2 2 0 0 0 9.62 15h9.76a2 2 0 0 0 1.94-1.61L23 6H6"></path>
          </svg>
        </router-link>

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
      <!-- Sidebar — DINAMIS DENGAN menuItems -->
      <aside class="sidebar">
        <nav>
          <router-link
            v-for="item in menuItems"
            :key="item.path"
            :to="item.path"
            :exact="item.exact"
            :class="['menu-item', isActive(item.path) ? 'active' : '']"
          >
            <svg class="menu-icon" :class="{ 'active-icon': isActive(item.path) }" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <!-- Ikon Folder -->
              <path v-if="item.icon === 'folder'" d="M5 8h14V6H5v2z"/>
              <path v-if="item.icon === 'folder'" d="M5 8v10c0 1.1.9 2 2 2h10c1.1 0 2-.9 2-2V8H5z"/>

              <!-- Ikon Produk -->
              <path v-if="item.icon === 'produk'" d="M9 17H5c-1.1 0-2-.9-2-2V9c0-1.1.9-2 2-2h4m14 12v-2M9 17v-2m14 2H9M9 7h14v2H9V7z"/>

              <!-- Ikon Transaksi -->
              <rect v-if="item.icon === 'transaksi'" x="2" y="5" width="20" height="14" rx="2" ry="2"/>
              <path v-if="item.icon === 'transaksi'" d="M6 10h12v4H6z"/>

              <!-- Ikon Laporan -->
              <path v-if="item.icon === 'laporan'" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9M9 9a2 2 0 00-2-2H5a2 2 0 00-2 2v6h8z"/>
              <path v-if="item.icon === 'laporan'" d="M15 19h2a2 2 0 002-2v-6a2 2 0 00-2-2h-2M15 9h2M15 9a2 2 0 00-2-2H9a2 2 0 00-2 2v6h8z"/>
            </svg>
            <span>{{ item.label }}</span>
          </router-link>
        </nav>
      </aside>

      <!-- Konten -->
      <main class="main-content">
        <div class="header-actions">
          <h2 class="text-xl font-semibold text-gray-800">Produk</h2>
          <div class="action-controls flex items-center gap-3">
            <select v-model="filterCategory" class="filter-select">
              <option value="">Semua Kategori</option>
              <option v-for="cat in categories" :key="cat.id" :value="cat.id">{{ cat.kategori }}</option>
            </select>
            <input
              v-model="searchQuery"
              type="text"
              placeholder="Cari produk..."
              class="search-input"
            />
            <button @click="$router.push('/kasir/produk/tambah')" class="btn-add">
              + Tambah
            </button>
          </div>
        </div>

        <!-- Grid Produk -->
        <div class="product-grid">
          <div v-for="prod in paginatedProducts" :key="prod.id" class="product-card">
            <div class="product-image">
              <img :src="resolveImageUrl(prod.gambar)" :alt="prod.nama_produk" />
            </div>
            <div class="product-info">
              <h3 class="text-sm font-medium text-gray-800 truncate">{{ prod.nama_produk }}</h3>
              <p class="price text-sm font-medium text-blue-600">Rp {{ formatPrice(prod.harga_jual) }}</p>
              <div class="actions flex justify-center gap-1.5 mt-2">
                <button @click="editProduct(prod.id)" class="btn-edit">Edit</button>
                <button 
                  @click="deleteProduct(prod.id)" 
                  class="btn-delete"
                  :disabled="prod.stok > 0"
                >
                  Hapus
                </button>
                <button @click="viewProduct(prod.id)" class="btn-view">
                  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" class="w-4 h-4 icon-eye">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
                  </svg>
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Pagination Controls -->
        <div v-if="totalPages > 1" class="pagination-controls mt-6 flex justify-center items-center gap-1">
          <button
            @click="goToPage(currentPage - 1)"
            :disabled="currentPage === 1"
            class="px-3 py-1.5 rounded-md border border-gray-300 bg-white text-gray-700 disabled:opacity-50 disabled:cursor-not-allowed hover:bg-gray-50"
          >
            «
          </button>

          <button
            v-for="page in totalPages"
            :key="page"
            @click="goToPage(page)"
            :class="[
              'px-3 py-1.5 rounded-md text-sm font-medium transition-colors',
              currentPage === page
                ? 'bg-blue-600 text-white border-blue-600'
                : 'border border-gray-300 bg-white text-gray-700 hover:bg-gray-50'
            ]"
          >
            {{ page }}
          </button>

          <button
            @click="goToPage(currentPage + 1)"
            :disabled="currentPage === totalPages"
            class="px-3 py-1.5 rounded-md border border-gray-300 bg-white text-gray-700 disabled:opacity-50 disabled:cursor-not-allowed hover:bg-gray-50"
          >
            »
          </button>
        </div>
      </main>
    </div>

    <!-- Modal Edit / View Produk -->
    <div v-if="showEditModal" class="fixed inset-0 bg-black bg-opacity-70 flex items-center justify-center z-[1000] p-4">
      <div class="bg-white rounded-lg shadow-xl w-full max-w-md flex flex-col max-h-[90vh] overflow-hidden">
        <h3 class="text-lg font-semibold p-5 pb-3 border-b border-gray-100">
          {{ isViewMode ? 'Lihat Produk' : 'Edit Produk' }}
        </h3>

        <div class="flex-1 overflow-y-auto p-5">
          <!-- Preview Gambar -->
          <div v-if="editingProduct.gambar || imagePreview" class="flex justify-center mb-4">
            <div class="relative inline-block">
              <img
                :src="resolveImageUrl(imagePreview || editingProduct.gambar)"
                alt="Preview"
                class="w-20 h-20 object-cover rounded-md border"
              />
              <button
                v-if="!isViewMode"
                @click="removePhoto"
                class="absolute -top-2 -right-2 bg-red-500 text-white rounded-full w-5 h-5 flex items-center justify-center text-xs"
              >
                ×
              </button>
            </div>
          </div>

          <!-- Form Fields -->
          <div class="space-y-4">
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Nama Produk</label>
              <input
                v-model="editingProduct.nama_produk"
                type="text"
                :class="['w-full px-3 py-2 border rounded-md', isViewMode ? 'bg-gray-50 border-gray-200' : 'border-gray-300 focus:ring-1 focus:ring-blue-500 focus:border-blue-500']"
                :readonly="isViewMode"
                placeholder="Nama produk"
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Harga Jual</label>
              <input
                v-model.number="editingProduct.harga_jual"
                type="number"
                :class="['w-full px-3 py-2 border rounded-md', isViewMode ? 'bg-gray-50 border-gray-200' : 'border-gray-300 focus:ring-1 focus:ring-blue-500 focus:border-blue-500']"
                :readonly="isViewMode"
                placeholder="Harga jual"
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Modal</label>
              <input
                v-model.number="editingProduct.modal"
                type="number"
                :class="['w-full px-3 py-2 border rounded-md', isViewMode ? 'bg-gray-50 border-gray-200' : 'border-gray-300 focus:ring-1 focus:ring-blue-500 focus:border-blue-500']"
                :readonly="isViewMode"
                placeholder="Modal"
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Stok</label>
              <input
                v-model.number="editingProduct.stok"
                type="number"
                :class="['w-full px-3 py-2 border rounded-md', isViewMode ? 'bg-gray-50 border-gray-200' : 'border-gray-300 focus:ring-1 focus:ring-blue-500 focus:border-blue-500']"
                :readonly="isViewMode"
                placeholder="Stok"
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Keuntungan</label>
              <input
                v-model.number="editingProduct.keuntungan"
                type="number"
                :class="['w-full px-3 py-2 border rounded-md', isViewMode ? 'bg-gray-50 border-gray-200' : 'border-gray-300 focus:ring-1 focus:ring-blue-500 focus:border-blue-500']"
                :readonly="isViewMode"
                placeholder="Keuntungan"
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Kategori</label>
              <select
                v-model="editingProduct.fid_kategori"
                :class="['w-full px-3 py-2 border rounded-md', isViewMode ? 'bg-gray-50 border-gray-200' : 'border-gray-300 focus:ring-1 focus:ring-blue-500 focus:border-blue-500']"
                :disabled="isViewMode"
              >
                <option value="">Pilih Kategori</option>
                <option v-for="cat in categories" :key="cat.id" :value="cat.id">{{ cat.kategori }}</option>
              </select>
            </div>

            <!-- Ketersediaan dengan radio hitam -->
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">Ketersediaan</label>
              <div class="flex items-center gap-4">
                <label class="flex items-center">
                  <input type="radio" v-model="editingProduct.ketersediaan" value="tersedia" :disabled="isViewMode" class="h-4 w-4 accent-black" />
                  <span class="ml-2 text-sm text-gray-700">Tersedia</span>
                </label>
                <label class="flex items-center">
                  <input type="radio" v-model="editingProduct.ketersediaan" value="habis" :disabled="isViewMode" class="h-4 w-4 accent-black" />
                  <span class="ml-2 text-sm text-gray-700">Habis</span>
                </label>
              </div>
            </div>

            <!-- Estimasi dengan radio hitam -->
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">Estimasi</label>
              <div class="flex items-center gap-4">
                <label class="flex items-center">
                  <input type="radio" v-model="editingProduct.estimasi" value="langsung_ambil" :disabled="isViewMode" class="h-4 w-4 accent-black" />
                  <span class="ml-2 text-sm text-gray-700">Langsung Ambil</span>
                </label>
                <label class="flex items-center">
                  <input type="radio" v-model="editingProduct.estimasi" value="menunggu_7_hari" :disabled="isViewMode" class="h-4 w-4 accent-black" />
                  <span class="ml-2 text-sm text-gray-700">Menunggu 7 Hari</span>
                </label>
              </div>
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Deskripsi</label>
              <textarea
                v-model="editingProduct.deskripsi"
                rows="3"
                :class="['w-full px-3 py-2 border rounded-md', isViewMode ? 'bg-gray-50 border-gray-200' : 'border-gray-300 focus:ring-1 focus:ring-blue-500 focus:border-blue-500']"
                :readonly="isViewMode"
                placeholder="Deskripsi produk"
              ></textarea>
            </div>

            <!-- Barcode hanya muncul di mode Lihat -->
            <div v-if="isViewMode" class="mt-2">
              <label class="block text-sm font-medium text-gray-700 mb-1">Barcode</label>
              <div class="border border-gray-300 rounded-md p-3 bg-white">
                <canvas
                  ref="barcodeCanvas"
                  class="w-full h-16"
                  v-if="editingProduct.barcode"
                ></canvas>
                <div v-else class="text-gray-500 text-sm">Belum ada barcode</div>
                <div v-if="editingProduct.barcode" class="text-center mt-1 text-xs text-gray-600">
                  {{ editingProduct.barcode }}
                </div>
              </div>
            </div>

            <!-- Upload Gambar -->
            <div v-if="!isViewMode">
              <label class="block text-sm font-medium text-gray-700 mb-1">Ganti Gambar (opsional)</label>
              <input
                type="file"
                accept="image/*"
                @change="handleFileUpload"
                class="w-full text-sm text-gray-600 file:mr-2 file:py-1 file:px-3 file:rounded-md file:border-0 file:text-sm file:font-medium file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100"
              />
            </div>
          </div>
        </div>

        <!-- Tombol -->
        <div class="px-5 py-4 bg-gray-50 flex justify-end gap-3 rounded-b-lg">
          <button @click="closeEditModal" class="px-3 py-1.5 text-sm font-medium text-gray-700 hover:bg-gray-200 rounded-md">
            {{ isViewMode ? 'Tutup' : 'Batal' }}
          </button>
          <button
            v-if="!isViewMode"
            @click="submitEdit"
            class="px-3 py-1.5 text-sm font-medium text-white bg-blue-600 hover:bg-blue-700 rounded-md shadow-sm"
          >
            Simpan
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import JsBarcode from 'jsbarcode'

const router = useRouter()
const route = useRoute()

// Menu Sidebar Dinamis
const menuItems = [
  { path: '/kasir', label: 'Kategori', icon: 'folder', exact: true },
  { path: '/kasir/produk', label: 'Produk', icon: 'produk', exact: true },
  { path: '/kasir/transaksi', label: 'Transaksi', icon: 'transaksi', exact: false },
  { path: '/kasir/laporan', label: 'Laporan', icon: 'laporan', exact: false }
]

// Helper: cek active route
function isActive(path) {
  if (path === '/kasir') {
    return route.path === path
  }
  return route.path.startsWith(path)
}

// Data
const products = ref([])
const categories = ref([])
const showDropdown = ref(false)
const userName = ref('Kasir')
const userAvatar = ref('/logo.png')
const currentPage = ref(1)
const itemsPerPage = 5

const filterCategory = ref('')
const searchQuery = ref('')

const showEditModal = ref(false)
const isViewMode = ref(false)
const editingProduct = ref({
  id: null,
  nama_produk: '',
  stok: 0,
  modal: 0,
  harga_jual: 0,
  keuntungan: 0,
  fid_kategori: null,
  gambar: null,
  deskripsi: '',
  ketersediaan: 'tersedia',
  estimasi: 'langsung_ambil',
  barcode: null
})
const imagePreview = ref(null)
const selectedFile = ref(null)

// 🔻 BARCODE SCAN - VARIABEL
let barcodeBuffer = ''
let barcodeTimer = null

onMounted(() => {
  loadUserProfile()
  getCategories()
  getProducts()
  document.addEventListener('click', clickOutside)
  document.addEventListener('keypress', handleBarcodeInput)
})

onUnmounted(() => {
  document.removeEventListener('click', clickOutside)
  document.removeEventListener('keypress', handleBarcodeInput)
})

// 🔻 FUNGSI TAMBAH KE KERANJANG DENGAN CEK STOK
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
  return true
}

// 🔻 FUNGSI HANDLE SCAN BARCODE
function handleBarcodeInput(e) {
  if (['INPUT', 'TEXTAREA', 'SELECT'].includes(e.target.tagName)) return

  const key = e.key

  if (key === 'Enter' && barcodeBuffer.trim()) {
    const scannedCode = barcodeBuffer.trim()
    const product = products.value.find(p => 
      p.barcode != null && p.barcode.toString() === scannedCode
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

function resolveImageUrl(path) {
  if (!path) return '/placeholder.png'
  if (path.startsWith('http')) return path
  return `http://localhost:8000/storage/${path}`
}

function clickOutside(e) {
  if (showDropdown.value && userDropdown.value && !userDropdown.value.contains(e.target)) {
    showDropdown.value = false
  }
}

const userDropdown = ref(null)

function toggleDropdown() {
  showDropdown.value = !showDropdown.value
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

async function getCategories() {
  try {
    const res = await fetch("http://localhost:8000/api/kategori")
    const data = await res.json()
    categories.value = data.data || []
  } catch (err) {
    console.error("Error fetching categories:", err)
  }
}

async function getProducts() {
  try {
    const res = await fetch("http://localhost:8000/api/produk")
    const data = await res.json()
    products.value = data.data || []
  } catch (err) {
    console.error("Error fetching products:", err)
    alert('Gagal memuat produk.')
  }
}

const checkProductNameExistsForEdit = async (namaProduk, currentId) => {
  try {
    const response = await fetch(
      `http://localhost:8000/api/produk?nama_produk=${encodeURIComponent(namaProduk)}&exclude_id=${currentId}`
    )
    const data = await response.json()
    return data.data && data.data.length > 0
  } catch (err) {
    console.error('Error saat cek duplikat edit:', err)
    return false
  }
}

function renderBarcode(canvasRef, barcodeText) {
  if (!canvasRef || !barcodeText) return
  try {
    JsBarcode(canvasRef, barcodeText, {
      format: "CODE128",
      lineColor: "#000",
      width: 2,
      height: 50,
      displayValue: true,
      fontSize: 12,
      textMargin: 5,
      margin: 5
    })
  } catch (err) {
    console.error("Gagal render barcode:", err)
  }
}

function editProduct(id) {
  const prod = products.value.find(p => p.id === id)
  if (prod) {
    editingProduct.value = { ...prod }
    imagePreview.value = null
    selectedFile.value = null
    isViewMode.value = false
    showEditModal.value = true
  }
}

function viewProduct(id) {
  const prod = products.value.find(p => p.id === id)
  if (prod) {
    editingProduct.value = { ...prod }
    imagePreview.value = null
    selectedFile.value = null
    isViewMode.value = true
    showEditModal.value = true

    nextTick(() => {
      renderBarcode(barcodeCanvas.value, prod.barcode)
    })
  }
}

async function deleteProduct(id) {
  const product = products.value.find(p => p.id === id)
  if (!product) {
    alert('Produk tidak ditemukan.')
    return
  }

  if (product.stok > 0) {
    const confirmed = confirm('⚠️ Produk ini masih memiliki stok tersedia. Yakin ingin menghapus?')
    if (!confirmed) return
  }

  try {
    const response = await fetch(`http://localhost:8000/api/produk/${id}`, {
      method: 'DELETE',
      headers: { 'Accept': 'application/json' }
    })

    if (response.ok) {
      products.value = products.value.filter(p => p.id !== id)
      alert('Produk berhasil dihapus!')
    } else {
      const errorData = await response.json().catch(() => ({}))
      alert('Gagal menghapus: ' + (errorData.message || 'Error tidak diketahui'))
    }
  } catch (err) {
    console.error('Error delete:', err)
    alert('Gagal menghubungi server. Pastikan Laravel berjalan.')
  }
}

function handleFileUpload(event) {
  const file = event.target.files[0]
  if (file) {
    selectedFile.value = file
    const reader = new FileReader()
    reader.onload = (e) => {
      imagePreview.value = e.target.result
    }
    reader.readAsDataURL(file)
  }
}

function removePhoto() {
  selectedFile.value = null
  imagePreview.value = null
}

async function submitEdit() {
  const namaProduk = editingProduct.value.nama_produk.trim()
  if (!namaProduk) {
    alert('Nama produk wajib diisi.')
    return
  }

  const isDuplicate = await checkProductNameExistsForEdit(namaProduk, editingProduct.value.id)
  if (isDuplicate) {
    alert('Nama produk sudah digunakan oleh produk lain. Silakan gunakan nama lain.')
    return
  }

  const formData = new FormData()
  formData.append('nama_produk', namaProduk)
  formData.append('stok', editingProduct.value.stok)
  formData.append('modal', editingProduct.value.modal)
  formData.append('harga_jual', editingProduct.value.harga_jual)
  formData.append('keuntungan', editingProduct.value.keuntungan)
  formData.append('fid_kategori', editingProduct.value.fid_kategori)
  formData.append('deskripsi', editingProduct.value.deskripsi)
  formData.append('ketersediaan', editingProduct.value.ketersediaan)
  formData.append('estimasi', editingProduct.value.estimasi)

  if (selectedFile.value) {
    formData.append('gambar', selectedFile.value)
  }
  formData.append('_method', 'PUT')

  try {
    const response = await fetch(`http://localhost:8000/api/produk/${editingProduct.value.id}`, {
      method: 'POST',
      body: formData
    })

    if (response.ok) {
      alert('Produk berhasil diperbarui!')
      getProducts()
      closeEditModal()
    } else {
      const errorData = await response.json().catch(() => ({}))
      alert(errorData.message || 'Gagal memperbarui produk.')
    }
  } catch (err) {
    console.error('Error:', err)
    alert('Terjadi kesalahan saat menyimpan.')
  }
}

function closeEditModal() {
  showEditModal.value = false
  selectedFile.value = null
  imagePreview.value = null
  isViewMode.value = false
}

function formatPrice(price) {
  return new Intl.NumberFormat('id-ID').format(price)
}

// Filter lalu paginate
const filteredProductList = computed(() => {
  let list = products.value

  if (filterCategory.value) {
    list = list.filter(p => p.fid_kategori == filterCategory.value)
  }

  if (searchQuery.value) {
    const q = searchQuery.value.toLowerCase()
    list = list.filter(p => p.nama_produk.toLowerCase().includes(q))
  }

  return list
})

const paginatedProducts = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage
  const end = start + itemsPerPage
  return filteredProductList.value.slice(start, end)
})

const totalPages = computed(() => {
  return Math.ceil(filteredProductList.value.length / itemsPerPage)
})

function goToPage(page) {
  if (page >= 1 && page <= totalPages.value) {
    currentPage.value = page
  }
}

// Ref untuk barcode
const barcodeCanvas = ref(null)
</script>

<style scoped>
.kasir-app {
  min-height: 100vh;
  background: #f5f7fa;
  display: flex;
  flex-direction: column;
}

/* === Header === */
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

/* === Layout Utama === */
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

.sidebar .menu-item.active {
  background: #f0f8ff;
  color: #1677ff;
  font-weight: 600;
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

.sidebar .menu-item.active .menu-icon {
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

.header-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

.header-actions h2 {
  margin: 0;
  font-size: 26px;
  font-weight: 700;
  color: #1f2937;
}

.filter-select,
.search-input {
  padding: 10px 14px;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  font-size: 15px;
  background: white;
  transition: border-color 0.2s;
}

.filter-select:focus,
.search-input:focus {
  outline: none;
  border-color: #1677ff;
  box-shadow: 0 0 0 3px rgba(22, 119, 255, 0.15);
}

.btn-add {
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

.btn-add:hover {
  background: #096dd9;
  transform: translateY(-1px);
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 20px;
}

.product-card {
  background: white;
  border-radius: 12px;
  padding: 16px;
  text-align: center;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
  transition: box-shadow 0.2s;
  border: 1px solid #f1f5f9;
}

.product-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.product-image {
  height: 120px;
  overflow: hidden;
  background: #f8fafc;
  margin-bottom: 12px;
}

.product-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 8px;
}

.product-info h3 {
  margin: 0.25rem 0;
  font-size: 15px;
  font-weight: 600;
  color: #1f2937;
}

.price {
  margin: 0.25rem 0;
  font-size: 14px;
  font-weight: 600;
  color: #1677ff;
}

.actions {
  margin-top: 12px;
}

.btn-edit,
.btn-delete,
.btn-view {
  padding: 6px 12px;
  font-size: 12px;
  border-radius: 6px;
  border: none;
  cursor: pointer;
  font-weight: 500;
  transition: background 0.2s;
}

.btn-edit {
  background: #1677ff;
  color: white;
}

.btn-edit:hover {
  background: #096dd9;
}

.btn-delete {
  background: #dc3545;
  color: white;
}

.btn-delete:disabled {
  background: #ccc;
  cursor: not-allowed;
  opacity: 0.6;
}

.btn-delete:hover {
  background: #c82333;
}

.btn-view {
  background: transparent;
  color: #1677ff;
  border: 1px solid #dbeafe;
  min-width: auto;
  width: 28px;
  height: 28px;
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-view:hover {
  background: #f0f8ff;
}

/* Modal */
.fixed {
  position: fixed;
  inset: 0;
}

.bg-black {
  background: black;
}

.bg-opacity-70 {
  background-color: rgba(0, 0, 0, 0.7);
}

.flex {
  display: flex;
}

.items-center {
  align-items: center;
}

.justify-center {
  justify-content: center;
}

.z-\[1000\] {
  z-index: 1000;
}

.p-4 {
  padding: 1rem;
}

.bg-white {
  background: white;
}

.rounded-lg {
  border-radius: 0.5rem;
}

.shadow-xl {
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
}

.w-full {
  width: 100%;
}

.max-w-md {
  max-width: 28rem;
}

.flex-col {
  flex-direction: column;
}

.max-h-\[90vh\] {
  max-height: 90vh;
}

.overflow-hidden {
  overflow: hidden;
}

.p-5 {
  padding: 1.25rem;
}

.text-lg {
  font-size: 1.125rem;
}

.font-semibold {
  font-weight: 600;
}

.border-b {
  border-bottom: 1px solid #e5e7eb;
}

.border-gray-100 {
  border-color: #f3f4f6;
}

.py-4 {
  padding-top: 1rem;
  padding-bottom: 1rem;
}

.bg-gray-50 {
  background: #f9fafb;
}

.gap-3 {
  gap: 0.75rem;
}

.rounded-b-lg {
  border-bottom-left-radius: 0.5rem;
  border-bottom-right-radius: 0.5rem;
}

.px-3 {
  padding-left: 0.75rem;
  padding-right: 0.75rem;
}

.py-1\.5 {
  padding-top: 0.375rem;
  padding-bottom: 0.375rem;
}

.text-sm {
  font-size: 0.875rem;
}

.font-medium {
  font-weight: 500;
}

.text-gray-700 {
  color: #374151;
}

.hover\:bg-gray-200:hover {
  background: #e5e7eb;
}

.bg-blue-600 {
  background: #1677ff;
}

.text-white {
  color: white;
}

.hover\:bg-blue-700:hover {
  background: #096dd9;
}

.shadow-sm {
  box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
}

.mt-6 {
  margin-top: 1.5rem;
}

.pagination-controls button {
  min-width: 36px;
  font-size: 14px;
}
</style>