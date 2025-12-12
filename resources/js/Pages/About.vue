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
      </ul>
    </nav>

    <!-- About Us Section -->
    <section class="flex flex-col items-center justify-center text-center py-20 px-6 bg-black bg-opacity-70 rounded-xl mx-8 mt-10 shadow-xl">
      <h2 class="text-4xl font-extrabold text-blue-300 mb-6 drop-shadow-lg">About Us</h2>
      <p class="text-lg text-gray-200 max-w-3xl leading-relaxed">
        At <span class="text-blue-400 font-semibold">SoccerShop</span>, we are passionate about the beautiful game. 
        Our mission is to provide players and fans with high-quality soccer gear, apparel, and equipment that 
        enhances performance and celebrates the sport’s culture. Whether you’re training, competing, or cheering 
        from the sidelines, we’ve got you covered with products that combine style, durability, and innovation.
      </p>
      <p class="text-lg text-gray-200 max-w-3xl leading-relaxed mt-6">
        Founded by soccer enthusiasts, our shop is built on love for the game and commitment to our community. 
        We believe soccer brings people together, and we’re here to support every step of your journey — from 
        grassroots to the professional level.
      </p>
    </section>

    <!-- Footer -->
    <footer class="text-center py-6 bg-black bg-opacity-70 mt-12">
      <p class="text-gray-400">&copy; 2025 SoccerShop. All rights reserved.</p>
    </footer>
  </div>
</template>

<script setup>
</script>
