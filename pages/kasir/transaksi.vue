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

    <!-- Layout Utama -->
    <div class="app-layout">
      <!-- Sidebar -->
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
        <!-- Judul halaman -->
        <h2 class="mb-6">Invoice Penjualan</h2>

        <!-- Jika tidak ada transaksi -->
        <div v-if="!transaction" class="empty-state-card">
          <p class="text-gray-500 text-center py-8">Belum ada transaksi untuk ditampilkan.</p>
          <div class="text-center">
            <button @click="goToKeranjang" class="btn btn-secondary">Kembali ke Keranjang</button>
          </div>
        </div>

        <!-- Jika ada transaksi -->
        <div v-else class="invoice-container">
          <div class="invoice-header">
            <div class="invoice-logo">
              <img src="/logo.png" alt="Logo SMK" class="logo-img" />
            </div>
            <div class="invoice-title">
              <h3>Invoice Penjualan</h3>
            </div>
            <div class="invoice-actions">
              <div class="user-info">
                <span>{{ userName }}</span>
              </div>
            </div>
          </div>

          <div class="invoice-details">
            <div class="detail-row">
              <label>Tanggal</label>
              <span>: {{ transaction.date }}</span>
            </div>
            <div class="detail-row">
              <label>Kasir</label>
              <span>: {{ transaction.cashier }}</span>
            </div>
            <div class="detail-row">
              <label>Pembayaran</label>
              <span>: <strong>{{ transaction.payment }}</strong></span>
            </div>
          </div>

          <!-- Tabel Produk -->
          <div class="invoice-table">
            <table>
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
                <tr v-for="(item, index) in transaction.items" :key="index">
                  <td>{{ index + 1 }}</td>
                  <td>{{ item.nama_produk }}</td>
                  <td>{{ item.quantity }}</td>
                  <td>{{ formatRupiah(item.harga_jual) }}</td>
                  <td>{{ formatRupiah(item.total) }}</td>
                </tr>
              </tbody>
            </table>
          </div>

          <!-- Ringkasan Total -->
          <div class="invoice-summary">
            <div class="summary-row">
              <span>Grand Total:</span>
              <span>{{ formatRupiah(transaction.grandTotal) }}</span>
            </div>
            <div class="summary-row">
              <span>Total Keuntungan:</span>
              <span class="positive">{{ formatRupiah(totalKeuntungan) }}</span>
            </div>
            <div class="summary-row">
              <span>Tunai:</span>
              <input
                v-model.number="cashPayment"
                type="number"
                min="0"
                class="cash-input"
                placeholder="Masukkan jumlah tunai"
              />
            </div>
            <!-- ✅ PESAN ERROR JIKA TUNAI KURANG -->
            <div v-if="cashPayment < transaction.grandTotal" class="text-red-500 text-sm mt-1">
              ⚠ Tunai harus ≥ {{ formatRupiah(transaction.grandTotal) }}
            </div>
            <div v-if="cashPayment > 0" class="summary-row">
              <span>Kembali:</span>
              <span :class="{ positive: changeAmount > 0 }">{{ formatRupiah(changeAmount) }}</span>
            </div>
          </div>

          <!-- ✅ TOMBOL KONFIRMASI DI BAWAH CARD INVOICE -->
          <div class="invoice-actions-bottom">
            <button
              @click="printInvoice"
              :disabled="!canPrint"
              class="btn btn-primary"
            >
              Konfirmasi
            </button>
          </div>
        </div>
      </main>
    </div>

    <!-- Modal Cetak Struk -->
    <div v-if="showPrintModal" class="modal-overlay">
      <div class="modal-content">
        <h3 class="text-center font-bold mb-3">Struk Pembayaran</h3>
        <div class="struk-content">
          <div class="struk-header">
            <h4>Kasir SMK Negeri 71</h4>
            <p>Jl. Dr. KRT Radjiman Widyodiningrat, Jatinegara, Kec. Cakung, Kota Jakarta Timur</p>
            <p>Tanggal: {{ transaction?.date }}</p>
            <p>Kasir: {{ transaction?.cashier }}</p>
          </div>
          <div class="struk-items">
            <div v-for="(item, index) in transaction?.items" :key="index" class="struk-item">
              <div class="item-row">
                <span>{{ item.nama_produk }}</span>
                <span>{{ item.quantity }} × {{ formatRupiah(item.harga_jual) }} = {{ formatRupiah(item.total) }}</span>
              </div>
            </div>
          </div>
          <div class="struk-summary">
            <div class="summary-row">
              <span>Grand Total</span>
              <span>{{ formatRupiah(transaction?.grandTotal) }}</span>
            </div>
            <div class="summary-row">
              <span>Tunai</span>
              <span>{{ formatRupiah(cashPayment) }}</span>
            </div>
            <div class="summary-row">
              <span>Kembali</span>
              <span>{{ formatRupiah(changeAmount) }}</span>
            </div>
          </div>
          <div class="struk-footer">
            <p>TERIMA KASIH ATAS KUNJUNGANNYA</p>
          </div>
        </div>
        <div class="flex justify-center mt-4">
          <!-- ✅ Tombol Print -->
          <button @click="downloadStruk" class="btn-close">Print</button>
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
  if (path === '/kasir') {
    return route.path === path
  }
  return route.path.startsWith(path)
}

