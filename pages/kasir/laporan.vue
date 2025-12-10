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

    <div class="app-layout">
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
              <path v-if="item.icon === 'folder'" d="M5 8h14V6H5v2z"/>
              <path v-if="item.icon === 'folder'" d="M5 8v10c0 1.1.9 2 2 2h10c1.1 0 2-.9 2-2V8H5z"/>
              <path v-if="item.icon === 'produk'" d="M9 17H5c-1.1 0-2-.9-2-2V9c0-1.1.9-2 2-2h4m14 12v-2M9 17v-2m14 2H9M9 7h14v2H9V7z"/>
              <rect v-if="item.icon === 'transaksi'" x="2" y="5" width="20" height="14" rx="2" ry="2"/>
              <path v-if="item.icon === 'transaksi'" d="M6 10h12v4H6z"/>
              <path v-if="item.icon === 'laporan'" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9M9 9a2 2 0 00-2-2H5a2 2 0 00-2 2v6h8z"/>
              <path v-if="item.icon === 'laporan'" d="M15 19h2a2 2 0 002-2v-6a2 2 0 00-2-2h-2M15 9h2M15 9a2 2 0 00-2-2H9a2 2 0 00-2 2v6h8z"/>
            </svg>
            <span>{{ item.label }}</span>
          </router-link>
        </nav>
      </aside>

      <main class="main-content">
        <div class="flex justify-between items-center mb-6">
          <h2>Riwayat Transaksi</h2>
          <div class="flex gap-2">
            <button @click="refreshAll" class="btn-refresh">
              <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" viewBox="0 0 16 16">
                <path d="M8 3a5 5 0 1 0 5 5H3a5 5 0 0 0 0-10h1A1 1 0 0 1 5 1v1a4 4 0 0 1 8 0v1a1 1 0 0 1-1-1H3a1 1 0 0 1-1-1V1a1 1 0 0 1 1-1h7a1 1 0 0 1 1 1v3z"/>
                <path d="M3 6a1 1 0 0 1 1-1h8a1 1 0 0 1 1 1v3a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V6z"/>
              </svg>
              Refresh
            </button>
          </div>
        </div>

        <!-- Filter -->
        <div class="filter-section mb-6">
          <div class="flex gap-4">
            <div>
              <label class="block text-sm font-medium mb-1">Tanggal Mulai</label>
              <input
                v-model="startDate"
                type="date"
                class="w-full px-3 py-2 border border-gray-300 rounded-lg"
              />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Tanggal Akhir</label>
              <input
                v-model="endDate"
                type="date"
                class="w-full px-3 py-2 border border-gray-300 rounded-lg"
              />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Metode Pembayaran</label>
              <select
                v-model="paymentFilter"
                class="w-full px-3 py-2 border border-gray-300 rounded-lg"
              >
                <option value="">Semua</option>
                <option value="tunai">Tunai</option>
                <!-- Tambahkan opsi lain di sini jika ada (misal: "qris", "transfer") -->
              </select>
            </div>
            <div class="flex items-end">
              <button @click="applyFilters" class="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">
                Terapkan
              </button>
            </div>
          </div>
        </div>

        <!-- Daftar Transaksi -->
        <div class="transaction-list">
          <div v-for="trans in filteredTransactions" :key="trans.id || trans.date" class="transaction-item">
            <div class="transaction-header">
              <div class="transaction-info">
                <div class="info-row">
                  <span class="label">Tanggal:</span>
                  <span class="value">{{ trans.date }}</span>
                </div>
                <div class="info-row">
                  <span class="label">Kasir:</span>
                  <span class="value">{{ trans.cashier }}</span>
                </div>
                <div class="info-row">
                  <span class="label">Pembayaran:</span>
                  <span class="value">{{ trans.payment }}</span>
                </div>
                <div class="info-row">
                  <span class="label">Total:</span>
                  <span class="value">{{ formatRupiah(trans.grandTotal) }}</span>
                </div>
              </div>
              <div class="transaction-actions">
                <button @click="viewInvoice(trans)" class="btn-action">Lihat Struk</button>
                <button @click="downloadStruk(trans)" class="btn-action download">Download Struk</button>
              </div>
            </div>

            <div v-if="trans.items && trans.items.length > 0" class="transaction-details">
              <table class="detail-table">
                <thead>
                  <tr>
                    <th>No</th>
                    <th>Produk</th>
                    <th>Qty</th>
                    <th>Harga</th>
                    <th>Subtotal</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(item, idx) in trans.items" :key="idx">
                    <td>{{ idx + 1 }}</td>
                    <td>{{ item.nama_produk }}</td>
                    <td>{{ item.quantity }}</td>
                    <td>{{ formatRupiah(item.harga_jual) }}</td>
                    <td>{{ formatRupiah(item.total) }}</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </main>
    </div>

    <!-- Modal Struk -->
    <div v-if="showInvoiceModal" class="modal-overlay" @click.self="closeInvoiceModal">
      <div class="modal-content">
        <h3 class="text-center font-bold mb-3">Struk Pembayaran</h3>
        <div class="struk-content">
          <div class="struk-header">
            <h4>Kasir SMK Negeri 71</h4>
            <p>Jl. Dr. KRT Radjiman Widyodiningrat, Jatinegara, Kec. Cakung, Kota Jakarta Timur</p>
            <p>Tanggal: {{ currentInvoice.date }}</p>
            <p>Kasir: {{ currentInvoice.cashier }}</p>
          </div>

          <div class="struk-items">
            <div v-for="(item, idx) in currentInvoice.items" :key="idx" class="struk-item">
              <div class="item-row">
                <span>{{ item.nama_produk }}</span>
                <span>{{ item.quantity }} × {{ formatRupiah(item.harga_jual) }} = {{ formatRupiah(item.total) }}</span>
              </div>
            </div>
          </div>

          <div class="struk-summary">
            <div class="summary-row">
              <span>Grand Total</span>
              <span>{{ formatRupiah(currentInvoice.grandTotal) }}</span>
            </div>
            <div v-if="currentInvoice.payment === 'Tunai'" class="summary-row">
              <span>Tunai</span>
              <span>{{ formatRupiah(currentInvoice.cashPaid) }}</span>
            </div>
            <div v-if="currentInvoice.payment === 'Tunai'" class="summary-row">
              <span>Kembali</span>
              <span>{{ formatRupiah(currentInvoice.change) }}</span>
            </div>
          </div>

          <div class="struk-footer">
            <p>TERIMA KASIH ATAS KUNJUNGANNYA</p>
          </div>
        </div>
        <div class="flex justify-center mt-4">
          <button @click="closeInvoiceModal" class="btn-close">Tutup</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import html2canvas from 'html2canvas'

