<template>
  <div class="min-h-screen bg-gray-50 p-6 flex justify-center">
    <div class="w-full max-w-3xl">
      
      <div class="mb-6 text-center">
        <h1 class="text-2xl font-bold text-gray-900">Profil Saya</h1>
        <p class="text-sm text-gray-500">Kelola informasi akun Anda</p>
      </div>

      <div class="bg-white rounded-xl shadow-sm border border-gray-200 p-6">
        
        <!-- Profil -->
        <div class="flex items-center space-x-6 mb-8">
          <div class="relative">
            <img
              v-if="previewImage"
              :src="previewImage"
              alt="Foto Profil"
              class="w-20 h-20 rounded-full object-cover border-2 border-gray-200"
            />

            <div
              v-else
              class="w-20 h-20 rounded-full bg-blue-100 flex items-center justify-center text-blue-800 font-bold text-lg border-2 border-gray-200"
            >
              {{ profile.username?.charAt(0).toUpperCase() || 'A' }}
            </div>
          </div>

          <div>
            <h2 class="text-xl font-bold text-gray-900">{{ profile.username }}</h2>
            <p class="text-sm text-gray-600">{{ profile.email }}</p>
            <span class="inline-block mt-1 px-2 py-1 text-xs font-medium rounded-full bg-blue-100 text-blue-800">
              {{ profile.level }}
            </span>
          </div>
        </div>

        <!-- FORM -->
        <form @submit.prevent="saveProfile" class="space-y-5">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">Foto Profil</label>
            <input
              type="file"
              accept="image/*"
              @change="handleImageUpload"
              class="block w-full text-sm text-gray-500 file:mr-4 file:py-2 file:px-4 
                     file:rounded-lg file:border-0 file:text-sm file:font-medium 
                     file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100"
            />
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Email</label>
              <input
                v-model="form.email"
                type="email"
                class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 
                       focus:ring-blue-500 focus:border-blue-500 outline-none"
                required
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Username</label>
              <input
                v-model="form.username"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 
                       focus:ring-blue-500 focus:border-blue-500 outline-none"
                required
              />
            </div>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Password Baru</label>
            <input
              v-model="form.password"
              type="password"
              placeholder="Kosongkan jika tidak ingin mengubah"
              class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 
                     focus:ring-blue-500 focus:border-blue-500 outline-none"
            />
            <p class="mt-1 text-xs text-gray-500">Password minimal 8 karakter.</p>
          </div>

          <div class="flex space-x-3 pt-4">
            <button
              type="submit"
              class="px-5 py-2.5 bg-blue-600 text-white font-medium rounded-lg 
                     hover:bg-blue-700 transition shadow-sm"
            >
              Simpan Perubahan
            </button>

            <router-link
              to="/kasir"
              class="px-5 py-2.5 bg-gray-100 text-gray-700 font-medium rounded-lg 
                     hover:bg-gray-200 transition"
            >
              Kembali ke Beranda
            </router-link>
          </div>
        </form>

      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const profile = ref({})
const form = ref({
  email: '',
  username: '',
  password: '',
})
let imageFile = null

// Preview gambar: jika data URL, tampilkan langsung; jika path, tambahkan base URL
const previewImage = computed(() => {
  if (!profile.value.gambar) return null

  if (profile.value.gambar.startsWith('data:image/')) {
    return profile.value.gambar // dari upload preview
  }

  // Asumsi backend kembalikan path relatif seperti: avatars/abc.jpg
  return `http://localhost:8000/storage/${profile.value.gambar}`
})

const fetchProfile = async () => {
  try {
    const userId = localStorage.getItem('user_id')
    if (!userId) throw new Error('User ID tidak ditemukan')

    const response = await fetch(`http://localhost:8000/api/admin/${userId}`)
    if (!response.ok) throw new Error('Gagal mengambil data profil')

    const data = await response.json()
    
    profile.value = data
    form.value.email = data.email
    form.value.username = data.username
    form.value.password = ''
  } catch (err) {
    console.error('Gagal memuat profil:', err)
    alert('Sesi Anda telah berakhir. Silakan login ulang.')
    localStorage.clear()
    router.push('/')
  }
}

const handleImageUpload = (e) => {
  const file = e.target.files[0]
  if (!file) return

  imageFile = file

  const reader = new FileReader()
  reader.onload = (event) => {
    // Simpan data URL ke profile untuk preview saja
    profile.value.gambar = event.target.result
  }
  reader.readAsDataURL(file)
}

const saveProfile = async () => {
  try {
    const userId = localStorage.getItem('user_id')
    if (!userId) throw new Error('User tidak terautentikasi')

    const formData = new FormData()
    formData.append('email', form.value.email)
    formData.append('username', form.value.username)
    if (form.value.password) {
      formData.append('password', form.value.password)
    }
    if (imageFile) {
      formData.append('gambar', imageFile)
    }

    const response = await fetch(`http://localhost:8000/api/admin/${userId}`, {
      method: 'POST',
      body: formData,
      // Tidak perlu header khusus jika tidak dipakai backend
    })

    if (!response.ok) {
      const errData = await response.json().catch(() => ({}))
      throw new Error(errData.message || 'Gagal menyimpan profil')
    }

    alert('Profil berhasil diperbarui!')

    // ⭐ PERBAIKAN UTAMA: update localStorage DARI DATA BARU DARI SERVER
    await fetchProfile() // ini akan isi profile.value.gambar dengan path file (bukan data URL)

    // Simpan ke localStorage hanya jika ada gambar dari server (bukan data URL)
    if (profile.value.gambar && !profile.value.gambar.startsWith('data:image/')) {
      localStorage.setItem('user_avatar', profile.value.gambar)
    } else if (!profile.value.gambar) {
      localStorage.removeItem('user_avatar')
    }

    // Opsional: update username juga
    if (profile.value.username) {
      localStorage.setItem('user_name', profile.value.username)
    }
  } catch (err) {
    console.error('Error menyimpan profil:', err)
    alert(err.message || 'Terjadi kesalahan. Silakan coba lagi.')
  }
}

onMounted(() => {
  const userId = localStorage.getItem('user_id')
  const role = localStorage.getItem('user_role')

  if (!userId || role !== 'kasir') {
    alert('Silakan login terlebih dahulu.')
    localStorage.clear()
    router.push('/')
    return
  }

  fetchProfile()
})
</script>