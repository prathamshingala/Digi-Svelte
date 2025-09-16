<script>
  let timeline = [
    { year: 2015, text: "Founded by marketing and analytics experts" },
    { year: 2017, text: "Expanded to paid media and creative services" },
    { year: 2019, text: "Launched proprietary analytics dashboard" },
    { year: 2022, text: "500+ projects milestone" }
  ];

  let partners = ["BrandA", "BrandB", "BrandC", "BrandD"];
</script>

<section class="py-20 px-6 max-w-6xl mx-auto">
  <!-- 1. Intro / Company Story -->
  <h1 class="text-3xl md:text-4xl font-bold text-blue-400 mb-4">About DigiMarketing</h1>
  <p class="text-gray-400 mb-8">We are a digital marketing agency focused on growth — blending data, creativity, and engineering to deliver measurable results.</p>

  <!-- 2. Mission & Vision -->
  <div class="grid md:grid-cols-2 gap-6 mb-8">
    <div class="bg-gray-800 p-6 rounded-lg">
      <h3 class="text-xl font-semibold text-white">Mission</h3>
      <p class="text-gray-400 mt-2">To empower companies with performance-first marketing that scales profitably.</p>
    </div>
    <div class="bg-gray-800 p-6 rounded-lg">
      <h3 class="text-xl font-semibold text-white">Vision</h3>
      <p class="text-gray-400 mt-2">To be the go-to growth partner for ambitious brands worldwide.</p>
    </div>
  </div>

  <!-- 3. Core Values -->
  <h3 class="text-2xl font-bold text-blue-400 mb-4">Core Values</h3>
  <div class="grid md:grid-cols-3 gap-4 mb-8">
    <div class="bg-gray-800 p-6 rounded-lg text-center">Innovation</div>
    <div class="bg-gray-800 p-6 rounded-lg text-center">Transparency</div>
    <div class="bg-gray-800 p-6 rounded-lg text-center">Results-driven</div>
  </div>

  <!-- 4. Timeline / Journey -->
  <h3 class="text-2xl font-bold text-blue-400 mb-4">Our Journey</h3>
  <div class="space-y-4 mb-8">
    {#each timeline as t}
      <div class="bg-gray-800 p-4 rounded-lg flex items-center gap-4">
        <div class="text-blue-400 font-bold w-20">{t.year}</div>
        <div class="text-gray-400">{t.text}</div>
      </div>
    {/each}
  </div>

  
  <!-- 6. Awards & Recognition -->
  <h3 class="text-2xl font-bold text-blue-400 mb-4">Awards & Recognition</h3>
  <div class="grid md:grid-cols-3 gap-4 mb-8">
    <div class="bg-gray-800 p-6 rounded-lg">Best Digital Agency — 2021</div>
    <div class="bg-gray-800 p-6 rounded-lg">Top SEO Provider — 2022</div>
    <div class="bg-gray-800 p-6 rounded-lg">Fastest Growing Agency — 2023</div>
  </div>

  <!-- 7. Partners & Clients -->
  <h3 class="text-2xl font-bold text-blue-400 mb-4">Trusted by</h3>
  <div class="flex gap-6 items-center flex-wrap mb-8">
    {#each partners as p}
      <div class="bg-gray-800 p-4 rounded">{p}</div>
    {/each}
  </div>

  <!-- 8. CTA -->
  <div class="bg-gradient-to-r from-blue-600 to-indigo-600 p-8 rounded-lg text-center">
    <h4 class="text-white text-xl font-semibold">Want to build a growth plan?</h4>
    <p class="text-gray-100 mt-2">Schedule a free discovery call with our strategists.</p>
    <a href="/contact" class="mt-4 inline-block bg-white text-blue-600 px-6 py-3 rounded">Schedule Call</a>
  </div>
</section>