const router = useRouter()
const route = useRoute()

const menuItems = [
  { path: '/kasir', label: 'Kategori', icon: 'folder', exact: true },
  { path: '/kasir/produk', label: 'Produk', icon: 'produk', exact: true },
  { path: '/kasir/transaksi', label: 'Transaksi', icon: 'transaksi', exact: false },
  { path: '/kasir/laporan', label: 'Laporan', icon: 'laporan', exact: false }
]

function isActive(path) {
  if (path === '/kasir') return route.path === path
  return route.path.startsWith(path)
}

// State
const transactions = ref([])
const currentInvoice = ref({})
const showInvoiceModal = ref(false)

// Filter
const startDate = ref('')
const endDate = ref('')
const paymentFilter = ref('')

// User
const userName = ref('Kasir')
const userAvatar = ref('/logo.png')
const showDropdown = ref(false)
const userDropdown = ref(null)

onMounted(() => {
  loadUserProfile()
  loadTransactions()
  document.addEventListener('click', clickOutside)
})

onUnmounted(() => {
  document.removeEventListener('click', clickOutside)
})

// === USER ===
function resolveImageUrl(path) {
  if (!path) return '/placeholder.png'
  if (path.startsWith('http')) return path
  return `http://localhost:8000/storage/${path}`
}

