<script lang="ts">
  import Seo from '$lib/components/Seo.svelte';

  const faqs = [
    {
      q: 'What is Bharatanatyam?',
      a: 'Bharatanatyam is one of India\'s oldest classical dance forms, originating from the temples of Tamil Nadu. It combines expressive storytelling (abhinaya), rhythmic footwork (nritta), and devotional themes rooted in Hindu mythology.'
    },
    {
      q: 'What is Pandanallur Bani (Kalakshetra style)?',
      a: 'Pandanallur Bani is a Bharatanatyam style known for its precise geometric body lines, strong rhythmic footwork, and restrained expressions. Popularised through the Kalakshetra institution, it is considered one of the most technically pure forms.'
    },
    {
      q: 'Do I need prior dance experience to join?',
      a: 'No prior experience is needed. Classes welcome complete beginners through advanced students. The curriculum is structured to build from foundational movements upward at your own pace.'
    },
    {
      q: 'Are online Bharatanatyam classes as effective?',
      a: 'Yes. Live Zoom sessions allow real-time corrections and personal attention. Sessions can also be recorded for practice. Students from Singapore, Sweden, Florida, Bangalore, and Delhi currently learn online.'
    },
    {
      q: 'What are the class fees at Shivam Narthanalayam?',
      a: 'Kids: ₹900/month offline, ₹1,000/month online. Adults: ₹1,000/month offline, ₹1,200/month online. One-on-one class: ₹2,000/month for kids and adults. Admission fee: ₹1,000 one-time. Trial/demo class is FREE for all formats. Two batches a week, online and offline: Tuesday & Thursday, and Saturday & Sunday. For more details, call +91-9600025105.'
    },
    {
      q: 'How do I book a free demo class?',
      a: 'Call or WhatsApp +91-9600025105, email shivam@narthanalayam.in, or fill the contact form at shivamnarthanalayam.com/contact. The 30-minute trial class is free with no obligation.'
    }
  ];

  const highlights = [
    { icon: '🏆', title: 'Award-Winning Teacher', desc: 'Abhinaya Rani Award 2006' },
    { icon: '📚', title: '15+ Years Experience', desc: 'Training & Teaching Combined' },
    { icon: '👥', title: 'All Ages Welcome', desc: 'Beginner to Advanced Levels' },
    { icon: '📍', title: 'Studio in Chennai', desc: 'Offline classes in West Balaji Nagar, Ambattur' }
  ];

  const testimonials = [
    { name: 'Lakshmi Sundaram, Mother of 8-year-old student', quote: 'My daughter has blossomed under Shruthi\'s guidance. The attention to detail and passion for Bharatanatyam is truly inspiring.' },
    { name: 'Priya Krishnan, Adult Student', quote: 'Learning Bharatanatyam was a dream I thought I\'d missed. Shruthi made it possible with her patient teaching and flexible online classes.' },
    { name: 'Rajesh Kumar, Parent', quote: 'The traditional values and cultural education my son receives alongside dance training is invaluable.' }
  ];
</script>

<Seo
  title="Bharatanatyam Classes in Chennai | Shivam Narthanalayam"
  description="Learn authentic Bharatanatyam in Chennai with award-winning teacher Shruthi Sekar. Pandanallur (Kalakshetra) style. Free demo class — online & offline."
/>

<svelte:head>
  <meta name="keywords" content="Bharatanatyam, dance classes Chennai, Kalakshetra style, Pandanallur Bani, classical dance, Guru-Shishya Parampara, Ambattur Chennai, West Balaji Nagar" />
  {@html `<script type="application/ld+json">${JSON.stringify({
    "@context": "https://schema.org",
    "@type": "FAQPage",
    "mainEntity": faqs.map(f => ({
      "@type": "Question",
      "name": f.q,
      "acceptedAnswer": { "@type": "Answer", "text": f.a }
    }))
  })}<\/script>`}
</svelte:head>

