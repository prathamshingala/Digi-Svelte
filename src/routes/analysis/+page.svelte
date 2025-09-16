<script>
  let sampleKeywords = [
    { kw: "digital marketing agency", volume: "12k", difficulty: "Medium" },
    { kw: "seo services india", volume: "6k", difficulty: "High" },
    { kw: "facebook ads consultant", volume: "2.4k", difficulty: "Low" }
  ];
</script>

<section class="py-20 px-6 max-w-6xl mx-auto">
  <!-- 1. Why Analysis Matters -->
  <h1 class="text-3xl font-bold text-blue-400 mb-4">Market & SEO Analysis</h1>
  <p class="text-gray-400 mb-8">Data-driven decisions reduce wasted budget and accelerate growth. We uncover opportunities from search, competitors, and behavior data.</p>

  <!-- 2. Free SEO Audit (form example) -->
  <div class="bg-gray-800 p-6 rounded-lg mb-6">
    <h3 class="text-xl font-semibold text-white">Free SEO Audit</h3>
    <p class="text-gray-400 mt-2">Enter your URL to receive a quick site health snapshot.</p>
    <form class="mt-4 flex gap-3">
      <input placeholder="https://yourwebsite.com" class="flex-1 p-3 rounded bg-gray-700 border border-gray-600 text-gray-200" />
      <button class="bg-blue-400 text-gray-900 px-4 py-2 rounded">Run Audit</button>
    </form>
  </div>

  <!-- 3. Keyword Insights -->
  <div class="bg-gray-800 p-6 rounded-lg mb-6">
    <h3 class="text-xl font-semibold text-white">Keyword Research</h3>
    <div class="mt-4 grid md:grid-cols-3 gap-4">
      {#each sampleKeywords as s}
        <div class="bg-gray-700 p-4 rounded">
          <div class="font-semibold text-white">{s.kw}</div>
          <div class="text-gray-400 text-sm mt-1">Volume: {s.volume}</div>
          <div class="text-gray-400 text-sm">Difficulty: {s.difficulty}</div>
        </div>
      {/each}
    </div>
  </div>

  <!-- 4. Competitor Analysis -->
  <div class="bg-gray-800 p-6 rounded-lg mb-6">
    <h3 class="text-xl font-semibold text-white">Competitor Overview</h3>
    <p class="text-gray-400 mt-2">We compare traffic sources, top keywords, and content gaps to craft a competitive strategy.</p>
  </div>

  <!-- 5. Case Study (Before & After) -->
  <div class="bg-gray-800 p-6 rounded-lg mb-6">
    <h3 class="text-xl font-semibold text-white">Case Study: SaaS Funnel</h3>
    <div class="grid md:grid-cols-2 gap-4 mt-4">
      <div class="p-4 bg-gray-700 rounded">
        <div class="text-gray-300 font-semibold">Before</div>
        <ul class="text-gray-400 mt-2 list-disc list-inside">
          <li>Monthly traffic: 8k</li>
          <li>Conversion rate: 1.2%</li>
        </ul>
      </div>
      <div class="p-4 bg-gray-700 rounded">
        <div class="text-gray-300 font-semibold">After</div>
        <ul class="text-gray-400 mt-2 list-disc list-inside">
          <li>Monthly traffic: 22k</li>
          <li>Conversion rate: 3.9%</li>
        </ul>
      </div>
    </div>
  </div>



  <!-- 7. Recommendations / Action Plan -->
  <div class="bg-gray-800 p-6 rounded-lg mb-6">
    <h3 class="text-xl font-semibold text-white">Recommended Next Steps</h3>
    <ol class="list-decimal list-inside text-gray-400 mt-3 space-y-2">
      <li>Fix technical SEO issues (core web vitals, indexing)</li>
      <li>Publish cornerstone content targeting high-value keywords</li>
      <li>Run targeted paid tests for top converting audiences</li>
    </ol>
  </div>

  <!-- 8. CTA -->
  <div class="bg-gradient-to-r from-indigo-600 to-blue-600 p-8 rounded-lg text-center">
    <h4 class="text-white text-xl font-semibold">Want a full audit?</h4>
    <p class="text-gray-100 mt-2">Request a comprehensive analysis and roadmap.</p>
    <a href="/contact" class="mt-4 inline-block bg-white text-blue-600 px-6 py-3 rounded">Request Audit</a>
  </div>
</section>