function loadUserProfile() {
  const name = localStorage.getItem('user_name') || 'Kasir'
  const avatarPath = localStorage.getItem('user_avatar')
  userName.value = name
  userAvatar.value = avatarPath ? resolveImageUrl(avatarPath) : '/login.png'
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
  localStorage.clear()
  router.push('/')
}

// === PARSING TANGGAL (untuk filter) ===
function parseDateString(dateStr) {
  if (!dateStr) return null

  const regex = /(\d{1,2})\s+([A-Za-z]+)\s+(\d{4})/
  const match = dateStr.match(regex)

  if (match) {
    const day = parseInt(match[1])
    const monthName = match[2].toLowerCase()
    const year = parseInt(match[3])

    const monthMap = {
      'januari': 0, 'februari': 1, 'maret': 2, 'april': 3, 'mei': 4, 'juni': 5,
      'juli': 6, 'agustus': 7, 'september': 8, 'oktober': 9, 'november': 10, 'desember': 11
    }

    const month = monthMap[monthName] !== undefined ? monthMap[monthName] : 0
    return new Date(year, month, day)
  }

  return new Date(dateStr)
}

// === LOAD & FILTER TRANSAKSI ===
function loadTransactions() {
  try {
    const raw = localStorage.getItem('transactions') || '[]'
    const history = JSON.parse(raw)
    let filtered = [...history]

    // Filter berdasarkan rentang tanggal
    if (startDate.value || endDate.value) {
      filtered = filtered.filter(t => {
        const transDate = parseDateString(t.date)
        if (!transDate) return false

        let inRange = true
        if (startDate.value) {
          const start = new Date(startDate.value).setHours(0, 0, 0, 0)
          inRange = inRange && transDate.getTime() >= start
        }
        if (endDate.value) {
          const end = new Date(endDate.value).setHours(23, 59, 59, 999)
          inRange = inRange && transDate.getTime() <= end
        }
        return inRange
      })
    }

    // Filter metode pembayaran
    if (paymentFilter.value) {
      filtered = filtered.filter(t =>
        t.payment && t.payment.toLowerCase().includes(paymentFilter.value)
      )
    }

    // ✅ SORTING: gunakan `id` (timestamp) — terbaru di atas
    filtered.sort((a, b) => {
      const idA = a.id ?? 0
      const idB = b.id ?? 0
      return idB - idA
    })

    transactions.value = filtered
  } catch (e) {
    console.error('Gagal memuat transaksi:', e)
    transactions.value = []
  }
}

function applyFilters() {
  loadTransactions()
}

function refreshAll() {
  startDate.value = ''
  endDate.value = ''
  paymentFilter.value = ''
  loadTransactions()
}

// === MODAL ===
function viewInvoice(transaction) {
  currentInvoice.value = { ...transaction }
  showInvoiceModal.value = true
}

function closeInvoiceModal() {
  showInvoiceModal.value = false
}

// === DOWNLOAD ===
async function downloadStruk(transaction) {
  currentInvoice.value = { ...transaction }
  showInvoiceModal.value = true
  await nextTick()

  const el = document.querySelector('.modal-content')
  if (!el) {
    alert('Gagal membuat struk.')
    return
  }

  try {
    const canvas = await html2canvas(el, {
      useCORS: true,
      scale: 2,
      backgroundColor: '#ffffff'
    })

    const link = document.createElement('a')
    link.href = canvas.toDataURL('image/png')
    const datePart = transaction.date?.replace(/\D/g, '').slice(0, 8) || 'unknown'
    link.download = `struk-${transaction.id || datePart}.png`
    link.click()
    showInvoiceModal.value = false
  } catch (err) {
    console.error('Error download struk:', err)
    alert('Gagal mengunduh struk.')
    showInvoiceModal.value = false
  }
}

