<script setup lang="ts">
/**
 * Bella Construction. - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

// 1. Data Fetching & Normalization
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const data = liveData.value || {}
  return {
    title: data.title || 'Bella Construction.',
    category: data.category || 'Construction Company',
    categories: Array.isArray(data.categories) ? data.categories : [],
    description: data.description || '',
    phone: data.phone || '',
    address: data.address || '',
    complete_address: data.complete_address || {},
    latitude: typeof data.latitude === 'number' ? data.latitude : null,
    longitude: typeof data.longitude === 'number' ? data.longitude : (typeof data.longtitude === 'number' ? data.longtitude : null),
    review_rating: data.review_rating || 0,
    review_count: data.review_count || 0,
    open_hours: data.open_hours || {},
    timezone: data.timezone || 'America/Los_Angeles',
    thumbnail: data.thumbnail || '',
    images: Array.isArray(data.images) ? data.images : [],
    user_reviews: Array.isArray(data.user_reviews) ? data.user_reviews : [],
    about: Array.isArray(data.about) ? data.about : []
  }
})

// 2. SEO & Metadata
const city = b.value.complete_address?.city || 'Fresno'
const state = b.value.complete_address?.state || 'CA'
const seoTitle = `${b.value.title} | ${b.value.category} in ${city}, ${state}`
const seoDesc = `Professional solar panel installation and construction services in ${city}. Highly rated ${b.value.category} known for quality, efficiency, and expert solar solutions.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc,
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

// 3. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street || '',
      addressLocality: b.value.complete_address?.city || '',
      addressRegion: b.value.complete_address?.state || '',
      postalCode: b.value.complete_address?.postal_code || '',
      addressCountry: b.value.complete_address?.country || 'US'
    },
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    ratingValue: b.value.review_rating,
    reviewCount: b.value.review_count,
    priceRange: '$$',
    image: b.value.thumbnail || undefined
  })
])

definePageMeta({
  colorMode: 'light'
})

// 4. State & Refs
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const errors = reactive({
  name: '',
  email: '',
  message: ''
})

// 5. Utilities
const validateEmail = (email: string) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)

const formatTime = (timeStr: string) => {
  if (!timeStr) return ''
  return timeStr.replace(/\s+/g, ' ').trim()
}

const getMapsUrl = () => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/search/?api=1&query=${b.value.latitude},${b.value.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
}

const getDirectionsUrl = () => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude}`
  }
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value.address)}`
}

// 6. Lifecycle & Actions
onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: b.value.timezone
    })
    todayDay.value = formatter.format(new Date())
  } catch (e) {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }

  // Keyboard accessibility for mobile menu
  const handleEscape = (e: KeyboardEvent) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  }
  window.addEventListener('keydown', handleEscape)
  onUnmounted(() => window.removeEventListener('keydown', handleEscape))
})

const handleContactSubmit = () => {
  // Reset errors
  errors.name = ''
  errors.email = ''
  errors.message = ''
  
  // Validation
  let hasError = false
  if (!form.name.trim()) { errors.name = 'Name is required'; hasError = true }
  if (!form.email.trim() || !validateEmail(form.email)) { errors.email = 'Valid email is required'; hasError = true }
  if (!form.message.trim()) { errors.message = 'Message is required'; hasError = true }
  
  if (hasError) return

  // Honeypot check
  if (form.website) {
    contactStatus.value = 'success'
    return
  }

  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:bellaconstructionfresno@gmail.com?subject=${subject}&body=${body}`
  
  // Open email client
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 500)
}

const navigation = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'FAQ', href: '#faq' },
  { name: 'Contact', href: '#contact' }
]

const highlights = [
  { label: 'Rating', value: `${b.value.review_rating}/5`, icon: 'i-lucide-star' },
  { label: 'Reviews', value: b.value.review_count, icon: 'i-lucide-message-square' },
  { label: 'Area', value: b.value.complete_address?.city || 'Fresno', icon: 'i-lucide-map-pin' },
  { label: 'Response', value: '24/7 Available', icon: 'i-lucide-clock' }
]

const services = [
  {
    title: 'Solar Energy Systems',
    desc: 'Expert installation of high-efficiency solar panels. We specialize in custom 7kW to 10kW systems tailored for residential energy independence.',
    icon: 'i-lucide-sun'
  },
  {
    title: 'General Construction',
    desc: 'Full-service construction solutions including structural improvements, renovations, and site preparation with professional-grade finishing.',
    icon: 'i-lucide-hard-hat'
  },
  {
    title: 'Consultation',
    desc: 'No-obligation consultations to evaluate your property for solar potential or construction needs. We provide transparent, expert advice.',
    icon: 'i-lucide-clipboard-list'
  }
]

const faqItems = [
  { label: 'What kind of solar systems do you install?', content: 'We specialize in residential solar systems, typically ranging from 7kW to 10kW, though we can customize for any home size.' },
  { label: 'Do you offer free consultations?', content: 'Yes, we provide no-obligation solar and construction consultations to help you compare options and understand your property\'s potential.' },
  { label: 'What are your operating hours?', content: 'Bella Construction is available 24 hours a day, 7 days a week to ensure we can meet our clients\' needs at any time.' },
  { label: 'Where are you located?', content: `We are located at ${b.value.address} in Fresno, CA.` },
  { label: 'Is your location accessible?', content: 'Yes, our facility features wheelchair accessible entrances and a wheelchair accessible parking lot.' }
]

const images = computed(() => {
  const list = []
  if (b.value.thumbnail) list.push({ url: b.value.thumbnail, alt: 'Bella Construction Premises' })
  // Add other images if they existed, but for now we only have thumbnail
  return list
})

const reviews = computed(() => b.value.user_reviews.slice(0, 6))

const weekDays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

// Brand color vars
const brandStyles = {
  '--brand': '#1e40af', // Blue 800
  '--brand-dark': '#1e3a8a', // Blue 900
  '--brand-soft': '#eff6ff', // Blue 50
  '--brand-ink': '#1e3a8a'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100" :style="brandStyles">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Main navigation">
        <a href="#" class="flex items-center gap-2 group outline-hidden focus-visible:ring-2 ring-blue-600 rounded-md">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0 shadow-sm">
            <UIcon name="i-lucide-hard-hat" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in navigation" :key="item.name" :href="item.href" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors py-2 outline-hidden focus-visible:ring-2 ring-blue-600 rounded-md">
            {{ item.name }}
          </a>
          <UButton :to="`tel:${b.phone}`" color="blue" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg outline-hidden focus-visible:ring-2 ring-blue-600"
                :aria-expanded="isMenuOpen" aria-controls="mobile-menu" aria-label="Toggle menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav Overlay -->
      <transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-full left-0 right-0 bg-white border-b border-slate-100 shadow-xl md:hidden overflow-hidden">
          <div class="px-4 py-6 flex flex-col gap-4">
            <a v-for="item in navigation" :key="item.name" :href="item.href" @click="isMenuOpen = false"
               class="text-lg font-medium text-slate-900 py-3 px-4 hover:bg-slate-50 rounded-xl transition-colors">
              {{ item.name }}
            </a>
            <UButton :to="`tel:${b.phone}`" block size="xl" class="bg-(--brand) text-white py-4 mt-2">
              {{ b.phone }}
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 md:pt-32 md:pb-40">
        <!-- Background Accents -->
        <div class="absolute top-0 right-0 -translate-y-1/2 translate-x-1/2 w-96 h-96 bg-blue-50 rounded-full blur-3xl opacity-50 -z-10" />
        <div class="absolute bottom-0 left-0 translate-y-1/2 -translate-x-1/2 w-64 h-64 bg-slate-100 rounded-full blur-3xl opacity-50 -z-10" />

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left">
              <UBadge variant="soft" color="blue" size="lg" class="mb-6 font-semibold uppercase tracking-wider text-xs">
                {{ b.category }} & Solar Specialists
              </UBadge>
              <h1 class="text-5xl md:text-7xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1] mb-6">
                {{ b.title }}
              </h1>
              <p class="text-xl text-slate-600 max-w-xl mx-auto lg:mx-0 mb-10 text-pretty leading-relaxed">
                Expert construction and solar panel installation in Fresno. We build sustainable futures with professional, knowledgeable service and clean job sites.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 rounded-full font-bold shadow-lg shadow-blue-200 transition-all hover:-translate-y-0.5">
                  Get a Free Consultation
                </UButton>
                <UButton :href="getDirectionsUrl()" target="_blank" variant="outline" size="xl" class="border-2 border-slate-200 hover:bg-slate-50 text-slate-900 px-8 h-14 rounded-full font-bold transition-all">
                  Visit Our Office
                </UButton>
              </div>
              
              <div v-if="b.review_rating" class="mt-12 flex items-center justify-center lg:justify-start gap-4">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="i > Math.floor(b.review_rating) ? 'opacity-30' : ''" />
                </div>
                <p class="text-sm font-medium text-slate-500">
                  <span class="text-slate-900 font-bold">{{ b.review_rating }} Rating</span> from {{ b.review_count }} happy customers
                </p>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-[4/3] rounded-3xl overflow-hidden shadow-2xl bg-slate-100 ring-1 ring-slate-200">
                <img v-if="b.thumbnail" :src="b.thumbnail" :alt="b.title" 
                     class="w-full h-full object-cover" 
                     fetchpriority="high" loading="eager" decoding="async" referrerpolicy="no-referrer"
                     @error="(e: any) => e.target.style.display = 'none'" />
                <div v-else class="w-full h-full flex flex-col items-center justify-center bg-linear-to-br from-slate-100 to-slate-200 text-slate-400 p-12 text-center">
                  <UIcon name="i-lucide-hard-hat" class="size-20 mb-4 opacity-20" />
                  <p class="text-lg font-medium opacity-50">Professional Construction & Solar Solutions</p>
                </div>
              </div>
              <!-- Floating Card -->
              <div class="absolute -bottom-6 -left-6 md:-left-12 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block animate-bounce-slow">
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-green-100 rounded-full flex items-center justify-center text-green-600">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900 leading-none mb-1">Professional & Clean</p>
                    <p class="text-xs text-slate-500">Reviewers' top compliment</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Grid -->
      <section class="py-12 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="stat in highlights" :key="stat.label" class="text-center group">
              <div class="size-12 bg-white rounded-2xl flex items-center justify-center text-(--brand-ink) mx-auto mb-4 shadow-sm border border-slate-200 transition-transform group-hover:scale-110">
                <UIcon :name="stat.icon" class="size-6" />
              </div>
              <p class="text-2xl font-bold text-slate-900">{{ stat.value }}</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">{{ stat.label }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Our Services</h2>
            <p class="text-3xl md:text-5xl font-extrabold text-slate-900 tracking-tight">Built to Last. Powered by the Sun.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.title" 
                 class="group p-8 rounded-3xl bg-white border border-slate-100 shadow-xs hover:shadow-xl transition-all hover:-translate-y-1">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-2xl font-bold text-slate-900 mb-4">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Why Us Section -->
      <section id="about" class="py-24 bg-slate-900 text-white scroll-mt-20 overflow-hidden relative">
        <div class="absolute top-0 left-0 w-full h-full opacity-5 pointer-events-none">
          <div class="absolute inset-0 bg-[url('https://www.transparenttextures.com/patterns/carbon-fibre.png')]"></div>
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-4xl md:text-5xl font-extrabold tracking-tight mb-8">
                Your Trusted Partner for <span class="text-blue-400">Energy Independence</span>
              </h2>
              <div class="space-y-6 text-slate-300 text-lg leading-relaxed">
                <p>
                  Bella Construction is Fresno's premier choice for residential solar energy and construction solutions. With a focus on professionalism and deep industry knowledge, we help homeowners transition to clean energy with ease.
                </p>
                <p>
                  Our customers consistently highlight our efficient work ethic and commitment to maintaining a clean work environment. We believe that your home deserves the best, which is why we offer no-obligation consultations to ensure you get exactly what you need.
                </p>
              </div>
              
              <div class="mt-10 space-y-4">
                <div v-for="item in ['Professional 10kW & 7kW Solar Systems', 'Knowledgeable & Certified Technicians', 'Fast Completion & Clean Site Sites', 'Wheelchair Accessible Facility']" :key="item" class="flex items-center gap-3">
                  <div class="size-6 bg-blue-500/20 rounded-full flex items-center justify-center text-blue-400">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium">{{ item }}</span>
                </div>
              </div>
              
              <div class="mt-12 flex items-center gap-8">
                <div>
                  <p class="text-4xl font-bold text-white leading-none">8</p>
                  <p class="text-sm text-slate-400 mt-1 uppercase tracking-wider">Happy Reviews</p>
                </div>
                <div class="w-px h-12 bg-slate-800"></div>
                <div>
                  <p class="text-4xl font-bold text-white leading-none">4.5</p>
                  <p class="text-sm text-slate-400 mt-1 uppercase tracking-wider">Average Rating</p>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="aspect-square bg-slate-800 rounded-3xl flex flex-col items-center justify-center p-8 text-center ring-1 ring-slate-700 shadow-2xl">
                  <UIcon name="i-lucide-sun" class="size-12 text-amber-400 mb-4" />
                  <p class="font-bold">7.1kW - 10kW Systems</p>
                </div>
                <div class="aspect-square bg-slate-800 rounded-3xl flex flex-col items-center justify-center p-8 text-center ring-1 ring-slate-700">
                  <UIcon name="i-lucide-shield-check" class="size-12 text-blue-400 mb-4" />
                  <p class="font-bold">Fully Insured & Professional</p>
                </div>
              </div>
              <div class="space-y-4">
                <div class="aspect-square bg-blue-600 rounded-3xl flex flex-col items-center justify-center p-8 text-center shadow-xl shadow-blue-900/50">
                  <UIcon name="i-lucide-calendar-days" class="size-12 text-white mb-4" />
                  <p class="font-bold">24/7 Availability</p>
                </div>
                <div class="aspect-square bg-slate-800 rounded-3xl flex flex-col items-center justify-center p-8 text-center ring-1 ring-slate-700">
                  <UIcon name="i-lucide-award" class="size-12 text-slate-400 mb-4" />
                  <p class="font-bold">Local Experts since 2016</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Testimonials</h2>
              <p class="text-3xl md:text-5xl font-extrabold text-slate-900 tracking-tight">What Our Clients Say</p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 p-4 rounded-2xl border border-slate-100">
              <div class="text-center pr-4 border-r border-slate-200">
                <p class="text-3xl font-black text-slate-900 leading-none">4.5</p>
                <p class="text-xs font-bold text-slate-500 uppercase tracking-tighter mt-1">Average</p>
              </div>
              <div class="flex flex-col gap-1">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" :class="i > 4 ? 'opacity-30' : ''" />
                </div>
                <p class="text-xs font-medium text-slate-500">Based on {{ b.review_count }} reviews</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in reviews" :key="review.review_id" 
                 class="p-8 rounded-3xl bg-white border border-slate-100 shadow-xs flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="ring-2 ring-slate-50" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name || 'Anonymous' }}</p>
                  <p class="text-xs text-slate-500">{{ review.When || 'Recently' }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" :class="i > (review.Rating || 0) ? 'opacity-20' : ''" />
              </div>
              <p v-if="review.Description" class="text-slate-600 leading-relaxed italic mb-4">
                "{{ review.Description }}"
              </p>
              <p v-else class="text-slate-400 italic">Rated 5 stars</p>
              <div class="mt-auto pt-6 border-t border-slate-50 flex items-center gap-2 text-(--brand-ink)">
                <UIcon name="i-lucide-check-circle" class="size-4" />
                <span class="text-xs font-bold uppercase tracking-widest">Verified Customer</span>
              </div>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <UButton :to="liveData?.link" target="_blank" variant="link" class="text-slate-500 hover:text-(--brand-ink) font-semibold flex items-center gap-2 mx-auto">
              Read all Google reviews <UIcon name="i-lucide-external-link" class="size-4" />
            </UButton>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12">
            
            <!-- Hours -->
            <div class="bg-white p-10 rounded-3xl shadow-sm border border-slate-100">
              <div class="flex items-center gap-4 mb-8">
                <div class="size-12 bg-blue-50 rounded-2xl flex items-center justify-center text-blue-600">
                  <UIcon name="i-lucide-clock" class="size-6" />
                </div>
                <h2 class="text-2xl font-bold text-slate-900">Operating Hours</h2>
              </div>
              
              <div class="space-y-4">
                <div v-for="day in weekDays" :key="day" 
                     class="flex items-center justify-between py-3 border-b border-slate-50 last:border-0"
                     :class="todayDay === day ? 'bg-blue-50/50 -mx-4 px-4 rounded-lg' : ''">
                  <div class="flex items-center gap-3">
                    <span class="font-semibold" :class="todayDay === day ? 'text-blue-700' : 'text-slate-700'">{{ day }}</span>
                    <UBadge v-if="todayDay === day" size="xs" color="blue" variant="solid">Today</UBadge>
                  </div>
                  <span v-if="b.open_hours?.[day]" class="text-slate-600 font-medium">
                    {{ Array.isArray(b.open_hours[day]) ? b.open_hours[day].join(', ') : b.open_hours[day] }}
                  </span>
                  <span v-else class="text-slate-400">Closed</span>
                </div>
              </div>
              
              <div class="mt-10 p-6 bg-slate-900 rounded-2xl text-white">
                <div class="flex items-center gap-4">
                  <UIcon name="i-lucide-phone-call" class="size-8 text-blue-400" />
                  <div>
                    <p class="text-sm font-medium text-slate-400">24/7 Emergency & Service Line</p>
                    <a :href="`tel:${b.phone}`" class="text-xl font-bold hover:text-blue-300 transition-colors">{{ b.phone }}</a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map & Directions -->
            <div class="flex flex-col">
              <div class="bg-white p-10 rounded-3xl shadow-sm border border-slate-100 mb-6 flex-grow">
                <div class="flex items-center gap-4 mb-8">
                  <div class="size-12 bg-green-50 rounded-2xl flex items-center justify-center text-green-600">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <h2 class="text-2xl font-bold text-slate-900">Find Us</h2>
                </div>
                
                <p class="text-lg font-medium text-slate-700 mb-6">{{ b.address }}</p>
                
                <div class="aspect-video rounded-2xl overflow-hidden bg-slate-100 ring-1 ring-slate-200 mb-8 relative">
                  <iframe v-if="b.latitude && b.longitude"
                    class="absolute inset-0 w-full h-full border-0"
                    loading="lazy"
                    allowfullscreen
                    referrerpolicy="no-referrer-when-downgrade"
                    :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longitude}&center=${b.latitude},${b.longitude}&zoom=15`"
                  ></iframe>
                  <div v-else class="absolute inset-0 flex items-center justify-center p-8 text-center text-slate-400">
                    <div class="max-w-xs">
                      <UIcon name="i-lucide-map" class="size-12 mx-auto mb-4 opacity-20" />
                      <p>View on Google Maps for interactive navigation and street view.</p>
                    </div>
                  </div>
                </div>
                
                <div class="grid grid-cols-2 gap-4">
                  <UButton :href="getMapsUrl()" target="_blank" size="lg" block color="white" variant="outline" class="h-14 font-bold border-2">
                    <UIcon name="i-lucide-map" class="mr-2" /> View Map
                  </UButton>
                  <UButton :href="getDirectionsUrl()" target="_blank" size="lg" block color="blue" class="bg-(--brand) h-14 font-bold">
                    <UIcon name="i-lucide-navigation" class="mr-2" /> Directions
                  </UButton>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section id="faq" class="py-24 scroll-mt-20">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">FAQ</h2>
            <p class="text-3xl font-extrabold text-slate-900">Common Questions</p>
          </div>
          
          <UAccordion :items="faqItems" class="space-y-4">
            <template #default="{ item, open }">
              <UButton color="white" variant="ghost" class="w-full justify-between py-6 px-4 rounded-2xl border border-slate-100 hover:bg-slate-50 transition-all text-left">
                <span class="text-lg font-bold text-slate-900">{{ item.label }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform duration-200" :class="[open && 'rotate-180']" />
              </UButton>
            </template>
            <template #item="{ item }">
              <div class="px-6 py-4 text-slate-600 leading-relaxed bg-slate-50 rounded-b-2xl -mt-4 mb-4 border-x border-b border-slate-100">
                {{ item.content }}
              </div>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-slate-900 rounded-[3rem] p-8 md:p-16 text-white overflow-hidden relative">
            <div class="absolute top-0 right-0 w-1/3 h-full bg-blue-600/10 skew-x-12 translate-x-1/2"></div>
            
            <div class="grid lg:grid-cols-2 gap-16 relative z-10">
              <div>
                <h2 class="text-4xl md:text-5xl font-extrabold tracking-tight mb-8">Let's start your <br /><span class="text-blue-400">next project</span></h2>
                <p class="text-xl text-slate-300 mb-12 max-w-md">Ready for solar energy or looking for professional construction work? We're here to help 24/7.</p>
                
                <div class="space-y-8">
                  <div v-if="b.phone" class="flex items-center gap-6 group">
                    <div class="size-14 bg-white/10 rounded-2xl flex items-center justify-center text-blue-400 group-hover:bg-blue-600 group-hover:text-white transition-all">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-medium text-slate-400 uppercase tracking-widest">Call Directly</p>
                      <a :href="`tel:${b.phone}`" class="text-2xl font-bold hover:text-blue-400 transition-colors">{{ b.phone }}</a>
                    </div>
                  </div>
                  
                  <div class="flex items-center gap-6 group">
                    <div class="size-14 bg-white/10 rounded-2xl flex items-center justify-center text-blue-400 group-hover:bg-blue-600 group-hover:text-white transition-all">
                      <UIcon name="i-lucide-mail" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-medium text-slate-400 uppercase tracking-widest">Email Us</p>
                      <p class="text-xl font-bold">bellaconstructionfresno@gmail.com</p>
                    </div>
                  </div>

                  <div class="flex items-center gap-6 group">
                    <div class="size-14 bg-white/10 rounded-2xl flex items-center justify-center text-blue-400 group-hover:bg-blue-600 group-hover:text-white transition-all">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-medium text-slate-400 uppercase tracking-widest">Visit Office</p>
                      <p class="text-xl font-bold text-pretty">{{ b.address }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Contact Form -->
              <div class="bg-white rounded-3xl p-8 md:p-10 text-slate-900 shadow-2xl">
                <div v-if="contactStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center animate-fade-in">
                  <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mb-6">
                    <UIcon name="i-lucide-check-check" class="size-10" />
                  </div>
                  <h3 class="text-2xl font-bold mb-4">Email App Opened!</h3>
                  <p class="text-slate-600 mb-8">Your email application should have opened with your message. If it didn't, please email us directly at <strong>bellaconstructionfresno@gmail.com</strong>.</p>
                  <UButton @click="contactStatus = 'idle'" color="slate" variant="soft" class="px-8">Send another message</UButton>
                </div>

                <form v-else @submit.prevent="handleContactSubmit" class="space-y-5">
                  <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-6">Send an Inquiry</p>
                  
                  <div class="grid md:grid-cols-2 gap-5">
                    <div>
                      <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Name *</label>
                      <input v-model="form.name" type="text" id="name" required maxlength="100"
                        class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:ring-2 ring-blue-500 outline-hidden transition-all placeholder:text-slate-400"
                        placeholder="John Doe" :aria-invalid="!!errors.name" aria-describedby="name-error" />
                      <p v-if="errors.name" id="name-error" class="text-xs text-red-500 mt-1" aria-live="polite">{{ errors.name }}</p>
                    </div>
                    <div>
                      <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address *</label>
                      <input v-model="form.email" type="email" id="email" required maxlength="254"
                        class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:ring-2 ring-blue-500 outline-hidden transition-all placeholder:text-slate-400"
                        placeholder="john@example.com" :aria-invalid="!!errors.email" aria-describedby="email-error" />
                      <p v-if="errors.email" id="email-error" class="text-xs text-red-500 mt-1" aria-live="polite">{{ errors.email }}</p>
                    </div>
                  </div>
                  
                  <div>
                    <label for="phone" class="block text-sm font-bold text-slate-700 mb-2">Phone Number</label>
                    <input v-model="form.phone" type="tel" id="phone" maxlength="30"
                      class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:ring-2 ring-blue-500 outline-hidden transition-all placeholder:text-slate-400"
                      placeholder="(555) 000-0000" />
                  </div>
                  
                  <div>
                    <label for="message" class="block text-sm font-bold text-slate-700 mb-2">Message *</label>
                    <textarea v-model="form.message" id="message" required rows="4" maxlength="2000"
                      class="w-full p-4 rounded-xl border border-slate-200 focus:ring-2 ring-blue-500 outline-hidden transition-all placeholder:text-slate-400 resize-none"
                      placeholder="Tell us about your project..." :aria-invalid="!!errors.message" aria-describedby="message-error"></textarea>
                    <p v-if="errors.message" id="message-error" class="text-xs text-red-500 mt-1" aria-live="polite">{{ errors.message }}</p>
                  </div>

                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                  </div>
                  
                  <div class="pt-2">
                    <UButton type="submit" size="xl" block :loading="contactStatus === 'sending'"
                             class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 rounded-xl font-bold shadow-lg shadow-blue-100 transition-all">
                      Open Email App
                    </UButton>
                    <p class="text-[10px] text-slate-400 mt-4 text-center">This form opens your default email client with your message prepared.</p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 pt-20 pb-10 border-t border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white">
                <UIcon name="i-lucide-hard-hat" class="size-5" />
              </div>
              <span class="text-xl font-bold text-slate-900">{{ b.title }}</span>
            </div>
            <p class="text-slate-500 max-w-sm mb-8 leading-relaxed">
              Professional construction and solar energy services in Fresno, CA. Expert installations and general construction with 24/7 availability.
            </p>
            <div class="flex items-center gap-4">
              <UButton icon="i-lucide-facebook" variant="soft" color="blue" size="sm" class="rounded-lg" />
              <UButton icon="i-lucide-instagram" variant="soft" color="blue" size="sm" class="rounded-lg" />
              <UButton icon="i-lucide-twitter" variant="soft" color="blue" size="sm" class="rounded-lg" />
            </div>
          </div>
          
          <div>
            <h3 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Quick Links</h3>
            <ul class="space-y-4">
              <li v-for="item in navigation" :key="item.name">
                <a :href="item.href" class="text-slate-500 hover:text-(--brand-ink) transition-colors text-sm font-medium">{{ item.name }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h3 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Contact</h3>
            <ul class="space-y-4 text-sm font-medium">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-slate-400 shrink-0" />
                <span class="text-slate-500">{{ b.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-slate-400 shrink-0" />
                <a :href="`tel:${b.phone}`" class="text-slate-500 hover:text-(--brand-ink)">{{ b.phone }}</a>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-5 text-slate-400 shrink-0" />
                <span class="text-slate-500">Open 24 Hours</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-10 border-t border-slate-200 flex flex-col md:flex-row items-center justify-between gap-6 text-slate-400 text-xs font-medium uppercase tracking-widest">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a href="#" class="hover:text-slate-600 transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-slate-600 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 shadow-[0_-10px_20px_rgba(0,0,0,0.05)] pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-4 p-4">
        <UButton :to="`tel:${b.phone}`" size="xl" block class="bg-(--brand) h-14 font-bold flex-1">
          <UIcon name="i-lucide-phone" /> Call Now
        </UButton>
        <UButton :href="getDirectionsUrl()" target="_blank" size="xl" block variant="outline" class="border-2 h-14 font-bold flex-1">
          <UIcon name="i-lucide-navigation" /> Directions
        </UButton>
      </div>
    </div>

  </div>
</template>

<style>
/* Custom animations */
@keyframes bounce-slow {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
.animate-bounce-slow {
  animation: bounce-slow 4s ease-in-out infinite;
}

@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fade-in {
  animation: fade-in 0.5s ease-out forwards;
}

/* Base styles for Tailwind v4 compatibility */
:root {
  --brand: #1e40af;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

/* Smooth anchor offset */
:target {
  scroll-margin-top: 5rem;
}

/* Focus styles */
.focus-visible\:ring-2:focus-visible {
  outline: none;
  box-shadow: 0 0 0 2px white, 0 0 0 4px var(--brand);
}

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
  .animate-bounce-slow,
  .animate-fade-in {
    animation: none !important;
  }
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