const transaction = ref(null)
const cashPayment = ref(0)
const showPrintModal = ref(false)

const userName = ref('Kasir')
const userAvatar = ref('/logo.png')

const userDropdown = ref(null)
const showDropdown = ref(false)

onMounted(() => {
  loadUserProfile()
  loadLastTransaction()
  document.addEventListener('click', clickOutside)
})

onUnmounted(() => {
  document.removeEventListener('click', clickOutside)
})

function clickOutside(e) {
  if (showDropdown.value && userDropdown.value && !userDropdown.value.contains(e.target)) {
    showDropdown.value = false
  }
}

function toggleDropdown() {
  showDropdown.value = !showDropdown.value
}

function goToProfile() {
  showDropdown.value = false
  router.push('/kasir/profile')
}

function goToKeranjang() {
  router.push('/kasir/keranjang')
}

function logout() {
  showDropdown.value = false
  localStorage.clear()
  router.push('/')
}

// ✅ DIPERBAIKI: gunakan backtick (`) untuk template literal
function resolveImageUrl(path) {
  if (!path) return '/placeholder.png'
  if (path.startsWith('http')) return path
  return `http://localhost:8000/storage/${path}`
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

function loadLastTransaction() {
  try {
    const saved = localStorage.getItem('transactions')
    if (!saved) {
      transaction.value = null
      return
    }
    const history = JSON.parse(saved)
    if (Array.isArray(history) && history.length > 0) {
      transaction.value = history[history.length - 1]
    } else {
      transaction.value = null
    }
  } catch (err) {
    console.error('Error loading transactions:', err)
    transaction.value = null
  }
}

// ✅ FORMAT RP SESUAI STANDAR INDONESIA: Rp 40.000
function formatRupiah(angka) {
  if (angka == null) angka = 0
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0
  }).format(angka)
}

function calculateTotalProfit(items) {
  if (!items || items.length === 0) return 0
  return items.reduce((total, item) => {
    const profitPerItem = (item.harga_jual - (item.modal || 0)) * item.quantity
    return total + profitPerItem
  }, 0)
}

const totalKeuntungan = computed(() => {
  return calculateTotalProfit(transaction.value?.items || [])
})

async function sendToDatabase() {
  if (!transaction.value) return

  const today = new Date().toISOString().split('T')[0]

  let shortDetail = ""
  if (transaction.value.items && transaction.value.items.length > 0) {
    const productNames = transaction.value.items.map(item => item.nama_produk).join(", ")
    shortDetail = `Produk: ${productNames.substring(0, 200)}...`
  }

  const totalHargaStr = String(transaction.value.grandTotal)
  const totalKeuntunganStr = String(totalKeuntungan.value)
  const firstProductId = transaction.value.items.length > 0 ? String(transaction.value.items[0].id) : null

  const payload = {
    tanggal_pembelian: today,
    total_harga: totalHargaStr,
    total_keuntungan: totalKeuntunganStr,
    fid_admin: "30",
    fid_produk: firstProductId,
    detail: shortDetail
  }

  try {
    const response = await fetch('http://localhost:8000/api/transaksi', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json'
      },
      body: JSON.stringify(payload)
    })

    const data = await response.json()
    if (!data.success) {
      alert('Gagal simpan ke database: ' + (data.message || 'Unknown error'))
    } else {
      alert('✅ Data berhasil disimpan ke database!')
    }
  } catch (err) {
    console.error('Error kirim ke database:', err)
    alert('❌ Pastikan Laravel berjalan di port 8000.')
  }
}

// ✅ VALIDASI TUNAI SEBELUM KONFIRMASI
function printInvoice() {
  if (!transaction.value) {
    alert('Tidak ada transaksi untuk dicetak.')
    return
  }

  if (cashPayment.value < transaction.value.grandTotal) {
    alert('Jumlah tunai tidak mencukupi!')
    return
  }

  sendToDatabase()
  showPrintModal.value = true
}

