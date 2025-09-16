<script>
  let pricing = [
    { name: "Starter", price: "₹25,000/mo", features: ["SEO basics", "2 ad campaigns", "Monthly reporting"] },
    { name: "Growth", price: "₹75,000/mo", features: ["Advanced SEO", "4 ad campaigns", "Weekly reporting"] },
    { name: "Enterprise", price: "Custom", features: ["Dedicated team", "SLA", "Custom dashboards"] }
  ];
</script>

<section class="py-20 px-6 max-w-6xl mx-auto">
  <!-- 1. Services Overview -->
  <h1 class="text-3xl font-bold text-blue-400 mb-4">Services</h1>
  <p class="text-gray-400 mb-8">We offer end-to-end digital marketing services tailored to each business stage.</p>

  <!-- 2. SEO -->
  <div class="bg-gray-800 p-6 rounded-lg mb-6">
    <h3 class="text-xl font-semibold text-white">SEO Optimization</h3>
    <p class="text-gray-400 mt-2">Technical audits, on-page optimization, content strategy, and link building to increase organic traffic and conversions.</p>
    <ul class="mt-3 text-gray-400 list-disc list-inside">
      <li>Site health & performance</li>
      <li>Keyword mapping & content calendar</li>
      <li>Link acquisition strategy</li>
    </ul>
  </div>

  <!-- 3. Social Media -->
  <div class="bg-gray-800 p-6 rounded-lg mb-6">
    <h3 class="text-xl font-semibold text-white">Social Media Marketing</h3>
    <p class="text-gray-400 mt-2">Audience building, content production, and paid social to increase brand awareness and leads.</p>
  </div>

  <!-- 4. Content Marketing -->
  <div class="bg-gray-800 p-6 rounded-lg mb-6">
    <h3 class="text-xl font-semibold text-white">Content & Creative</h3>
    <p class="text-gray-400 mt-2">Blogs, videos, landing pages and visuals designed to convert users through the funnel.</p>
  </div>

  <!-- 5. Paid Advertising -->
  <div class="bg-gray-800 p-6 rounded-lg mb-6">
    <h3 class="text-xl font-semibold text-white">Paid Advertising (PPC)</h3>
    <p class="text-gray-400 mt-2">Campaign strategy, bidding optimization, and conversion tracking across Google, Meta, and programmatic channels.</p>
  </div>

  <!-- 6. Email Marketing -->
  <div class="bg-gray-800 p-6 rounded-lg mb-6">
    <h3 class="text-xl font-semibold text-white">Email Automation</h3>
    <p class="text-gray-400 mt-2">Lifecycle email flows, segmentation, and A/B testing to maximize customer LTV.</p>
  </div>

  <!-- 7. Pricing / Packages -->
  <h3 class="text-2xl font-bold text-blue-400 mb-4">Pricing & Packages</h3>
  <div class="grid md:grid-cols-3 gap-6 mb-6">
    {#each pricing as p}
      <div class="bg-gray-800 p-6 rounded-lg">
        <div class="text-xl font-semibold text-white">{p.name}</div>
        <div class="text-blue-400 mt-2">{p.price}</div>
        <ul class="text-gray-400 mt-3 list-disc list-inside">
          {#each p.features as f}
            <li>{f}</li>
          {/each}
        </ul>
        <a class="inline-block mt-4 bg-blue-400 text-gray-900 px-4 py-2 rounded" href="/contact">Get Started</a>
      </div>
    {/each}
  </div>

  <!-- 8. CTA -->
  <div class="bg-gradient-to-r from-indigo-600 to-blue-600 p-8 rounded-lg text-center">
    <h4 class="text-white text-xl font-semibold">Custom package?</h4>
    <p class="text-gray-100 mt-2">We design enterprise plans with dedicated resources and SLA.</p>
    <a href="/contact" class="mt-4 inline-block bg-white text-blue-600 px-6 py-3 rounded">Contact Sales</a>
  </div>
</section>