<!-- Video Section with Bharatanatyam Description -->
<section class="relative w-full section-gradient-1">
  <div class="container-custom py-8">
    <div class="grid lg:grid-cols-12 gap-6 items-center">
      <!-- Left Text -->
      <div class="lg:col-span-3 text-center lg:text-right">
        <h3 class="text-xl font-bold text-accent-400 mb-3">The Art of Bharatanatyam</h3>
        <p class="text-cream-200 text-sm leading-relaxed">
          A classical dance form that tells stories through graceful movements, expressions, and rhythmic footwork.
        </p>
      </div>

      <!-- Video -->
      <div class="lg:col-span-6 flex items-center justify-center relative">
        <video
          class="w-full max-h-[75vh] object-contain rounded-lg shadow-2xl"
          autoplay
          loop
          muted
          playsinline
        >
          <source src="/bharatanatyam-video.mp4" type="video/mp4" />
          Your browser does not support the video tag.
        </video>
        <!-- Blur overlay for text area - Mobile version -->
        <div class="lg:hidden absolute top-[50%] left-[1%] -translate-y-1/2 w-[40%] h-[18%] backdrop-blur-md" style="mask-image: radial-gradient(ellipse at 40% 50%, black 30%, rgba(0,0,0,0.7) 55%, rgba(0,0,0,0.3) 75%, transparent 100%);"></div>
        <!-- Blur overlay for text area - Desktop version -->
        <div class="hidden lg:block absolute top-[48%] left-[20%] -translate-y-1/2 w-[22%] h-[16%] backdrop-blur-md" style="mask-image: radial-gradient(ellipse, black 20%, rgba(0,0,0,0.5) 50%, transparent 100%);"></div>
      </div>

      <!-- Right Text -->
      <div class="lg:col-span-3 text-center lg:text-left">
        <h3 class="text-xl font-bold text-accent-400 mb-3">Ancient Tradition</h3>
        <p class="text-cream-200 text-sm leading-relaxed">
          Rooted in the temples of Tamil Nadu, Bharatanatyam embodies devotion, beauty, and cultural heritage.
        </p>
      </div>
    </div>
  </div>
</section>

<!-- Hero Section -->
<section class="relative min-h-[90vh] flex items-center justify-center overflow-hidden section-gradient-2">
  <div class="container-custom relative z-10 text-center text-white py-20">
    <div class="mb-6">
      <div class="w-24 h-24 mx-auto flex items-center justify-center mb-6 animate-pulse-subtle glow-gold-strong rounded-full">
        <picture>
          <source srcset="/logo.webp" type="image/webp" />
          <img
            src="/logo.png"
            alt="Shivam Narthanalayam Logo"
            class="w-24 h-24 object-contain"
            width="96"
            height="96"
          />
        </picture>
      </div>
    </div>

    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold mb-6 leading-tight">
      <span class="text-accent-400 text-glow-gold">Shivam Narthanalayam</span><br/>
      <span class="text-2xl sm:text-3xl lg:text-4xl font-normal text-cream-100">Shruthi's Dance Academy</span>
    </h1>

    <p class="text-xl sm:text-2xl text-cream-200 mb-4 max-w-3xl mx-auto">
      Learn Authentic Bharatanatyam in the Pandanallur Bani Tradition
    </p>

    <p class="text-lg text-cream-300 mb-10 max-w-2xl mx-auto">
      Traditional Kalakshetra Style | Guru-Shishya Parampara | Award-Winning Teacher
    </p>

    <div class="flex flex-col sm:flex-row gap-4 justify-center">
      <a href="/contact" class="px-8 py-4 bg-accent-500 hover:bg-accent-600 text-primary-900 font-bold rounded-lg transition-all text-lg glow-gold shimmer-effect" style="box-shadow: 0 8px 25px rgba(255, 215, 0, 0.5), 0 4px 15px rgba(255, 215, 0, 0.3);">
        Book Your FREE Demo Class
      </a>
      <a href="/about" class="px-8 py-4 glass text-white font-semibold rounded-lg border-2 border-accent-400 transition-all text-lg hover:glow-gold">
        Learn More
      </a>
    </div>
  </div>
</section>