// === FORMAT ===
function formatRupiah(angka) {
  if (angka == null) angka = 0
  return 'Rp ' + angka.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.')
}

const filteredTransactions = computed(() => {
  return transactions.value
})
</script>

<style scoped>
/* ... (CSS tetap persis seperti yang Anda kirimkan) ... */
.kasir-app {
  min-height: 100vh;
  background: #f5f7fa;
  display: flex;
  flex-direction: column;
}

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

.main-content h2 {
  margin-top: 0;
  font-size: 26px;
  font-weight: 700;
  color: #1f2937;
  margin-bottom: 24px;
}

.btn-refresh {
  display: flex;
  align-items: center;
  gap: 6px;
  background: white;
  color: #1677ff;
  border: 1px solid #d1e0ff;
  padding: 8px 16px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-refresh:hover {
  background: #f0f8ff;
  border-color: #1677ff;
  transform: translateY(-1px);
  box-shadow: 0 2px 6px rgba(22, 119, 255, 0.1);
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

.btn-action {
  background: #f0f9ff;
  color: #1677ff;
  border: 1px solid #bee1ff;
  padding: 6px 12px;
  border-radius: 6px;
  font-size: 13px;
  font-weight: 500;
  transition: all 0.2s ease;
  cursor: pointer;
  min-width: auto;
}

.btn-action:hover {
  background: #e6f4ff;
  border-color: #1677ff;
  transform: translateY(-1px);
}

.btn-action.download {
  background: #fff;
  color: #6c757d;
  border: 1px solid #ddd;
}

.btn-action.download:hover {
  background: #f8f9fa;
  border-color: #ccc;
  color: #5a6268;
}

.filter-section {
  background: white;
  border-radius: 10px;
  padding: 20px;
  margin-bottom: 24px;
  border: 1px solid #edf2ff;
}

.transaction-list {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
}

.transaction-item {
  padding: 16px 0;
  border-bottom: 1px solid #f1f5f9;
}

.transaction-item:last-child {
  border-bottom: none;
}

.transaction-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 16px;
}

.transaction-info {
  flex: 1;
}

.info-row {
  display: flex;
  margin-bottom: 8px;
  font-size: 14px;
}

.label {
  font-weight: 600;
  color: #374151;
  width: 100px;
}

.value {
  color: #4b5563;
}

.transaction-actions {
  display: flex;
  align-items: flex-start;
}

.detail-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 12px;
}

.detail-table th,
.detail-table td {
  padding: 10px 12px;
  text-align: left;
  font-size: 14px;
}

.detail-table th {
  background: #f8fafc;
  font-weight: 600;
  color: #374151;
  border-bottom: 1px solid #e2e8f0;
}

.detail-table td {
  border-bottom: 1px solid #f1f5f9;
  color: #4b5563;
}

.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 2000;
}

.modal-content {
  background: white;
  padding: 24px;
  border-radius: 12px;
  width: 90%;
  max-width: 400px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.struk-content {
  font-family: 'Courier New', monospace;
  font-size: 14px;
  line-height: 1.6;
  text-align: center;
  padding: 20px;
  background: #f8fafc;
  border-radius: 10px;
  box-shadow: inset 0 0 5px rgba(0,0,0,0.05);
}

.struk-header h4 {
  font-size: 20px;
  font-weight: 700;
  margin: 0 0 12px;
  color: #1677ff;
}

.struk-header p {
  font-size: 13px;
  margin: 5px 0;
  color: #4b5563;
}

.struk-items {
  margin: 20px 0;
  text-align: left;
}

.item-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
  font-size: 14px;
}

.struk-summary {
  margin: 20px 0;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  padding: 8px 0;
  font-weight: 600;
  color: #1677ff;
}

.struk-footer {
  text-align: center;
  font-weight: bold;
  margin-top: 20px;
  color: #1677ff;
}

.btn-close {
  background: #1677ff;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  font-size: 15px;
  transition: background 0.2s;
}

.btn-close:hover {
  background: #096dd9;
}
</style>