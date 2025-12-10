<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-cyan-100 flex items-center justify-center p-4">
    <div class="w-full max-w-3xl bg-white rounded-xl shadow-lg overflow-hidden flex flex-col md:flex-row">

      <!-- BAGIAN KIRI: FORM LOGIN -->
      <div class="w-full md:w-1/2 p-8 space-y-6">
        <h2 class="text-2xl font-bold text-gray-800 text-center">Sign In</h2>

        <!-- Pilih Role -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Level</label>
          <select
            v-model="role"
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none"
          >
            <option value="super_admin">Super Admin</option>
            <option value="kasir">Kasir</option>
          </select>
        </div>

        <!-- Form Login -->
        <form @submit.prevent="login" class="space-y-4">
          <div>
            <input
              v-model="form.email"
              type="email"
              placeholder="Email"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none"
              required
            />
          </div>

          <div>
            <input
              v-model="form.password"
              type="password"
              placeholder="Password"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none"
              required
            />
          </div>

          <!-- Lupa Password -->
          <div class="text-left -mt-2">
            <NuxtLink to="/forgot" class="text-xs text-blue-600 hover:underline">
              LUPA PASSWORD?
            </NuxtLink>
          </div>

          <!-- Tombol Login & Daftar (urutan dibalik) -->
<div class="flex gap-4 pt-2">
  <button
    v-if="role === 'kasir'"
    @click="goToRegister"
    class="flex-1 bg-white border border-gray-300 text-gray-700 font-medium py-2 px-4 rounded-lg hover:bg-gray-50 transition"
  >
    Daftar
  </button>
  <button
    type="submit"
    class="flex-1 bg-green-500 hover:bg-green-600 text-white font-medium py-2 px-4 rounded-lg transition"
  >
    Log in
  </button>
</div>
        </form>
      </div>

      <!-- BAGIAN KANAN: ILLUSTRASI -->
      <div class="hidden md:block w-full md:w-1/2 bg-indigo-50 p-1 flex items-center justify-center">
        <div class="bg-white rounded-xl shadow-md p-2 w-full max-w-sm">
          <img src="/login.png" alt="Ilustrasi Pendaftaran" class="w-full h-auto rounded-lg" />
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { useRouter } from 'vue-router'

const role = ref('super_admin')
const form = reactive({
  email: '',
  password: ''
})

const router = useRouter()

const login = async () => {
  try {
    const response = await $fetch('http://localhost:8000/api/login', {
      method: 'POST',
      body: {
        email: form.email,
        password: form.password,
        level: role.value
      }
    })

    // ✅ SIMPAN DATA USER KE LOCALSTORAGE
    localStorage.setItem('user_id', response.admin.id)
    localStorage.setItem('user_role', response.admin.level)
    // Optional: simpan token jika pakai
    // localStorage.setItem('auth_token', response.token)

    // ✅ REDIRECT SESUAI ROLE
    if (response.admin.level === 'super_admin') {
      router.push('/super')
    } else if (response.admin.level === 'kasir') {
      router.push('/kasir')
    }

  } catch (err) {
    alert(err?.data?.message || 'Login gagal!')
  }
}

const goToRegister = () => {
  router.push('/register')
}
</script>