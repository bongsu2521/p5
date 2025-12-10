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
        <router-link to="/kasir/transaksi/keranjang" class="cart-icon">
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
        <div class="form-container">
          <h2 class="form-title">Tambah Produk</h2>

          <!-- Upload Foto Produk -->
          <div class="upload-section">
            <div class="avatar-preview">
              <img :src="imagePreview || '/placeholder.png'" alt="Preview" class="avatar-img" />
            </div>
            <label for="upload-photo" class="btn-upload">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 mr-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6"></path>
              </svg>
              Unggah Foto Produk
            </label>
            <input id="upload-photo" type="file" accept="image/*" @change="handleFileUpload" class="hidden" />
          </div>

          <!-- Form Input -->
          <div class="form-group">
            <label for="nama">Nama Produk</label>
            <input
              id="nama"
              v-model="form.nama"
              type="text"
              placeholder="Contoh: poster layanan masyarakat"
              class="form-input"
            />
          </div>

          <div class="form-group">
            <label for="kategori">Kategori</label>
            <select
              id="kategori"
              v-model="form.kategori_id"
              class="form-select"
            >
              <option value="">Pilih Kategori</option>
              <option v-for="cat in categories" :key="cat.id" :value="cat.id">
                {{ cat.kategori }}
              </option>
            </select>
          </div>

          <div class="form-group">
            <label for="ketersediaan">Ketersediaan</label>
            <select
              id="ketersediaan"
              v-model="form.ketersediaan"
              class="form-select"
            >
              <option value="">Pilih Ketersediaan</option>
              <option value="tersedia">Tersedia</option>
              <option value="habis">Habis</option>
            </select>
          </div>

          <div class="form-group">
            <label for="modal">Modal</label>
            <input
              id="modal"
              v-model.number="form.modal"
              type="number"
              min="0"
              placeholder="Contoh: 30000"
              class="form-input"
            />
          </div>

          <div class="form-group">
            <label for="stok">Stok</label>
            <input
              id="stok"
              v-model.number="form.stok"
              type="number"
              min="0"
              placeholder="Contoh: 44"
              class="form-input"
            />
          </div>

          <div class="form-group">
            <label for="harga_jual">Harga Jual</label>
            <input
              id="harga_jual"
              v-model.number="form.harga_jual"
              type="number"
              min="0"
              placeholder="Contoh: 50000"
              class="form-input"
            />
          </div>

          <div class="form-group">
            <label for="keuntungan">Keuntungan</label>
            <input
              id="keuntungan"
              v-model.number="form.keuntungan"
              type="number"
              min="0"
              placeholder="Akan otomatis terisi"
              class="form-input"
              @focus="isKeuntunganEdited = true"
            />
          </div>

          <div class="form-group">
            <label for="estimasi">Estimasi</label>
            <select
              id="estimasi"
              v-model="form.estimasi"
              class="form-select"
            >
              <option value="">Pilih Estimasi</option>
              <option value="langsung_ambil">Langsung Ambil</option>
              <option value="menunggu_7_hari">Menunggu 7 Hari</option>
            </select>
          </div>

          <div class="form-group">
            <label for="deskripsi">Deskripsi</label>
            <textarea
              id="deskripsi"
              v-model="form.deskripsi"
              rows="4"
              placeholder="Masukkan deskripsi produk..."
              class="form-textarea"
            ></textarea>
          </div>

          <!-- Barcode Section -->
          <div class="form-group">
            <label for="barcode">Barcode</label>
            <div class="barcode-container">
              <canvas
                ref="barcodeCanvas"
                class="barcode-canvas"
                v-if="form.barcode"
              ></canvas>
              <div v-else class="text-gray-500 text-sm">Barcode akan otomatis dibuat saat disimpan</div>
              <div v-if="form.barcode" class="text-center mt-1 text-xs text-gray-600">
                {{ form.barcode }}
              </div>
            </div>
          </div>

          <!-- Tombol -->
          <div class="form-actions">
            <button @click="$router.back()" class="btn-cancel">Batal</button>
            <button @click="submitForm" :disabled="loading" class="btn-save">
              <span v-if="loading">Menyimpan...</span>
              <span v-else>Simpan Produk</span>
            </button>
          </div>
        </div>
      </main>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, nextTick } from 'vue'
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

// ✅ Inisialisasi semua angka sebagai number (0), bukan string
const form = ref({
  nama: '',
  kategori_id: '',
  ketersediaan: '',
  modal: 0,
  stok: 0,
  harga_jual: 0,
  keuntungan: 0,
  estimasi: '',
  deskripsi: '',
  gambar: null,
  barcode: null // ✅ Tambahkan barcode
})

// Ref untuk canvas barcode
const barcodeCanvas = ref(null)

const isKeuntunganEdited = ref(false)
const categories = ref([])
const imagePreview = ref(null)
const loading = ref(false)
const showDropdown = ref(false)
const userName = ref('Kasir')
const userAvatar = ref('/logo.png')

// 🔥 Hitung keuntungan otomatis
watch(
  () => [form.value.modal, form.value.harga_jual],
  () => {
    if (!isKeuntunganEdited.value) {
      const modal = form.value.modal || 0
      const harga = form.value.harga_jual || 0
      form.value.keuntungan = Math.max(0, harga - modal)
    }
  },
  { immediate: true } // ⬅ hitung saat pertama kali
)

// Fungsi render barcode
const renderBarcode = (canvasRef, barcodeText) => {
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
    });
  } catch (err) {
    console.error("Gagal render barcode:", err);
  }
}

