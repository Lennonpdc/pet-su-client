<template>
  <div class="min-h-screen flex flex-col items-center justify-center text-center bg-gray-50">
    <h1 class="text-4xl font-bold text-gray-800 mb-4">
      Welcome to Pet-Su Client 🐾
    </h1>
    <p class="text-gray-600 mb-8">
      This is your Nuxt 3 + TailwindCSS frontend.
    </p>
    <NuxtLink
      to="/api"
      class="px-6 py-3 bg-blue-500 text-white rounded-lg shadow hover:bg-blue-600 transition"
    >
      Go to Swagger Docs
    </NuxtLink>
  </div>
</template>
