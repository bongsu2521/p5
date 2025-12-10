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

      <main class="main-content">
  <h2>Kategori</h2>
  <div class="category-grid">
    <div v-for="kat in paginatedKategori" :key="kat.id" class="category-card">
      <img :src="kat.gambar || '/placeholder.png'" :alt="kat.nama" />
      <h3>{{ kat.kategori }}</h3>
      <div class="actions">
        <button @click.stop="editKategori(kat.id)">Edit</button>
        <button @click="hapusKategori(kat.id)" class="delete">Hapus</button>
      </div>
    </div>

    <router-link to="/kasir/tambah" class="category-card add-new">
      <div class="add-icon">+</div>
      <span>Tambah Kategori</span>
    </router-link>
  </div>

  <!-- Pagination -->
  <div v-if="totalPages > 1" class="pagination-controls mt-6 flex justify-center items-center gap-2">
    <button
      @click="goToPage(currentPage - 1)"
      :disabled="currentPage === 1"
      class="px-3 py-1 rounded border border-gray-300 bg-white disabled:opacity-50"
    >
      «
    </button>

    <button
      v-for="page in totalPages"
      :key="page"
      @click="goToPage(page)"
      :class="[
        'px-3 py-1 rounded border',
        currentPage === page
          ? 'bg-blue-600 text-white border-blue-600'
          : 'bg-white border-gray-300 text-gray-700 hover:bg-gray-50'
      ]"
    >
      {{ page }}
    </button>

    <button
      @click="goToPage(currentPage + 1)"
      :disabled="currentPage === totalPages"
      class="px-3 py-1 rounded border border-gray-300 bg-white disabled:opacity-50"
    >
      »
    </button>
  </div>
</main>
    </div>

    <!-- MODAL EDIT KATEGORI -->
    <div v-if="showEditModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-[1000]">
      <div class="bg-white rounded-xl shadow-lg w-full max-w-md p-6">
        <h3 class="text-lg font-bold mb-4">Edit Kategori</h3>

        <!-- Preview Gambar -->
        <div v-if="imagePreview || editingCategory.gambar" class="flex justify-center mb-4">
          <div class="relative">
            <img
              :src="imagePreview || `http://localhost:8000/storage/${editingCategory.gambar}`"
              alt="Preview"
              class="w-24 h-24 object-cover rounded-lg border"
            />
            <button
              @click="removePhoto"
              class="absolute -top-2 -right-2 bg-red-500 text-white rounded-full w-6 h-6 flex items-center justify-center"
            >
              &times;
            </button>
          </div>
        </div>

        <!-- Input Nama -->
        <div class="mb-4">
          <label class="block text-sm font-medium mb-1">Nama Kategori</label>
          <input
            v-model="editingCategory.kategori"
            type="text"
            class="w-full px-3 py-2 border border-gray-300 rounded-lg"
            placeholder="Nama kategori"
          />
        </div>

        <!-- Input Gambar -->
        <div class="mb-6">
          <label class="block text-sm font-medium mb-1">Ganti Gambar (opsional)</label>
          <input
            type="file"
            accept="image/*"
            @change="handleFileUpload"
            class="w-full text-sm text-gray-500"
          />
        </div>

        <!-- Tombol -->
        <div class="flex justify-end space-x-3">
          <button @click="closeEditModal" class="px-4 py-2 text-gray-600 hover:bg-gray-100 rounded">
            Batal
          </button>
          <button @click="submitEdit" class="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">
            Simpan
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'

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

// Data Kategori
const kategoriList = ref([])
const showEditModal = ref(false)
const editingCategory = ref({
  id: null,
  kategori: '',
  gambar: null
})
const imagePreview = ref(null)
const selectedFile = ref(null)

// User Info
const userName = ref('Kasir')
const userAvatar = ref('/login.png')

// Dropdown
const userDropdown = ref(null)
const showDropdown = ref(false)

onMounted(() => {
  loadUserProfile()
  getKategori()
  document.addEventListener('click', clickOutside)
})

onUnmounted(() => {
  document.removeEventListener('click', clickOutside)
})

function loadUserProfile() {
  const name = localStorage.getItem('user_name') || 'Kasir'
  const avatarPath = localStorage.getItem('user_avatar')
  userName.value = name
  userAvatar.value = avatarPath
    ? `http://localhost:8000/storage/${avatarPath}`
    : '/login.png'
}

function fallbackAvatar() {
  userAvatar.value = '/logo.jpg'
}

function toggleDropdown() {
  showDropdown.value = !showDropdown.value
}

function goToProfile() {
  showDropdown.value = false
  router.push('/kasir/profile')
}

function logout() {
  showDropdown.value = false
  localStorage.clear()
  router.push('/')
}

function clickOutside(e) {
  if (showDropdown.value && userDropdown.value && !userDropdown.value.contains(e.target)) {
    showDropdown.value = false
  }
}

function getKategori() {
  fetch("http://localhost:8000/api/kategori")
    .then(res => res.json())
    .then(data => {
      kategoriList.value = data.data || []
    })
    .catch(err => {
      console.error("Error:", err)
      alert('Gagal memuat kategori.')
    })
}