// --- Methods ---
const loadUserProfile = () => {
  const name = localStorage.getItem('user_name') || 'Kasir'
  const avatarPath = localStorage.getItem('user_avatar')
  userName.value = name
  userAvatar.value = avatarPath
    ? `http://localhost:8000/storage/${avatarPath}`
    : '/logo.png'
}

const fallbackAvatar = () => {
  userAvatar.value = '/logo.png'
}

const getCategories = async () => {
  try {
    const res = await fetch("http://localhost:8000/api/kategori")
    const data = await res.json()
    categories.value = data.data || []
  } catch (err) {
    console.error("Error:", err)
    alert('Gagal memuat kategori.')
  }
}


// ✅ Fungsi cek duplikat nama produk
const checkProductNameExists = async (namaProduk) => {
  try {
    const response = await fetch(`http://localhost:8000/api/produk?nama_produk=${encodeURIComponent(namaProduk)}`)
    const data = await response.json()
    // Jika ada data, berarti sudah ada produk dengan nama tersebut
    return data.data && data.data.length > 0
  } catch (err) {
    console.error('Error saat cek duplikat:', err)
    return false // Asumsikan tidak duplikat jika error
  }
}

const handleFileUpload = (event) => {
  const file = event.target.files[0]
  if (file) {
    form.value.gambar = file
    const reader = new FileReader()
    reader.onload = (e) => {
      imagePreview.value = e.target.result
    }
    reader.readAsDataURL(file)
  }
}

const submitForm = async () => {
  // Validasi dasar
  if (!form.value.nama.trim() || !form.value.kategori_id) {
    alert('Nama produk dan kategori wajib diisi.')
    return
  }

  // ✅ CEK DUPLIKAT NAMA PRODUK
  const isDuplicate = await checkProductNameExists(form.value.nama.trim())
  if (isDuplicate) {
    alert('Nama produk sudah digunakan. Silakan gunakan nama lain.')
    return
  }

  // Lanjutkan proses simpan
  const barcode = 'PROD-' + Date.now().toString().slice(-8)
  form.value.barcode = barcode
  loading.value = true

  const formData = new FormData()
  formData.append('nama_produk', form.value.nama.trim())
  formData.append('fid_kategori', form.value.kategori_id)
  formData.append('ketersediaan', form.value.ketersediaan || 'tersedia')
  formData.append('modal', form.value.modal)
  formData.append('stok', form.value.stok)
  formData.append('harga_jual', form.value.harga_jual)
  formData.append('keuntungan', form.value.keuntungan)
  formData.append('estimasi', form.value.estimasi || '')
  formData.append('deskripsi', form.value.deskripsi || '')
  formData.append('barcode', form.value.barcode)

  if (form.value.gambar) {
    formData.append('gambar', form.value.gambar)
  }

  try {
    const response = await fetch("http://localhost:8000/api/produk", {
      method: 'POST',
      body: formData
    })

    if (response.ok) {
      alert('Produk berhasil ditambahkan!')
      router.push('/kasir/produk')
    } else {
      const errData = await response.json().catch(() => ({}))
      throw new Error(errData.message || 'Gagal menambahkan produk.')
    }
  } catch (err) {
    console.error('Error:', err)
    alert(`Terjadi kesalahan: ${err.message || err.toString()}`)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  loadUserProfile()
  getCategories()
})

// Dropdown
const userDropdown = ref(null)

function toggleDropdown() {
  showDropdown.value = !showDropdown.value
}

function clickOutside(e) {
  if (showDropdown.value && userDropdown.value && !userDropdown.value.contains(e.target)) {
    showDropdown.value = false
  }
}

onMounted(() => {
  document.addEventListener('click', clickOutside)
})

onUnmounted(() => {
  document.removeEventListener('click', clickOutside)
})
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

/* ✅ Ikon keranjang biru Shopee-style */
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

/* === Sidebar — DINAMIS + IKON SVG MODERN */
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

/* ✅ Gaya ikon SVG */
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

/* === Main Content === */
.main-content {
  flex: 1;
  padding: 28px;
  background: #f9fbfd;
  overflow-y: auto;
}

.form-container {
  max-width: 600px;
  margin: 0 auto;
  padding: 24px;
  background: white;
  border-radius: 8px;
  border: 1px solid #e2e8f0;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
}

.form-title {
  font-size: 20px;
  font-weight: 600;
  color: #1e293b;
  text-align: center;
  margin-bottom: 24px;
}

.upload-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 24px;
}

.avatar-preview {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  overflow: hidden;
  margin-bottom: 8px;
}

.avatar-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.btn-upload {
  display: inline-flex;
  align-items: center;
  padding: 6px 12px;
  background: #1677ff;
  color: white;
  border-radius: 6px;
  font-size: 12px;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-upload:hover {
  background: #096dd9;
}

.hidden {
  display: none;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 6px;
  font-weight: 500;
  color: #1e293b;
  font-size: 14px;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 14px;
  transition: border-color 0.2s;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #1677ff;
  box-shadow: 0 0 0 3px rgba(22, 119, 255, 0.15);
}

.form-select {
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
}

.form-textarea {
  resize: vertical;
}

.form-actions {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
  margin-top: 24px;
}

.btn-cancel {
  padding: 10px 20px;
  background: #f1f5f9;
  color: #4b5563;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 14px;
  cursor: pointer;
}

.btn-cancel:hover {
  background: #e2e8f0;
}

.btn-save {
  padding: 10px 20px;
  background: #1677ff;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 14px;
  cursor: pointer;
}

.btn-save:hover:not(:disabled) {
  background: #096dd9;
}

.btn-save:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* Barcode Styles */
.barcode-container {
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  padding: 10px;
  background: white;
  text-align: center;
}

.barcode-canvas {
  width: 100%;
  height: 60px;
}
</style>