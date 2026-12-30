<script lang="ts">
  import Seo from '$lib/components/Seo.svelte';
  import { courseSchema } from '$lib/seo';

 const offlineBatches = [
    { name: 'Batch 1', days: 'Tuesday & Thursday', time: '5:00 PM - 6:30 PM IST' },
    { name: 'Batch 2', days: 'Saturday & Sunday', time: '5:00 PM - 6:30 PM IST' }
  ];

  const enrollmentSteps = [
    { num: 1, title: 'Book FREE Demo Class', desc: 'Visit the academy or book online for a free trial session' },
    { num: 2, title: 'Attend Trial Session', desc: 'Experience our teaching method and facility firsthand' },
    { num: 3, title: 'Get Approval', desc: 'If approved by Shruthi, proceed with enrollment' },
    { num: 4, title: 'Begin Your Journey', desc: 'Start your Bharatanatyam learning adventure!' }
  ];
</script>

<Seo
  title="Bharatanatyam Classes & Fees in Chennai - Shivam Narthanalayam"
  description="Bharatanatyam classes in Chennai — offline batches and live online one-on-one & group classes. Free demo class, all ages welcome. See timings & fees."
  jsonLd={courseSchema}
/>

<svelte:head>
  {@html `<script type="application/ld+json">${JSON.stringify({
    "@context": "https://schema.org",
    "@type": "BreadcrumbList",
    "itemListElement": [
      { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://www.shivamnarthanalayam.com/" },
      { "@type": "ListItem", "position": 2, "name": "Classes & Fees", "item": "https://www.shivamnarthanalayam.com/classes" }
    ]
  })}<\/script>`}
</svelte:head>

<!-- Hero -->
<section class="bg-gradient-to-r from-primary-600 to-secondary-600 text-white py-20 gradient-mesh">
  <div class="container-custom text-center">
    <h1 class="text-4xl sm:text-5xl font-bold mb-4 text-glow-gold">Our Classes</h1>
    <p class="text-xl text-cream-200">Choose the perfect class format for your learning journey</p>
    <p class="text-lg text-cream-300 mt-2">Offline and online Bharatanatyam classes on weekdays and weekends</p>
  </div>
</section>

