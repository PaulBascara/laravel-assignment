<template>
  <div
    class="min-h-screen bg-cover bg-center bg-no-repeat bg-fixed text-white"
    style="background-image: url('/images/anime-bg.jpeg');"
  >
    <!-- Navigation Bar -->
    <nav class="flex justify-between items-center px-8 py-4 bg-black bg-opacity-70 shadow-lg">
      <h1 class="text-2xl font-bold text-blue-400">SoccerShop</h1>
      <ul class="flex space-x-6">
        <li><a href="/" class="hover:text-blue-300">Home</a></li>
        <li><a href="/products" class="hover:text-blue-300">Products</a></li>
        <li><a href="/about" class="hover:text-blue-300">About Us</a></li>
        <li><a href="/contact" class="hover:text-blue-300">Contact</a></li>
        <li><a href="/cart" class="hover:text-blue-300">Cart</a></li>
      </ul>
    </nav>

    <!-- Hero Section -->
    <section class="flex flex-col items-center justify-center text-center py-20 px-6 bg-black bg-opacity-60 rounded-xl mx-8 mt-10 shadow-xl">
      <h2 class="text-5xl font-extrabold text-blue-300 mb-6 drop-shadow-lg">Welcome to SoccerShop</h2>
      <p class="text-lg text-gray-200 max-w-2xl mb-8">
        Your one-stop shop for soccer gear, equipment, and apparel. Play like a pro with our premium products.
      </p>
      <a href="/products" class="px-6 py-3 bg-blue-600 hover:bg-blue-700 rounded-full text-white font-semibold shadow-md transition duration-300">
        Shop Now
      </a>
    </section>

    <!-- Featured Products -->
    <section class="px-8 py-12">
      <h3 class="text-3xl font-bold text-blue-300 mb-8 text-center">Featured Products</h3>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        
        <!-- Product Card -->
        <div class="bg-black bg-opacity-70 p-6 rounded-lg shadow-lg border border-blue-700 text-center">
          <img src="/images/products/cleats.jpg" alt="Soccer Cleats" class="w-full h-40 object-cover rounded-md mb-4">
          <h4 class="text-xl font-semibold text-blue-400 mb-2">Soccer Cleats</h4>
          <p class="text-gray-300 mb-2">High-performance cleats for speed and grip.</p>
          <p class="text-lg font-bold text-green-400 mb-4">$79.99</p>
          <a href="/products" class="px-4 py-2 bg-blue-600 hover:bg-blue-700 rounded-full text-white font-semibold">View</a>
        </div>

        <div class="bg-black bg-opacity-70 p-6 rounded-lg shadow-lg border border-blue-700 text-center">
          <img src="/images/products/jersey.jpg" alt="Team Jerseys" class="w-full h-40 object-cover rounded-md mb-4">
          <h4 class="text-xl font-semibold text-blue-400 mb-2">Team Jerseys</h4>
          <p class="text-gray-300 mb-2">Customizable jerseys for your team.</p>
          <p class="text-lg font-bold text-green-400 mb-4">$49.99</p>
          <a href="/products" class="px-4 py-2 bg-blue-600 hover:bg-blue-700 rounded-full text-white font-semibold">View</a>
        </div>

        <div class="bg-black bg-opacity-70 p-6 rounded-lg shadow-lg border border-blue-700 text-center">
          <img src="/images/products/ball.jpg" alt="Soccer Balls" class="w-full h-40 object-cover rounded-md mb-4">
          <h4 class="text-xl font-semibold text-blue-400 mb-2">Soccer Balls</h4>
          <p class="text-gray-300 mb-2">FIFA-approved match and training balls.</p>
          <p class="text-lg font-bold text-green-400 mb-4">$29.99</p>
          <a href="/products" class="px-4 py-2 bg-blue-600 hover:bg-blue-700 rounded-full text-white font-semibold">View</a>
        </div>

      </div>
    </section>

    <!-- Footer -->
    <footer class="text-center py-6 bg-black bg-opacity-70 mt-12">
      <p class="text-gray-400">&copy; 2025 SoccerShop. All rights reserved.</p>
    </footer>
  </div>
</template>

<script setup>
</script>