// ✅ DOWNLOAD STRUK + SIMPAN KE LOCALSTORAGE UNTUK LAPORAN
async function downloadStruk() {
  if (!transaction.value) return

  // ✅ SIMPAN DATA LENGKAP KE LOCALSTORAGE
  const newRecord = {
    id: Date.now(),
    date: transaction.value.date,
    cashier: userName.value,
    payment: 'Tunai',
    grandTotal: transaction.value.grandTotal,
    items: transaction.value.items,
    cashPaid: cashPayment.value,
    change: Math.max(0, cashPayment.value - transaction.value.grandTotal)
  }

  const saved = localStorage.getItem('transactions') || '[]'
  const history = JSON.parse(saved)
  history.push(newRecord)
  localStorage.setItem('transactions', JSON.stringify(history))

  await nextTick()

  const modal = document.querySelector('.modal-content')
  if (!modal) {
    alert('Gagal membuat struk. Coba lagi.')
    showPrintModal.value = false
    router.push('/kasir/laporan')
    return
  }

  try {
    const canvas = await html2canvas(modal, {
      useCORS: true,
      scale: 2,
      backgroundColor: '#ffffff',
      width: modal.offsetWidth,
      height: modal.offsetHeight
    })

    const link = document.createElement('a')
    const datePart = transaction.value.date?.replace(/\D/g, '') || Date.now()
    link.download = `struk_${datePart}.png`
    link.href = canvas.toDataURL('image/png')
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)

    // ✅ RESET SEMUA DATA SETELAH PRINT
    localStorage.removeItem('cart')

    showPrintModal.value = false
    router.push('/kasir/laporan')
  } catch (err) {
    console.error('Error download struk:', err)
    alert('Gagal mengunduh struk. Pastikan koneksi stabil.')
    showPrintModal.value = false
    router.push('/kasir/laporan')
  }
}

// ✅ TOMBOL HANYA AKTIF JIKA TUNAI CUKUP
const canPrint = computed(() => {
  return !!transaction.value && 
         cashPayment.value >= (transaction.value.grandTotal || 0) &&
         cashPayment.value > 0
})

const changeAmount = computed(() => {
  return Math.max(0, cashPayment.value - (transaction.value?.grandTotal || 0))
})
</script>

<style scoped>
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

.btn-primary:hover:not(:disabled) {
  background: #096dd9;
  transform: translateY(-1px);
}

.btn-primary:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.invoice-container {
  background: white;
  border-radius: 12px;
  padding: 28px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  margin-bottom: 24px;
}

.invoice-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 28px;
}

.invoice-logo img {
  width: 44px;
  height: 44px;
  border-radius: 8px;
}

.invoice-title h3 {
  font-size: 22px;
  font-weight: 700;
  color: #1f2937;
}

.invoice-details {
  background: #f9fbff;
  border-radius: 10px;
  padding: 20px;
  margin-bottom: 28px;
  border: 1px solid #edf2ff;
}

.detail-row {
  display: flex;
  margin-bottom: 12px;
  font-size: 15px;
}

.detail-row label {
  width: 110px;
  font-weight: 600;
  color: #374151;
}

.detail-row span {
  flex: 1;
  color: #4b5563;
}

.invoice-table {
  border-radius: 10px;
  overflow: hidden;
  margin-bottom: 28px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.invoice-table table {
  width: 100%;
  border-collapse: collapse;
}

.invoice-table th,
.invoice-table td {
  padding: 14px 16px;
  text-align: left;
  font-size: 14px;
}

.invoice-table th {
  background: #f8fafc;
  font-weight: 600;
  color: #374151;
  border-bottom: 1px solid #e2e8f0;
}

.invoice-table td {
  border-bottom: 1px solid #f1f5f9;
  color: #4b5563;
}

.invoice-table tr:last-child td {
  border-bottom: none;
}

.invoice-summary {
  background: #f8fafc;
  border-radius: 10px;
  padding: 20px;
  border: 1px solid #e2e8f0;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  padding: 10px 0;
  font-size: 15px;
}

.summary-row span:first-child {
  font-weight: 600;
  color: #374151;
}

.summary-row span:last-child {
  font-weight: 600;
  color: #1677ff;
}

.cash-input {
  width: 100%;
  max-width: 120px;
  padding: 10px 14px;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  font-size: 15px;
  background: white;
  transition: border-color 0.2s;
}

.cash-input:focus {
  outline: none;
  border-color: #1677ff;
  box-shadow: 0 0 0 3px rgba(22, 119, 255, 0.15);
}

.positive {
  color: #1677ff;
  font-weight: 600;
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

.empty-state-card {
  background: white;
  border-radius: 12px;
  padding: 32px;
  text-align: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
}

/* ✅ CSS TAMBAHAN UNTUK TOMBOL BAWAH */
.invoice-actions-bottom {
  display: flex;
  justify-content: center;
  margin-top: 24px;
}

.invoice-actions-bottom .btn-primary {
  width: 100%;
  max-width: 300px;
}
</style>