<!-- Offline Classes -->
<section class="section-padding section-gradient-1">
  <div class="container-custom">
    <div class="max-w-4xl mx-auto">
      <div class="traditional-card p-8 mb-8">
        <h2 class="text-3xl font-bold mb-6" style="color: var(--color-accent-400);">Offline Group Classes</h2>

        <div class="mb-6">
          <h3 class="text-lg font-semibold mb-2" style="color: #d1d5db;">📍 Location</h3>
          <p class="mb-2">West Balaji Nagar, Ambattur, Chennai</p>
          <a href="https://www.google.com/maps/search/?api=1&amp;query=West+Balaji+Nagar,+Ambattur,+Chennai" target="_blank" rel="noopener noreferrer" class="text-primary-600 hover:text-primary-700 underline">
            View on Google Maps →
          </a>
        </div>

        <div class="mb-6">
          <h3 class="text-lg font-semibold mb-3" style="color: #d1d5db;">📅 Class Timings</h3>
          <div class="grid md:grid-cols-2 gap-4">
            {#each offlineBatches as batch}
              <div class="bg-black p-4 rounded-lg">
                <p class="font-bold text-primary-600">{batch.name}</p>
                <p>{batch.days}</p>
                <p class="text-sm text-secondary-600">{batch.time}</p>
              </div>
            {/each}
          </div>
          <p class="text-sm mt-3" style="color: #d1d5db;">Two batches a week. Each batch runs both offline and online.</p>
        </div>

        <div class="mb-6">
          <h3 class="text-lg font-semibold mb-2" style="color: #d1d5db;">👥 Who Can Join?</h3>
          <ul class="list-disc pl-6 space-y-1">
            <li>All ages welcome</li>
            <li>All genders welcome</li>
            <li>Levels: Beginner, Intermediate, Advanced</li>
          </ul>
        </div>

        <div class="border-t-2 border-accent-500 pt-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
            <div class="text-center">
              <p class="text-sm text-secondary-600 mb-1">Kids (Monthly)</p>
              <p class="text-3xl font-bold text-primary-600">₹900</p>
            </div>
            <div class="text-center">
              <p class="text-sm text-secondary-600 mb-1">Adults (Monthly)</p>
              <p class="text-3xl font-bold text-primary-600">₹1,000</p>
            </div>
            <div class="text-center">
              <p class="text-sm text-secondary-600 mb-1">Admission Fee</p>
              <p class="text-3xl font-bold text-secondary-600">₹1,000</p>
              <p class="text-xs">(one-time)</p>
            </div>
            <div class="text-center">
              <p class="text-sm text-secondary-600 mb-1">Trial Class</p>
              <p class="text-3xl font-bold text-green-600">FREE</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Online Classes -->
<section class="section-padding section-gradient-2">
  <div class="container-custom">
    <h2 class="text-3xl font-bold text-center mb-8" style="color: var(--color-accent-400);">Online Classes</h2>

    <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-6">
      <!-- Online Group Classes -->
      <div class="traditional-card p-8">
        <h3 class="text-2xl font-bold mb-6" style="color: var(--color-accent-400);">Online Group Classes</h3>

        <div class="mb-6">
          <h4 class="text-lg font-semibold mb-2" style="color: #d1d5db;">💻 Platform</h4>
          <p>Zoom (link provided upon enrollment)</p>
        </div>

        <div class="mb-6">
          <h4 class="text-lg font-semibold mb-2" style="color: #d1d5db;">📅 Class Timings</h4>
          <div class="bg-black p-4 rounded-lg">
            {#each offlineBatches as batch}
              <p class="font-bold text-accent-400">{batch.name}: {batch.days}</p>
              <p class="text-sm text-gray-300 mb-2">{batch.time}</p>
            {/each}
            <p class="text-sm text-gray-300">Same two batches as the studio, joined live from home.</p>
          </div>
        </div>

        <div class="mb-6">
          <h4 class="text-lg font-semibold mb-2" style="color: #d1d5db;">✨ Benefits</h4>
          <ul class="list-disc pl-6 space-y-1 text-sm">
            <li>Learn from anywhere in the world</li>
            <li>Same weekday and weekend batches as the studio</li>
            <li>Interactive group learning</li>
          </ul>
        </div>

        <div class="border-t-2 border-accent-500 pt-6">
          <div class="grid grid-cols-3 gap-4">
            <div class="text-center">
              <p class="text-sm text-secondary-600 mb-1">Kids (Monthly)</p>
              <p class="text-3xl font-bold text-primary-600">₹1,000</p>
            </div>
            <div class="text-center">
              <p class="text-sm text-secondary-600 mb-1">Adults (Monthly)</p>
              <p class="text-3xl font-bold text-primary-600">₹1,200</p>
            </div>
            <div class="text-center">
              <p class="text-sm text-secondary-600 mb-1">Trial Class</p>
              <p class="text-3xl font-bold text-green-600">FREE</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Online One-to-One Classes -->
      <div class="traditional-card p-8">
        <h3 class="text-2xl font-bold mb-6" style="color: var(--color-accent-400);">Online One-to-One Classes</h3>

        <div class="mb-6">
          <h4 class="text-lg font-semibold mb-2" style="color: #d1d5db;">💻 Platform</h4>
          <p>Zoom (link provided upon enrollment)</p>
        </div>

        <div class="mb-6">
          <h4 class="text-lg font-semibold mb-2" style="color: #d1d5db;">⏰ Schedule</h4>
          <p>Flexible timing arranged with the student</p>
        </div>

        <div class="mb-6">
          <h4 class="text-lg font-semibold mb-2" style="color: #d1d5db;">📊 Frequency</h4>
          <p>8 classes per month (typically 2 sessions per week)</p>
        </div>

        <div class="mb-6">
          <h4 class="text-lg font-semibold mb-2" style="color: #d1d5db;">✨ Benefits</h4>
          <ul class="list-disc pl-6 space-y-1 text-sm">
            <li>Personalized one-on-one attention</li>
            <li>Flexible scheduling to fit your routine</li>
            <li>Learn from anywhere in the world</li>
            <li>Recorded sessions available (optional)</li>
          </ul>
        </div>

        <div class="border-t-2 border-accent-500 pt-6 text-center">
          <p class="text-sm text-secondary-600 mb-1">Monthly Fee (Kids &amp; Adults)</p>
          <p class="text-4xl font-bold text-primary-600">₹2,000</p>
        </div>
      </div>
    </div>

    <p class="text-center mt-8" style="color: #d1d5db;">
      For more details, give us a call on <a href="tel:+919600025105" class="text-accent-400 hover:text-accent-500 font-semibold">+91-9600025105</a>
    </p>
  </div>
</section>

<!-- Enrollment Process -->
<section class="section-padding section-gradient-1">
  <div class="container-custom">
    <h2 class="section-title text-center mb-12 ornate-heading" style="color: var(--color-accent-400);">Enrollment Process</h2>

    <div class="max-w-4xl mx-auto grid md:grid-cols-2 lg:grid-cols-4 gap-6">
      {#each enrollmentSteps as step}
        <div class="text-center">
          <div class="w-16 h-16 bg-accent-500 rounded-full flex items-center justify-center text-primary-900 font-bold text-2xl mx-auto mb-4 glow-gold">
            {step.num}
          </div>
          <h3 class="font-bold mb-2" style="color: var(--color-accent-400);">{step.title}</h3>
          <p class="text-sm" style="color: #d1d5db;">{step.desc}</p>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- CTA -->
<section class="section-padding bg-gradient-to-r from-primary-600 to-secondary-600 text-white gradient-mesh">
  <div class="container-custom text-center">
    <h2 class="text-3xl font-bold mb-6 text-glow-gold">Ready to Start Your Bharatanatyam Journey?</h2>
    <p class="text-xl mb-8 text-cream-100 max-w-2xl mx-auto">
      Book your FREE demo class today and experience the joy of classical dance!
    </p>
    <div class="flex flex-col sm:flex-row gap-4 justify-center">
      <a href="/contact" class="px-8 py-4 bg-accent-500 hover:bg-accent-600 text-primary-900 font-bold rounded-lg transition-all text-lg glow-gold shimmer-effect" style="box-shadow: 0 8px 25px rgba(255, 215, 0, 0.5), 0 4px 15px rgba(255, 215, 0, 0.3);">
        Book Demo Class
      </a>
      <a href="tel:+919600025105" class="px-8 py-4 glass text-white font-semibold rounded-lg border-2 border-white transition-all text-lg hover:glow-gold">
        📞 Call Us Now
      </a>
    </div>
  </div>
</section>