<!-- Quick Highlights -->
<section class="section-padding section-gradient-1">
  <div class="container-custom">
    <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
      {#each highlights as item}
        <div class="traditional-card p-6 text-center hover:scale-105 transition-transform">
          <div class="text-5xl mb-4">{item.icon}</div>
          <h3 class="font-bold text-lg mb-2 text-accent-400">{item.title}</h3>
          <p class="text-sm text-gray-300">{item.desc}</p>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- About Preview -->
<section class="section-padding section-gradient-2">
  <div class="container-custom">
    <div class="grid lg:grid-cols-2 gap-12 items-center">
      <div>
        <h2 class="section-title ornate-heading text-accent-400">About Shruthi Sekar</h2>
        <div class="h-1 w-24 bg-accent-500 mb-6"></div>
        <p class="text-lg mb-4 text-gray-200">
          Shruthi Sekar brings over a decade of training and 5 years of dedicated teaching experience
          in the authentic Pandanallur Bani (Kalakshetra style) of Bharatanatyam.
        </p>
        <p class="mb-6 text-gray-300">
          Having trained under renowned gurus Prakash Krishna (Cuddalore), Ratheesh Krishna (Chennai),
          and Sophia Ratheesh (Chennai), she is the recipient of the prestigious Abhinaya Rani Award (2006).
        </p>
        <a href="/about" class="inline-block px-6 py-3 bg-primary-600 hover:bg-primary-700 text-white font-semibold rounded-lg shadow-md hover:shadow-lg transition-all">
          Read Full Bio →
        </a>
      </div>
      <div class="rounded-2xl aspect-square overflow-hidden glow-maroon" style="box-shadow: 0 12px 40px rgba(128, 0, 32, 0.4), 0 6px 20px rgba(255, 215, 0, 0.2);">
        <img
          src="/gallery/gallery-1.jpeg"
          alt="Shruthi Sekar - Bharatanatyam Teacher at Shivam Narthanalayam"
          class="w-full h-full object-cover"
          width="600"
          height="600"
        />
      </div>
    </div>
  </div>
</section>

<!-- Online Classes Section -->
<section class="section-padding section-gradient-1">
  <div class="container-custom">
    <div class="text-center mb-12">
      <h2 class="section-title ornate-heading text-accent-400">Learn from Anywhere in the World</h2>
      <div class="h-1 w-24 bg-accent-500 mx-auto mb-4"></div>
      <p class="text-cream-200 text-lg max-w-2xl mx-auto">
        Join students from across the globe and experience authentic Bharatanatyam training — live, personal, and flexible.
      </p>
    </div>

    <div class="grid lg:grid-cols-2 gap-12 items-start">
      <!-- Features -->
      <div class="traditional-card p-8">
        <h3 class="text-xl font-bold text-accent-400 mb-6">What You Get</h3>
        <ul class="space-y-4">
          {#each [
            'Live interactive Zoom classes',
            'Personalized attention & corrections',
            'Flexible timings for global students',
            'Recorded sessions for practice',
            'Monthly progress assessments'
          ] as feature}
            <li class="flex items-center gap-3 text-gray-200">
              <span class="text-accent-400 text-xl font-bold flex-shrink-0">✅</span>
              <span class="text-lg">{feature}</span>
            </li>
          {/each}
        </ul>

        <div class="mt-8 pt-6 border-t border-white/10">
          <p class="text-sm text-cream-300 text-center italic">
            🌍 Students learning from: <span class="text-accent-400 font-semibold">Singapore · Sweden · Florida · Bangalore · Delhi</span>
          </p>
        </div>
      </div>

      <!-- Pricing -->
      <div class="space-y-4">
        <h3 class="text-xl font-bold text-accent-400 mb-6">Pricing Plans</h3>

        <!-- Trial -->
        <div class="traditional-card p-6 border-2 border-accent-500 relative overflow-hidden">
          <div class="absolute top-0 right-0 bg-accent-500 text-primary-900 text-xs font-bold px-3 py-1">START HERE</div>
          <div class="flex items-center justify-between">
            <div>
              <p class="text-lg font-bold text-white">Trial Class</p>
              <p class="text-sm text-cream-300">30 minutes · One-on-one</p>
            </div>
            <div class="text-right">
              <p class="text-3xl font-bold text-accent-400">FREE</p>
            </div>
          </div>
        </div>

        <!-- Group Offline -->
        <div class="traditional-card p-6">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-lg font-bold text-white">Group Offline</p>
              <p class="text-sm text-cream-300">Tue &amp; Thu or Sat &amp; Sun</p>
            </div>
            <div class="text-right">
              <p class="text-sm text-cream-300">Kids <span class="text-2xl font-bold text-accent-400">₹900</span></p>
              <p class="text-sm text-cream-300">Adults <span class="text-2xl font-bold text-accent-400">₹1,000</span></p>
              <p class="text-xs text-cream-300">/ month</p>
            </div>
          </div>
        </div>

        <!-- Group Online -->
        <div class="traditional-card p-6">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-lg font-bold text-white">Group Online</p>
              <p class="text-sm text-cream-300">Tue &amp; Thu or Sat &amp; Sun</p>
            </div>
            <div class="text-right">
              <p class="text-sm text-cream-300">Kids <span class="text-2xl font-bold text-accent-400">₹1,000</span></p>
              <p class="text-sm text-cream-300">Adults <span class="text-2xl font-bold text-accent-400">₹1,200</span></p>
              <p class="text-xs text-cream-300">/ month</p>
            </div>
          </div>
        </div>

        <!-- 1-on-1 -->
        <div class="traditional-card p-6">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-lg font-bold text-white">One-on-One Class</p>
              <p class="text-sm text-cream-300">Kids &amp; adults · Personal attention</p>
            </div>
            <div class="text-right">
              <p class="text-3xl font-bold text-accent-400">₹2,000</p>
              <p class="text-xs text-cream-300">/ month</p>
            </div>
          </div>
        </div>

        <p class="text-sm text-cream-300 text-center">For more details, call <a href="tel:+919600025105" class="text-accent-400 hover:text-accent-500 font-semibold">+91-9600025105</a></p>

        <a href="/contact" class="block w-full text-center px-8 py-4 bg-accent-500 hover:bg-accent-600 text-primary-900 font-bold rounded-lg transition-all text-lg mt-4 glow-gold shimmer-effect" style="box-shadow: 0 8px 25px rgba(255, 215, 0, 0.4);">
          Start Your FREE Online Trial Class
        </a>
      </div>
    </div>
  </div>
