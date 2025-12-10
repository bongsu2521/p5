<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-cyan-100 flex items-center justify-center p-4">
    <div class="w-full max-w-3xl bg-white rounded-xl shadow-lg overflow-hidden flex flex-col md:flex-row">

      <!-- BAGIAN KIRI: FORM RESET PASSWORD -->
      <div class="w-full md:w-1/2 p-6 md:p-8 space-y-4">
        <h2 class="text-xl font-bold text-gray-800">Lupa Password</h2>

        <p class="text-xs text-gray-600 mb-2">Email: <b>{{ email }}</b></p>

        <form @submit.prevent="savePassword" class="space-y-3">
          <div>
            <input
              v-model="password"
              type="password"
              placeholder="Password Baru"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none text-sm"
            />
          </div>

          <div>
            <input
              v-model="confirmPassword"
              type="password"
              placeholder="Konfirmasi Password"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none text-sm"
            />
          </div>

          <button
            type="submit"
            class="w-full bg-green-500 hover:bg-green-600 text-white font-medium py-2 px-4 rounded-lg transition text-sm"
          >
            Submit
          </button>
        </form>
      </div>

      <!-- BAGIAN KANAN: ILLUSTRASI -->
      <div class="hidden md:block w-full md:w-1/2 bg-indigo-50 p-4 flex items-center justify-center">
        <div class="bg-white rounded-xl shadow-md p-4 w-full max-w-sm">
          <img src="/login.png" alt="Ilustrasi Reset Password" class="w-full h-auto rounded-lg" />
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const router = useRouter()
const route = useRoute()

const email = route.query.email
const password = ref('')
const confirmPassword = ref('')

const savePassword = async () => {
  if (password.value !== confirmPassword.value) {
    alert("Password dan konfirmasi tidak cocok!")
    return
  }

  try {
    await $fetch("http://localhost:8000/api/reset-password", {
      method: "PUT",
      body: {
        email: email,
        password: password.value
      }
    })

    alert("Password berhasil diubah!")
    router.push("/")

  } catch (err) {
    alert(err?.data?.message || "Gagal mengubah password.")
  }
}
</script>