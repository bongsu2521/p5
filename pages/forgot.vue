<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-cyan-100 flex items-center justify-center p-4">
    <div class="w-full max-w-3xl bg-white rounded-xl shadow-lg overflow-hidden flex flex-col md:flex-row">

      <!-- BAGIAN KIRI: FORM -->
      <div class="w-full md:w-1/2 p-6 md:p-8 space-y-4">
        <h2 class="text-xl font-bold text-gray-800">Lupa Password</h2>

        <form @submit.prevent="submitEmail" class="space-y-3">
          <div>
            <input
              v-model="email"
              type="email"
              placeholder="Email"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none text-sm"
              required
            />
          </div>

          <button
            type="submit"
            class="w-full bg-green-500 hover:bg-green-600 text-white font-medium py-2 px-4 rounded-lg transition text-sm"
          >
            Lanjut
          </button>

          <div class="text-center pt-2">
            <NuxtLink to="/" class="text-xs text-blue-600 hover:underline">
              ← Kembali ke Login
            </NuxtLink>
          </div>
        </form>
      </div>

      <!-- BAGIAN KANAN: ILLUSTRASI -->
      <div class="hidden md:block w-full md:w-1/2 bg-indigo-50 p-4 flex items-center justify-center">
        <div class="bg-white rounded-xl shadow-md p-4 w-full max-w-sm">
          <img src="/registerr.png" alt="Ilustrasi" class="w-full h-auto rounded-lg" />
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const router = useRouter()

const email = ref('')

const submitEmail = async () => {
  try {
    await $fetch("http://localhost:8000/api/forgot-password", {
      method: "POST",
      body: { email: email.value }
    })

    alert("Email ditemukan! Silakan buat password baru.")
    router.push(`/reset?email=${email.value}`)

  } catch (err) {
    alert(err?.data?.message || "Email tidak ditemukan!")
  }
}
</script>