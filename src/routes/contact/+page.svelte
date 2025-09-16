<script>
  let name = "";
  let email = "";
  let subject = "";
  let message = "";

  function submitForm() {
    // placeholder: replace with real endpoint
    alert(`Thanks ${name || "there"} — we'll get back to ${email || "you"} soon.`);
    name = email = subject = message = "";
  }

  let offices = [
    { city: "Mumbai, India", address: "123 Marketing Street, Business City", phone: "+91 98765 43210" },
    { city: "Bengaluru, India", address: "45 Growth Ave, Tech Park", phone: "+91 91234 56789" },
    { city: "New York, USA", address: "88 Madison Ave, Suite 300", phone: "+1 212 555 0123" }
  ];

  let faqs = [
    { q: "How do I start?", a: "Contact us — we’ll run a quick discovery and propose a plan." },
    { q: "Do you sign NDAs?", a: "Yes — we sign NDAs and keep data confidential." },
    { q: "What budgets do you work with?", a: "We work with startups to enterprises; budgets vary by scope." }
  ];
</script>

<section class="py-20 px-6 max-w-6xl mx-auto">
  <!-- 1. Contact Form -->
  <h1 class="text-3xl font-bold text-blue-400 mb-4">Contact Us</h1>
  <p class="text-gray-400 mb-6">Fill the form and our lead strategist will reach out within 24 hours.</p>

  <div class="grid md:grid-cols-2 gap-6">
    <form on:submit|preventDefault={submitForm} class="bg-gray-800 p-6 rounded-lg space-y-4">
      <input class="w-full p-3 rounded bg-gray-700 border border-gray-600" placeholder="Your name" bind:value={name} />
      <input class="w-full p-3 rounded bg-gray-700 border border-gray-600" placeholder="Email" bind:value={email} />
      <input class="w-full p-3 rounded bg-gray-700 border border-gray-600" placeholder="Subject" bind:value={subject} />
      <textarea class="w-full p-3 rounded bg-gray-700 border border-gray-600 h-32" placeholder="Message" bind:value={message}></textarea>
      <button class="bg-blue-400 text-gray-900 px-4 py-2 rounded font-semibold">Send Message</button>
    </form>

    <!-- 2. Office Locations -->
    <div class="space-y-6">
      <div class="bg-gray-800 p-6 rounded-lg">
        <h3 class="text-xl font-semibold text-white">Offices</h3>
        <div class="mt-4 space-y-4 text-gray-400">
          {#each offices as o}
            <div>
              <div class="font-semibold text-white">{o.city}</div>
              <div class="text-sm">{o.address}</div>
              <div class="text-sm mt-1">{o.phone}</div>
            </div>
          {/each}
        </div>
      </div>

      <!-- 3. Map Placeholder -->
      <div class="bg-gray-800 p-6 rounded-lg text-center">
        <h3 class="font-semibold text-white">Map</h3>
        <p class="text-gray-400 mt-2">[Google Maps embed placeholder — add iframe here]</p>
      </div>

      <!-- 4. FAQ -->
      <div class="bg-gray-800 p-6 rounded-lg">
        <h3 class="text-xl font-semibold text-white">FAQ</h3>
        <div class="mt-3 space-y-3 text-gray-400">
          {#each faqs as f}
            <div>
              <div class="font-semibold text-white">{f.q}</div>
              <div class="text-sm mt-1">{f.a}</div>
            </div>
          {/each}
        </div>
      </div>
    </div>
  </div>

  <!-- 5. Working Hours -->
  <div class="bg-gray-800 p-6 rounded-lg mt-8">
    <h3 class="text-xl font-semibold text-white">Working Hours</h3>
    <p class="text-gray-400 mt-2">Mon–Fri: 9:00 AM — 7:00 PM IST</p>
    <p class="text-gray-400 mt-1">Support: 24/7 for enterprise clients</p>
  </div>

  <!-- 6. Support Options -->
  <div class="bg-gray-800 p-6 rounded-lg mt-6">
    <h3 class="text-xl font-semibold text-white">Support</h3>
    <p class="text-gray-400 mt-2">Live chat, email support, and dedicated Slack channels for ongoing clients.</p>
  </div>

  <!-- 7. Careers / Join Us -->
  <div class="bg-gray-800 p-6 rounded-lg mt-6">
    <h3 class="text-xl font-semibold text-white">Careers</h3>
    <p class="text-gray-400 mt-2">We’re hiring: growth marketers, content creators, and data analysts. Send your CV to careers@digimarketing.com</p>
  </div>

  <!-- 8. CTA -->
  <div class="bg-gradient-to-r from-indigo-600 to-blue-600 p-8 rounded-lg text-center mt-6">
    <h4 class="text-white text-xl font-semibold">Need a custom proposal?</h4>
    <p class="text-gray-100 mt-2">Request a tailored plan for your business needs.</p>
    <a href="/contact" class="mt-4 inline-block bg-white text-blue-600 px-6 py-3 rounded">Request Proposal</a>
  </div>
</section>