function editKategori(id) {
  const kat = kategoriList.value.find(k => k.id === id)
  if (kat) {
    editingCategory.value = { ...kat }
    imagePreview.value = kat.gambar || null
    selectedFile.value = null
    showEditModal.value = true
  }
}

function hapusKategori(id) {
  // Cek apakah ada produk di kategori ini (apa pun stoknya)
  fetch(`http://localhost:8000/api/produk?kategori_id=${id}`)
    .then(res => {
      if (!res.ok) throw new Error('Gagal memuat produk')
      return res.json()
    })
    .then(data => {
      const produkList = data.data || []
      
      // 🔴 Jika ada minimal 1 produk → larang hapus
      if (produkList.length > 0) {
        alert('Tidak bisa menghapus kategori karena masih ada produk yang terkait.')
        return
      }

      // ✅ Tidak ada produk → boleh hapus
      if (!confirm('Yakin hapus kategori ini?')) return

      fetch(`http://localhost:8000/api/kategori/${id}`, { method: 'DELETE' })
        .then(res => {
          if (res.ok) {
            kategoriList.value = kategoriList.value.filter(k => k.id !== id)
            alert('Kategori berhasil dihapus.')
          } else {
            alert('Gagal menghapus kategori.')
          }
        })
        .catch(() => {
          alert('Terjadi kesalahan saat menghapus.')
        })
    })
    .catch(err => {
      console.error('Error saat cek produk:', err)
      alert('Gagal memeriksa produk terkait. Coba lagi.')
    })
}

function handleFileUpload(event) {
  const file = event.target.files[0]
  if (file) {
    selectedFile.value = file
    const reader = new FileReader()
    reader.onload = e => {
      imagePreview.value = e.target.result
    }
    reader.readAsDataURL(file)
  }
}

function removePhoto() {
  selectedFile.value = null
  imagePreview.value = null
}

function submitEdit() {
  const formData = new FormData()
  formData.append('kategori', editingCategory.value.kategori)
  if (selectedFile.value) {
    formData.append('gambar', selectedFile.value)
  }
  formData.append('_method', 'PUT')

  fetch(`http://localhost:8000/api/kategori/${editingCategory.value.id}`, {
    method: 'POST',
    body: formData
  })
    .then(res => {
      if (res.ok) {
        alert('Kategori berhasil diperbarui!')
        getKategori()
        closeEditModal()
      } else {
        return res.json().then(errorData => {
          throw new Error(errorData.message || 'Gagal memperbarui kategori.')
        })
      }
    })
    .catch(err => {
      console.error('Error:', err)
      alert(err.message)
    })
}

function closeEditModal() {
  showEditModal.value = false
  selectedFile.value = null
  imagePreview.value = null
}

// Tambahkan di dalam <script setup>
const currentPage = ref(1)
const itemsPerPage = 5

const paginatedKategori = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage
  const end = start + itemsPerPage
  return kategoriList.value.slice(start, end)
})

const totalPages = computed(() => {
  return Math.ceil(kategoriList.value.length / itemsPerPage)
})

function goToPage(page) {
  if (page >= 1 && page <= totalPages.value) {
    currentPage.value = page
  }
}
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

/* === Ikon Keranjang — Shopee Style ✅ */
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
  color: #1677ff;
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

.main-content h2 {
  font-size: 26px;
  font-weight: 700;
  color: #1f2937;
  margin: 0 0 24px 0;
}

/* === Grid Kategori === */
.category-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 20px;
}

.category-card {
  background: white;
  border-radius: 12px;
  padding: 16px;
  text-align: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  border: 1px solid #f1f5f9;
  transition: all 0.2s ease;
}

.category-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.category-card img {
  width: 100%;
  height: 120px;
  object-fit: cover;
  border-radius: 8px;
  margin-bottom: 12px;
  background: #f8fafc;
}

.category-card h3 {
  font-size: 15px;
  font-weight: 600;
  margin: 8px 0;
  color: #1e293b;
  min-height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.actions {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-top: 12px;
}

.actions button {
  padding: 5px 10px;
  font-size: 12px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 500;
  transition: background-color 0.2s;
}

.actions button:first-child {
  background: #1677ff;
  color: white;
}

.actions button:first-child:hover {
  background: #096dd9;
}

.actions button.delete {
  background: #dc3545;
  color: white;
}

.actions button.delete:hover {
  background: #c82333;
}

.add-new {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-decoration: none;
  color: #64748b;
  border: 2px dashed #cbd5e1;
  border-radius: 12px;
  height: 180px;
  transition: all 0.2s ease;
}

.add-new:hover {
  background: #f0f8ff;
  border-color: #1677ff;
  color: #1677ff;
}

.add-icon {
  font-size: 32px;
  font-weight: bold;
  margin-bottom: 8px;
}

.mt-6 {
  margin-top: 1.5rem;
}

.pagination-controls button {
  font-size: 14px;
  font-weight: 500;
  transition: all 0.2s ease;
  cursor: pointer;
}
</style>