<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-50 flex items-center justify-center p-4">
    <div class="w-full max-w-6xl bg-white rounded-xl shadow-lg overflow-hidden flex flex-col md:flex-row">
      
      <!-- BAGIAN KIRI: FORM -->
      <div class="w-full md:w-1/2 p-8 md:p-10 space-y-6">
        <div>
          <h2 class="text-2xl font-bold text-gray-900">Daftar Akun Kasir</h2>
          <p class="text-sm text-gray-500 mt-1">Isi data untuk mendaftar sebagai kasir</p>
        </div>

        <form @submit.prevent="register" class="space-y-5">
          <!-- Foto Profil -->
          <div class="flex flex-col items-center">
            <div class="w-24 h-24 rounded-full bg-gray-100 flex items-center justify-center overflow-hidden border-2 border-dashed border-gray-300">
              <img
                v-if="form.profileImage"
                :src="form.profileImage"
                alt="Foto Profil"
                class="w-full h-full object-cover"
              />
              <span v-else class="text-gray-400 text-2xl">👤</span>
            </div>
            <label
              for="profile-upload"
              class="mt-3 text-sm text-blue-600 font-medium cursor-pointer hover:text-blue-800"
            >
              Unggah Foto Profil
            </label>
            <input
              id="profile-upload"
              type="file"
              accept="image/*"
              class="hidden"
              @change="handleImageUpload"
            />
          </div>

          <!-- Email -->
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Email</label>
            <input
              v-model="form.email"
              type="email"
              required
              class="w-full px-4 py-2.5 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition"
            />
          </div>

          <!-- Username -->
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Username</label>
            <input
              v-model="form.username"
              type="text"
              required
              class="w-full px-4 py-2.5 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition"
            />
          </div>

          <!-- Password -->
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Password</label>
            <input
              v-model="form.password"
              type="password"
              minlength="5"
              required
              class="w-full px-4 py-2.5 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition"
            />
            <p class="text-xs text-gray-500 mt-1">Minimal 5 karakter</p>
          </div>

          <!-- Status (Read-only) -->
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Peran</label>
            <div class="w-full px-4 py-2.5 bg-gray-50 border border-gray-300 rounded-lg text-gray-600">
              Kasir
            </div>
            <p class="text-xs text-gray-500 mt-1">Akun perlu diverifikasi oleh super admin</p>
          </div>

          <!-- Tombol Daftar -->
          <button
            type="submit"
            class="w-full bg-blue-600 hover:bg-blue-700 text-white font-medium py-2.5 px-4 rounded-lg transition shadow-sm"
          >
            Daftar
          </button>
        </form>

        <div class="pt-4 text-center">
          <button
            @click="goToLogin"
            class="text-sm text-blue-600 font-medium hover:text-blue-800"
          >
            Sudah punya akun? Login di sini
          </button>
        </div>
      </div>

      <!-- BAGIAN KANAN: ILLUSTRASI -->
      <div class="hidden md:flex w-1/2 bg-blue-50 p-10 items-center justify-center">
        <div class="text-center max-w-md">
          <img
            src="/registerr.png"
            alt="Ilustrasi Pendaftaran"
            class="mx-auto mb-6 rounded-xl shadow-md w-full max-w-xs"
          />
          <h3 class="text-lg font-semibold text-gray-800 mb-2">Bergabung sebagai Kasir</h3>
          <p class="text-gray-600 text-sm">
            Setelah mendaftar, akun Anda akan diverifikasi oleh admin sebelum bisa digunakan.
          </p>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL SUKSES -->
  <div
    v-if="showPopup"
    class="fixed inset-0 bg-black bg-opacity-40 flex items-center justify-center p-4 z-50"
  >
    <div class="bg-white rounded-xl shadow-lg p-8 max-w-md text-center">
      <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8 text-green-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
        </svg>
      </div>
      <h3 class="text-xl font-bold text-gray-800 mb-2">Pendaftaran Berhasil!</h3>
      <p class="text-gray-600 mb-6">
        Akun Anda sedang menunggu verifikasi oleh super admin.
      </p>
      <button
        @click="closePopup"
        class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2.5 rounded-lg font-medium transition"
      >
        Mengerti
      </button>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref } from "vue"
import { useRouter } from "vue-router"

const router = useRouter()

const form = reactive({
  email: "",
  username: "",
  password: "",
  status: "kasir",
  profileImage: null,
  imageFile: null  // ← TAMBAHKAN BARIS INI
})

const showPopup = ref(false)

const handleImageUpload = (event) => {
  const file = event.target.files[0]
  if (file) {
    form.profileImage = URL.createObjectURL(file)
    form.imageFile = file  // ← TAMBAHKAN BARIS INI
  }
}

const register = async () => {
  try {
    const formData = new FormData()
    formData.append('email', form.email)
    formData.append('username', form.username)
    formData.append('password', form.password)
    formData.append('level', 'kasir')
    formData.append('status', 'off')
    if (form.imageFile) {
      formData.append('gambar', form.imageFile)
    }

    const response = await $fetch('http://localhost:8000/api/register', {
      method: 'POST',
      body: formData
    })

    if (response.success) {
      showPopup.value = true
    } else {
      alert(response.message || 'Gagal daftar')
    }

  } catch (err) {
    console.error('Error:', err)
    alert(err?.data?.message || 'Gagal koneksi ke server')
  }
}

const closePopup = () => {
  showPopup.value = false
  router.push("/")
}

const goToLogin = () => {
  router.push("/")
}
</script>