</section>

<!-- Testimonials -->
<section class="section-padding section-gradient-1">
  <div class="container-custom">
    <h2 class="section-title text-center mb-12 ornate-heading text-accent-400">What Our Students Say</h2>
    <div class="grid md:grid-cols-3 gap-8">
      {#each testimonials as item}
        <div class="traditional-card p-6">
          <div class="text-accent-500 mb-4 text-4xl">"</div>
          <p class="mb-4 italic text-gray-300">{item.quote}</p>
          <p class="font-semibold text-accent-400">— {item.name}</p>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- FAQ Section -->
<section class="section-padding section-gradient-2">
  <div class="container-custom max-w-3xl">
    <h2 class="section-title text-center mb-10 ornate-heading text-accent-400">Frequently Asked Questions</h2>
    <div class="space-y-4">
      {#each faqs as faq, i}
        <details class="traditional-card p-0 group">
          <summary class="flex items-center justify-between px-6 py-4 cursor-pointer list-none select-none">
            <span class="font-semibold text-accent-300">{faq.q}</span>
            <span class="ml-4 text-accent-400 text-xl transition-transform group-open:rotate-45">+</span>
          </summary>
          <p class="px-6 pb-5 text-gray-300 leading-relaxed">{faq.a}</p>
        </details>
      {/each}
    </div>
  </div>
</section>

<!-- CTA Section -->
<section class="section-padding section-gradient-1 text-white relative">
  <div class="absolute inset-0 bg-gradient-to-r from-primary-600/20 to-secondary-600/20"></div>
  <div class="container-custom text-center relative z-10">
    <h2 class="text-3xl sm:text-4xl font-bold mb-6">Ready to Begin Your Journey?</h2>
    <p class="text-xl mb-8 text-cream-100 max-w-2xl mx-auto">
      Experience the beauty and grace of Bharatanatyam. Book your FREE demo class today!
    </p>
    <div class="flex flex-col sm:flex-row gap-4 justify-center">
      <a href="/contact" class="px-8 py-4 bg-accent-500 hover:bg-accent-600 text-primary-900 font-bold rounded-lg shadow-xl hover:shadow-2xl transition-all text-lg">
        Contact Us Today
      </a>
      <a href="tel:+919600025105" class="px-8 py-4 bg-white/20 hover:bg-white/30 backdrop-blur-sm text-white font-semibold rounded-lg border-2 border-white transition-all text-lg">
        📞 +91-9600025105
      </a>
    </div>
  </div>
</section>
