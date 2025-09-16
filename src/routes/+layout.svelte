<script lang="ts">
  import "../app.css";
  import favicon from "$lib/assets/favicon.svg";
  import { page } from "$app/stores";
  import { onMount } from "svelte";

  let isOpen = false;
  const navLinks = [
    { href: "/", label: "Home" },
    { href: "/about", label: "About" },
    { href: "/services", label: "Services" },
    { href: "/analysis", label: "Analysis" },
    { href: "/contact", label: "Contact" }
  ];

  onMount(() => {
    const handleResize = () => {
      if (window.innerWidth >= 768) isOpen = false;
    };
    window.addEventListener("resize", handleResize);
    return () => window.removeEventListener("resize", handleResize);
  });
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
</svelte:head>

<nav class="bg-gray-900 shadow-md fixed top-0 left-0 w-full z-50">
  <div class="max-w-7xl mx-auto flex items-center justify-between px-6 py-4">
    <a href="/" class="text-2xl font-bold text-blue-400">DigiMarketing</a>

    <ul class="hidden md:flex gap-8 text-gray-300 font-medium">
      {#each navLinks as link}
        <li>
          <a
            href={link.href}
            class="hover:text-blue-400 transition-colors { $page.url.pathname === link.href ? 'text-blue-400 font-semibold border-b-2 border-blue-400 pb-1' : '' }"
            >{link.label}</a
          >
        </li>
      {/each}
    </ul>

    <button
      class="md:hidden flex items-center px-3 py-2 rounded text-gray-300 hover:text-blue-400"
      on:click={() => (isOpen = !isOpen)}
      aria-label="Toggle menu"
    >
      {#if isOpen}
        ✖
      {:else}
        ☰
      {/if}
    </button>
  </div>

  {#if isOpen}
    <ul class="md:hidden bg-gray-800 shadow-lg px-6 py-4 space-y-4 text-gray-300 font-medium">
      {#each navLinks as link}
        <li>
          <a
            href={link.href}
            class="block hover:text-blue-400 { $page.url.pathname === link.href ? 'text-blue-400 font-semibold' : '' }"
            on:click={() => (isOpen = false)}
            >{link.label}</a
          >
        </li>
      {/each}
    </ul>
  {/if}
</nav>

<main class="pt-20 min-h-screen bg-gray-900 text-gray-200">
  <slot />
</main>

<footer class="bg-gray-800 text-gray-400 py-12 ">
  <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-4 gap-8">
    <div>
      <h3 class="text-xl font-bold text-white mb-4">DigiMarketing</h3>
      <p class="text-gray-400">We grow brands with data-driven digital strategies — SEO, content, ads, and social.</p>
      <div class="mt-4 text-sm text-gray-400">
        <div>Registered Office: 123 Marketing Street, Business City, India</div>
      </div>
    </div>

    <div>
      <h4 class="text-lg font-semibold text-white mb-3">Quick Links</h4>
      <ul class="space-y-2 text-gray-400">
        <li><a href="/" class="hover:text-blue-400">Home</a></li>
        <li><a href="/about" class="hover:text-blue-400">About</a></li>
        <li><a href="/services" class="hover:text-blue-400">Services</a></li>
        <li><a href="/analysis" class="hover:text-blue-400">Analysis</a></li>
        <li><a href="/contact" class="hover:text-blue-400">Contact</a></li>
      </ul>
    </div>

    

    <div>
      <h4 class="text-lg font-semibold text-white mb-3">Contact</h4>
      <p class="text-gray-400">📞 +91 98765 43210</p>
      <p class="text-gray-400">✉ contact@digimarketing.com</p>
      <div class="flex gap-3 mt-4">
        <a href="#" class="p-2 bg-gray-700 rounded hover:bg-blue-400">🌐</a>
        <a href="#" class="p-2 bg-gray-700 rounded hover:bg-blue-400">🐦</a>
        <a href="#" class="p-2 bg-gray-700 rounded hover:bg-blue-400">📘</a>
      </div>
    </div>
  </div>

  <div class="max-w-7xl mx-auto px-6 mt-8 border-t border-gray-700 pt-6 text-sm text-gray-500 text-center">
    © {new Date().getFullYear()} DigiMarketing — Registered in India. Terms · Privacy · Sitemap
  </div>
</footer>
