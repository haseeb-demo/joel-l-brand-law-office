<script setup lang="ts">
/**
 * Joel L Brand Law Office - Professional Attorney Landing Page
 * 
 * Built with Nuxt 4, Vue 3, and Tailwind CSS v4.
 * Focused on conversion, accessibility, and professional legal presence.
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback for runtime data source
const b = computed(() => live.value || null)

// Reusable data helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = any>(val: unknown): T[] {
  return Array.isArray(val) ? val : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// 2. SEO & Metadata
const businessName = computed(() => cleanString(b.value?.title) || 'Joel L Brand Law Office')
const category = computed(() => cleanString(b.value?.category) || 'Attorney')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Phoenix')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || '')
const locationText = computed(() => borough.value ? `${borough.value}, ${city.value}` : city.value)

const seoTitle = computed(() => `${businessName.value} | ${category.value} in ${locationText.value}`)
const seoDesc = computed(() => {
  const rating = b.value?.review_rating ? `Rated ${b.value.review_rating}/5. ` : ''
  return `${rating}Professional legal services at ${businessName.value} in ${locationText.value}. ${category.value} dedicated to serving the local community.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDesc.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: safeNumber(b.value?.latitude),
      longitude: safeNumber(b.value?.longitude || b.value?.longtitude)
    },
    telephone: cleanString(b.value?.phone),
    image: b.value?.thumbnail,
    aggregateRating: b.value?.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

definePageMeta({
  colorMode: 'light'
})

// 3. Component Logic
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Handle "Today" in opening hours
const todayIndex = ref<number | null>(null)
onMounted(() => {
  todayIndex.value = new Date().getDay()
  
  // Close menu on escape
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeMenu()
  })
})

const weekdays = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

const handleContact = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'

  // Prepare mailto
  const recipient = b.value?.emails?.[0] || 'info@joellbrandlaw.com'
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = 'Your email application should have opened with your message ready.'
  } catch (err) {
    formStatus.value = 'error'
    formMessage.value = 'Could not open email application. Please contact us directly.'
  }
}

// Reviews Filtering
const reviews = computed(() => {
  const list = safeArray(b.value?.user_reviews)
  const unique = new Map()
  list.forEach(r => {
    if (r.review_id && !unique.has(r.review_id)) {
      unique.set(r.review_id, r)
    }
  })
  return Array.from(unique.values())
    .filter(r => r.Description || r.text_original)
    .slice(0, 6)
})

// Business Attributes (Enabled Only)
const attributes = computed(() => {
  const groups = safeArray(b.value?.about)
  const enabled: string[] = []
  groups.forEach(g => {
    safeArray(g.options).forEach(opt => {
      if (opt.enabled) enabled.push(opt.name)
    })
  })
  return enabled
})

// Imagery
const heroImage = computed(() => b.value?.thumbnail || '')
const galleryImages = computed(() => {
  const imgs = safeArray(b.value?.images).map(i => i.link || i)
  return [...new Set(imgs)].filter(Boolean).slice(0, 9)
})
const hasGallery = computed(() => galleryImages.value.length >= 3)
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100" 
       :style="{ 
         '--brand': '#1e3a8a', 
         '--brand-dark': '#172554', 
         '--brand-soft': '#eff6ff', 
         '--brand-ink': '#1e3a8a' 
       }">
    
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md focus:text-(--brand-ink) focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">
        <div class="flex items-center">
          <span class="text-xl font-bold tracking-tight text-slate-900 font-serif">
            {{ businessName }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center space-x-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a v-if="reviews.length" href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Location</a>
          <UButton 
            v-if="b?.phone"
            :to="`tel:${b.phone}`"
            size="md"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-lg shadow-sm px-5"
          >
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 rounded-md text-slate-600 hover:bg-slate-50 outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Open menu</span>
          <UIcon v-if="!isMenuOpen" name="i-lucide-menu" class="size-6" />
          <UIcon v-else name="i-lucide-x" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div 
        v-if="isMenuOpen" 
        id="mobile-menu"
        class="md:hidden bg-white border-b border-slate-100 py-4 px-4 space-y-4 shadow-xl"
      >
        <a href="#about" @click="closeMenu" class="block py-2 text-base font-medium text-slate-700">About</a>
        <a href="#services" @click="closeMenu" class="block py-2 text-base font-medium text-slate-700">Services</a>
        <a v-if="reviews.length" href="#reviews" @click="closeMenu" class="block py-2 text-base font-medium text-slate-700">Reviews</a>
        <a href="#location" @click="closeMenu" class="block py-2 text-base font-medium text-slate-700">Location</a>
        <a href="#contact" @click="closeMenu" class="block py-2 text-base font-medium text-slate-700">Contact Us</a>
        <UButton 
          v-if="b?.phone"
          block
          :to="`tel:${b.phone}`"
          size="lg"
          class="bg-(--brand) text-white font-bold py-3"
        >
          Call {{ b.phone }}
        </UButton>
      </div>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 sm:pt-20 sm:pb-32 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left">
              <UBadge v-if="category" variant="subtle" class="mb-4 bg-blue-100 text-(--brand-ink) font-semibold px-3 py-1 rounded-full uppercase tracking-wider text-xs">
                Professional {{ category }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 font-serif leading-tight text-pretty">
                {{ businessName }}
              </h1>
              <p class="mt-6 text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty leading-relaxed">
                Dedicated legal representation in the heart of {{ city }}. We provide experienced, reliable, and professional legal services tailored to the specific needs of our clients.
              </p>
              
              <!-- Ratings Highlight -->
              <div v-if="b?.review_rating" class="mt-8 flex items-center justify-center lg:justify-start space-x-4">
                <div class="flex items-center">
                  <UIcon 
                    v-for="i in 5" 
                    :key="i" 
                    name="i-lucide-star" 
                    class="size-5"
                    :class="i <= Math.floor(b.review_rating) ? 'text-yellow-400 fill-yellow-400' : 'text-slate-200'" 
                  />
                </div>
                <span class="text-sm font-medium text-slate-700">
                  {{ b.review_rating }} ({{ b.review_count }} Reviews)
                </span>
              </div>

              <div class="mt-10 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton 
                  href="#contact"
                  size="xl"
                  class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-8 py-4 rounded-xl shadow-lg transition-all"
                >
                  Book a Consultation
                </UButton>
                <UButton 
                  v-if="b?.phone"
                  :to="`tel:${b.phone}`"
                  variant="outline"
                  size="xl"
                  class="w-full sm:w-auto border-slate-200 text-slate-700 hover:bg-white font-semibold px-8 py-4 rounded-xl shadow-sm transition-all"
                >
                  Call {{ b.phone }}
                </UButton>
              </div>
            </div>

            <!-- Hero Visual -->
            <div class="relative group mx-auto lg:ml-auto w-full max-w-lg">
              <div class="absolute inset-0 bg-(--brand) rounded-3xl rotate-3 opacity-10 group-hover:rotate-1 transition-transform"></div>
              <div class="relative bg-white p-4 rounded-3xl shadow-2xl border border-slate-100 overflow-hidden aspect-video">
                <img 
                  v-if="heroImage"
                  :src="heroImage" 
                  :alt="businessName"
                  class="w-full h-full object-cover rounded-2xl"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center rounded-2xl">
                  <UIcon name="i-lucide-balance-beam" class="size-20 text-slate-300" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="flex justify-center mb-2">
                <UIcon name="i-lucide-award" class="size-8 text-(--brand-ink)" />
              </div>
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-widest">Category</p>
              <p class="mt-1 text-lg font-bold text-slate-900">{{ category }}</p>
            </div>
            <div class="text-center">
              <div class="flex justify-center mb-2">
                <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand-ink)" />
              </div>
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-widest">Location</p>
              <p class="mt-1 text-lg font-bold text-slate-900">{{ city }}</p>
            </div>
            <div class="text-center">
              <div class="flex justify-center mb-2">
                <UIcon name="i-lucide-clock" class="size-8 text-(--brand-ink)" />
              </div>
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-widest">Schedule</p>
              <p class="mt-1 text-lg font-bold text-slate-900">Mon - Fri</p>
            </div>
            <div class="text-center">
              <div class="flex justify-center mb-2">
                <UIcon name="i-lucide-accessibility" class="size-8 text-(--brand-ink)" />
              </div>
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-widest">Access</p>
              <p class="mt-1 text-lg font-bold text-slate-900">Accessible</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 font-serif leading-tight">
                Professional Legal Advocacy in Downtown {{ city }}
              </h2>
              <div class="mt-6 space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  At {{ businessName }}, we understand that navigating legal challenges requires not just expertise, but also a dedicated partner who understands your unique situation. 
                  Located at {{ b?.address }}, our office is a cornerstone of the legal community in {{ borough || city }}.
                </p>
                <p v-if="attributes.length">
                  Our facility is designed for accessibility and comfort, featuring 
                  <span class="font-medium text-slate-900">{{ attributes.join(', ') }}</span> 
                  to ensure all clients receive the support they need.
                </p>
                <div class="grid sm:grid-cols-2 gap-4 pt-4">
                  <div class="flex items-start">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-600 mt-1 shrink-0" />
                    <span class="ml-3 text-slate-700">Experienced Legal Counsel</span>
                  </div>
                  <div class="flex items-start">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-600 mt-1 shrink-0" />
                    <span class="ml-3 text-slate-700">Client-Centered Approach</span>
                  </div>
                  <div class="flex items-start">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-600 mt-1 shrink-0" />
                    <span class="ml-3 text-slate-700">Accessibility Compliant</span>
                  </div>
                  <div class="flex items-start">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-600 mt-1 shrink-0" />
                    <span class="ml-3 text-slate-700">Downtown Phoenix Location</span>
                  </div>
                </div>
              </div>
            </div>
            <div class="relative">
              <div class="bg-(--brand-soft) rounded-3xl p-8 sm:p-12 border border-blue-100">
                <blockquote class="text-xl font-medium text-(--brand-ink) italic font-serif">
                  "Joel did a great job with my case. Highly recommended."
                </blockquote>
                <div class="mt-6 flex items-center">
                  <UAvatar src="https://lh3.googleusercontent.com/a-/ALV-UjWMJT1a9Heun57AnRY6pJEevTdUvhua-m77FLwU5Gpd8pg7Pw06=s120-c-rp-mo-ba12-br100" alt="EastValley2A" />
                  <div class="ml-4">
                    <p class="font-bold text-slate-900">EastValley2A</p>
                    <p class="text-sm text-slate-500">Verified Review</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 sm:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 font-serif">Our Legal Services</h2>
            <p class="mt-4 text-lg text-slate-600">
              Providing comprehensive legal support and representation for individuals and businesses in Arizona.
            </p>
          </div>

          <div class="mt-16 grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-50 rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-briefcase" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">General Practice</h3>
              <p class="mt-3 text-slate-600 leading-relaxed">
                As a versatile {{ category }}, Joel Brand handles a wide range of legal matters with professionalism and attention to detail.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-50 rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-gavel" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Legal Representation</h3>
              <p class="mt-3 text-slate-600 leading-relaxed">
                Aggressive and strategic advocacy in legal disputes. Clients highly recommend our services for case management.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-50 rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-scale" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Consultation</h3>
              <p class="mt-3 text-slate-600 leading-relaxed">
                Professional advice to help you understand your rights and options. Contact us to schedule a discussion about your case.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="hasGallery" class="py-20 sm:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-center text-3xl font-bold text-slate-900 font-serif mb-12">Gallery</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="aspect-square rounded-2xl overflow-hidden bg-slate-100">
              <img 
                :src="img" 
                alt="Business Image" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" 
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section v-if="reviews.length" id="reviews" class="py-20 sm:py-32 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 font-serif">Client Testimonials</h2>
              <p class="mt-4 text-lg text-slate-600">What our clients have to say about their experience.</p>
            </div>
            <div v-if="b?.review_rating" class="mt-6 md:mt-0 flex items-center bg-slate-50 px-6 py-3 rounded-2xl border border-slate-100">
              <span class="text-3xl font-bold text-slate-900 mr-4">{{ b.review_rating }}</span>
              <div>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" :class="i > Math.floor(b.review_rating) ? 'opacity-20' : ''" />
                </div>
                <p class="text-xs font-semibold text-slate-500 mt-1 uppercase">{{ b.review_count }} TOTAL REVIEWS</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in reviews" 
              :key="review.review_id"
              class="bg-slate-50 p-8 rounded-2xl border border-slate-100 flex flex-col h-full"
            >
              <div class="flex items-center mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div class="ml-4">
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex mb-4 text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" :class="i > (review.Rating || 5) ? 'opacity-20' : ''" />
              </div>
              <p class="text-slate-600 italic leading-relaxed">
                "{{ review.Description || review.text_original }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid CTA -->
      <section class="py-16 bg-(--brand)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl font-bold text-white font-serif">Ready to discuss your legal needs?</h2>
          <p class="mt-4 text-blue-100 text-lg">Contact Joel L Brand Law Office today for professional assistance.</p>
          <div class="mt-10 flex flex-col sm:flex-row items-center justify-center gap-4">
            <UButton 
              v-if="b?.phone"
              :to="`tel:${b.phone}`"
              size="xl"
              class="w-full sm:w-auto bg-white text-(--brand-ink) font-bold px-8 py-4 rounded-xl"
            >
              Call {{ b.phone }}
            </UButton>
            <UButton 
              href="#contact"
              size="xl"
              variant="outline"
              class="w-full sm:w-auto border-white text-white hover:bg-white/10 font-bold px-8 py-4 rounded-xl"
            >
              Email Us
            </UButton>
          </div>
        </div>
      </section>

      <!-- Details: Hours & Location -->
      <section id="location" class="py-20 sm:py-32 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 font-serif mb-8">Business Hours</h2>
              <div class="bg-slate-50 rounded-2xl overflow-hidden border border-slate-100">
                <table class="w-full text-left">
                  <tbody class="divide-y divide-slate-200">
                    <tr 
                      v-for="(day, index) in weekdays" 
                      :key="day"
                      :class="todayIndex === index ? 'bg-blue-50/50' : ''"
                    >
                      <td class="px-6 py-4 font-semibold text-slate-700">
                        {{ day }}
                        <span v-if="todayIndex === index" class="ml-2 text-xs font-bold text-(--brand-ink) uppercase tracking-wider">Today</span>
                      </td>
                      <td class="px-6 py-4 text-slate-600 text-right">
                        <template v-if="b?.open_hours?.[day]">
                          {{ Array.isArray(b.open_hours[day]) ? b.open_hours[day].join(', ') : b.open_hours[day] }}
                        </template>
                        <template v-else>Closed</template>
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>

            <!-- Location -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 font-serif mb-8">Location & Access</h2>
              <div class="space-y-6">
                <div class="flex items-start">
                  <div class="size-10 bg-blue-100 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div class="ml-4">
                    <p class="font-bold text-slate-900">Office Address</p>
                    <p class="text-slate-600 leading-relaxed">{{ b?.address || '45 W Jefferson St #804, Phoenix, AZ 85003' }}</p>
                  </div>
                </div>
                
                <!-- Map -->
                <div class="aspect-video w-full bg-slate-100 rounded-2xl overflow-hidden border border-slate-100 shadow-sm">
                  <iframe
                    v-if="b?.address"
                    width="100%"
                    height="100%"
                    style="border:0"
                    loading="lazy"
                    allowfullscreen
                    referrerpolicy="no-referrer-when-downgrade"
                    :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address)}`"
                  ></iframe>
                </div>

                <UButton 
                  v-if="b?.address"
                  :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`"
                  target="_blank"
                  block
                  size="lg"
                  variant="solid"
                  class="bg-slate-900 text-white font-bold py-3 hover:bg-slate-800"
                >
                  <UIcon name="i-lucide-navigation" class="mr-2" />
                  Get Directions
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section v-if="attributes.length" class="py-20 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 font-serif text-center mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl border border-slate-100 shadow-sm [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer focus:outline-hidden">
                <h3 class="text-lg font-bold text-slate-900">Is the office wheelchair accessible?</h3>
                <UIcon name="i-lucide-plus" class="size-5 text-slate-400 group-open:rotate-45 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Yes, our office features wheelchair-accessible entrances, restrooms, and a parking lot to ensure all our clients can visit us comfortably.
              </p>
            </details>
            <details class="group bg-white p-6 rounded-2xl border border-slate-100 shadow-sm [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer focus:outline-hidden">
                <h3 class="text-lg font-bold text-slate-900">Where is the law office located?</h3>
                <UIcon name="i-lucide-plus" class="size-5 text-slate-400 group-open:rotate-45 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                We are located at 45 W Jefferson St, Suite 804, in Downtown Phoenix, Arizona (85003).
              </p>
            </details>
            <details class="group bg-white p-6 rounded-2xl border border-slate-100 shadow-sm [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer focus:outline-hidden">
                <h3 class="text-lg font-bold text-slate-900">How can I schedule a consultation?</h3>
                <UIcon name="i-lucide-plus" class="size-5 text-slate-400 group-open:rotate-45 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                You can schedule a consultation by calling us directly at {{ b?.phone }} or by using our contact form below to send an email.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-20 sm:py-32 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 font-serif">Get in Touch</h2>
              <p class="mt-4 text-lg text-slate-600">
                Have a legal question? Please fill out the form, and we will get back to you as soon as possible.
              </p>
              
              <div class="mt-12 space-y-8">
                <div class="flex items-center">
                  <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div class="ml-6">
                    <p class="text-sm font-semibold text-slate-500 uppercase tracking-widest">Call Us</p>
                    <a v-if="b?.phone" :href="`tel:${b.phone}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink)">{{ b.phone }}</a>
                  </div>
                </div>
                <div class="flex items-center">
                  <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div class="ml-6">
                    <p class="text-sm font-semibold text-slate-500 uppercase tracking-widest">Email Us</p>
                    <p class="text-xl font-bold text-slate-900">{{ b?.emails?.[0] || 'info@joellbrandlaw.com' }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form -->
            <div class="bg-white p-8 sm:p-10 rounded-3xl border border-slate-100 shadow-xl">
              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="sr-only" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                      placeholder="Jane Doe"
                    />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                      placeholder="jane@example.com"
                    />
                  </div>
                </div>
                <div>
                  <label for="phone" class="block text-sm font-bold text-slate-700 mb-2">Phone Number</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                    placeholder="(555) 000-0000"
                  />
                </div>
                <div>
                  <label for="message" class="block text-sm font-bold text-slate-700 mb-2">How can we help? *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    rows="4" 
                    required 
                    maxlength="2000"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all resize-none"
                    placeholder="Briefly describe your legal needs..."
                  ></textarea>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm border border-green-100" aria-live="polite">
                  {{ formMessage }}
                </div>
                <div v-if="formStatus === 'error'" class="p-4 bg-red-50 text-red-700 rounded-xl text-sm border border-red-100" aria-live="polite">
                  {{ formMessage }}
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    block
                    size="xl"
                    :disabled="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-all"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin mr-2" />
                    {{ formStatus === 'sending' ? 'Opening Email app...' : 'Send Message' }}
                  </UButton>
                  <p class="mt-4 text-xs text-slate-400 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-12 border-b border-slate-800 pb-12 mb-12">
          <div class="lg:col-span-2">
            <p class="text-2xl font-bold font-serif">{{ businessName }}</p>
            <p class="mt-4 text-slate-400 max-w-sm leading-relaxed">
              Professional legal representation serving the {{ city }} community with integrity and dedication. 
              Our office is fully wheelchair accessible to accommodate all clients.
            </p>
          </div>
          <div>
            <p class="font-bold uppercase tracking-widest text-sm mb-6 text-slate-500">Contact</p>
            <ul class="space-y-4 text-slate-400">
              <li class="flex items-start">
                <UIcon name="i-lucide-map-pin" class="size-4 mr-3 mt-1 text-slate-600" />
                <span>{{ b?.address }}</span>
              </li>
              <li v-if="b?.phone" class="flex items-center">
                <UIcon name="i-lucide-phone" class="size-4 mr-3 text-slate-600" />
                <a :href="`tel:${b.phone}`" class="hover:text-white">{{ b.phone }}</a>
              </li>
            </ul>
          </div>
          <div>
            <p class="font-bold uppercase tracking-widest text-sm mb-6 text-slate-500">Quick Links</p>
            <ul class="space-y-4 text-slate-400">
              <li><a href="#about" class="hover:text-white">About Us</a></li>
              <li><a href="#services" class="hover:text-white">Our Services</a></li>
              <li><a href="#location" class="hover:text-white">Location</a></li>
              <li><a href="#contact" class="hover:text-white">Contact Us</a></li>
            </ul>
          </div>
        </div>
        <div class="flex flex-col md:flex-row justify-between items-center text-sm text-slate-500 space-y-4 md:space-y-0">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex space-x-6">
            <span v-if="b?.plus_code">{{ b.plus_code }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 flex gap-3 shadow-[0_-4px_12px_rgba(0,0,0,0.05)] pb-[env(safe-area-inset-bottom)]">
      <UButton 
        v-if="b?.phone"
        :to="`tel:${b.phone}`"
        size="lg"
        class="grow bg-(--brand) text-white font-bold"
      >
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call
      </UButton>
      <UButton 
        v-if="b?.address"
        :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`"
        size="lg"
        variant="outline"
        class="grow border-slate-200 text-slate-700 font-bold"
      >
        <UIcon name="i-lucide-navigation" class="mr-2" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom Serif for Professional Feel */
.font-serif {
  font-family: ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
}
</style>
</template>
