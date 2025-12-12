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

    <!-- Contact Section -->
    <section class="flex flex-col items-center justify-center py-20 px-6">
      <div class="bg-black bg-opacity-70 rounded-xl shadow-xl p-10 max-w-2xl w-full">
        <h2 class="text-4xl font-extrabold text-blue-300 mb-6 text-center drop-shadow-lg">Contact Us</h2>
        <p class="text-gray-200 mb-8 text-center">
          Have questions or need support? Fill out the form below and we’ll get back to you.
        </p>

        <form class="space-y-6">
          <div>
            <label class="block text-left text-gray-300 mb-2">Name</label>
            <input
              type="text"
              placeholder="Your Name"
              class="w-full px-4 py-2 rounded-md bg-gray-800 text-white border border-blue-500 focus:outline-none focus:ring-2 focus:ring-blue-400"
            />
          </div>
          <div>
            <label class="block text-left text-gray-300 mb-2">Email</label>
            <input
              type="email"
              placeholder="Your Email"
              class="w-full px-4 py-2 rounded-md bg-gray-800 text-white border border-blue-500 focus:outline-none focus:ring-2 focus:ring-blue-400"
            />
          </div>
          <div>
            <label class="block text-left text-gray-300 mb-2">Message</label>
            <textarea
              rows="5"
              placeholder="Your Message"
              class="w-full px-4 py-2 rounded-md bg-gray-800 text-white border border-blue-500 focus:outline-none focus:ring-2 focus:ring-blue-400"
            ></textarea>
          </div>
          <button
            type="submit"
            class="w-full px-6 py-3 bg-blue-600 hover:bg-blue-700 rounded-full text-white font-semibold shadow-md transition duration-300"
          >
            Send Message
          </button>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer class="text-center py-6 bg-black bg-opacity-70 mt-12">
      <p class="text-gray-400">&copy; 2025 SoccerShop. All rights reserved.</p>
    </footer>
  </div>
</template>

<script setup>
// Keeping script block present satisfies Vue SFC requirements.
// Add interactivity later (submit handler, validation, etc.).
</script>
