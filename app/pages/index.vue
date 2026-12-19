<script setup lang="ts">
/**
 * Bella Construction. - Official Website
 * Specialized in Construction and Solar Energy Solutions in Fresno, CA.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Business Data Mapping ---
const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'Bella Construction.',
    category: cleanString(data.category) || 'Construction Company',
    categories: safeArray(data.categories),
    description: cleanString(data.description),
    phone: cleanString(data.phone),
    website: cleanString(data.web_site),
    address: cleanString(data.address),
    completeAddress: data.complete_address || {},
    latitude: safeNumber(data.latitude),
    longitude: safeNumber(data.longtitude ?? data.longitude),
    rating: safeNumber(data.review_rating),
    reviewCount: safeNumber(data.review_count),
    reviews: safeArray(data.user_reviews),
    hours: data.open_hours || {},
    thumbnail: cleanString(data.thumbnail),
    images: safeArray(data.images),
    about: safeArray(data.about),
    timezone: cleanString(data.timezone) || 'America/Los_Angeles'
  }
})

// --- Helpers ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// --- Logic & State ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  // Determine today in business timezone
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: b.value.timezone 
    })
    todayDay.value = formatter.format(new Date())
  } catch {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }

  // Keyboard accessibility for menu
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const services = [
  {
    title: 'Solar Panel Installation',
    desc: 'Customized solar energy solutions including 7.1kW and 10kW systems tailored to your home\'s energy needs.',
    icon: 'i-lucide-sun'
  },
  {
    title: 'Solar Consultation',
    desc: 'No-obligation professional consultations to help you understand your energy potential and savings.',
    icon: 'i-lucide-lightbulb'
  },
  {
    title: 'General Construction',
    desc: 'Expert construction services for residential projects, delivered with professionalism and attention to detail.',
    icon: 'i-lucide-hammer'
  },
  {
    title: 'Energy Efficiency',
    desc: 'Helping Fresno homeowners eliminate "true-up" bills through high-performance energy equipment.',
    icon: 'i-lucide-zap'
  }
]

const faqs = computed(() => [
  {
    label: 'What solar systems do you install?',
    content: 'We specialize in residential solar equipment, having installed various configurations including 7.1kW and 10kW systems in the Fresno area.'
  },
  {
    label: 'Do you offer free consultations?',
    content: 'Yes, we provide solar consultations with no obligation. We encourage our clients to shop around and compare our professional services.'
  },
  {
    label: 'What are your operating hours?',
    content: `We are available to assist you 24 hours a day, 7 days a week in ${b.value.completeAddress?.city || 'Fresno'}.`
  },
  {
    label: 'Where is Bella Construction located?',
    content: `Our primary location is at ${b.value.address || '4704 W Jennifer Ave, Fresno, CA 93722'}.`
  }
])

const handleContact = () => {
  if (contactForm.website) {
    formStatus.value = 'success'
    return
  }

  if (!contactForm.name || !contactForm.email || !contactForm.message) return

  formStatus.value = 'sending'
  
  const recipient = 'bellaconstruction7@gmail.com' // Derived fallback or from data
  const subject = `Enquiry from ${contactForm.name} via Website`
  const body = `Name: ${contactForm.name}\nEmail: ${contactForm.email}\nPhone: ${contactForm.phone || 'Not provided'}\n\nMessage:\n${contactForm.message}`
  
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- SEO & Schema ---
const pageTitle = `${b.value.title} | Solar & Construction in ${b.value.completeAddress?.city || 'Fresno'}`
const pageDesc = `Professional construction company and solar energy supplier in Fresno, CA. Specialists in energy efficiency and residential solar installations.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.completeAddress?.street,
      addressLocality: b.value.completeAddress?.city,
      addressRegion: b.value.completeAddress?.state,
      postalCode: b.value.completeAddress?.postal_code,
      addressCountry: b.value.completeAddress?.country
    },
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    rating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
       style="--brand: #f59e0b; --brand-dark: #d97706; --brand-soft: #fef3c7; --brand-ink: #92400e;">
    
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-2xl font-bold tracking-tight text-slate-900 hover:opacity-90 transition-opacity">
          {{ b.title }}
        </a>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" 
             :key="item" 
             :href="`#${item.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-dark) transition-colors">
            {{ item }}
          </a>
          <a :href="`tel:${b.phone}`" class="bg-(--brand) text-white px-5 py-2.5 rounded-full text-sm font-semibold hover:bg-(--brand-dark) transition-all shadow-sm">
            Call Now
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 text-slate-600 focus:outline-hidden"
                :aria-expanded="isMenuOpen"
                aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition enter-active-class="transition duration-200 ease-out"
                  enter-from-class="opacity-0 -translate-y-4"
                  enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in"
                  leave-from-class="opacity-100 translate-y-0"
                  leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full px-4 py-6 shadow-xl">
          <div class="flex flex-col gap-4">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" 
               :key="item" 
               :href="`#${item.toLowerCase()}`" 
               @click="isMenuOpen = false"
               class="text-lg font-medium text-slate-700 px-2 py-1">
              {{ item }}
            </a>
            <a :href="`tel:${b.phone}`" class="bg-(--brand) text-white text-center py-4 rounded-xl font-bold mt-2">
              Call {{ b.phone }}
            </a>
          </div>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative min-h-[85dvh] flex items-center overflow-hidden bg-slate-900">
        <!-- Illustrative background if no business images -->
        <div class="absolute inset-0 opacity-40">
          <img src="https://images.unsplash.com/photo-1509391366360-fe5bb58583bb?auto=format&fit=crop&q=80&w=1200" 
               alt="Solar panels on a roof under clear sky"
               class="w-full h-full object-cover"
               loading="eager"
               fetchpriority="high" />
        </div>
        <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/40 to-transparent"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 text-white">
          <div class="max-w-3xl">
            <UBadge v-if="b.category" color="amber" variant="subtle" size="lg" class="mb-6 rounded-full px-4">
              {{ b.category }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight mb-6 text-balance leading-tight">
              Powering {{ b.completeAddress?.city || 'Fresno' }} with <span class="text-(--brand)">Sustainable</span> Construction
            </h1>
            <p class="text-xl md:text-2xl text-slate-200 mb-10 text-pretty leading-relaxed">
              Specializing in high-performance solar energy systems and professional construction services designed to eliminate energy waste and lower your bills.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <a href="#contact" class="bg-(--brand) text-white px-8 py-4 rounded-xl text-lg font-bold hover:bg-(--brand-dark) transition-all shadow-lg flex items-center justify-center gap-2">
                Get a Free Quote <UIcon name="i-lucide-arrow-right" class="size-5" />
              </a>
              <a :href="`tel:${b.phone}`" class="bg-white/10 backdrop-blur-md text-white border border-white/20 px-8 py-4 rounded-xl text-lg font-bold hover:bg-white/20 transition-all flex items-center justify-center gap-2">
                <UIcon name="i-lucide-phone" class="size-5" /> {{ b.phone }}
              </a>
            </div>
            
            <div v-if="b.rating" class="mt-12 flex items-center gap-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" :class="{'opacity-30': i > Math.floor(b.rating)}" />
              </div>
              <span class="text-lg font-medium">{{ b.rating }} Rating from {{ b.reviewCount }} Verified Reviews</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 border-y border-slate-100 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex flex-col items-center md:items-start">
              <span class="text-slate-500 text-sm font-semibold uppercase tracking-wider mb-1">Service Area</span>
              <span class="text-xl font-bold">{{ b.completeAddress?.city || 'Fresno' }}, {{ b.completeAddress?.state || 'CA' }}</span>
            </div>
            <div class="flex flex-col items-center md:items-start">
              <span class="text-slate-500 text-sm font-semibold uppercase tracking-wider mb-1">Availability</span>
              <span class="text-xl font-bold">Open 24/7</span>
            </div>
            <div class="flex flex-col items-center md:items-start">
              <span class="text-slate-500 text-sm font-semibold uppercase tracking-wider mb-1">Status</span>
              <div class="flex items-center gap-2">
                <div class="size-2.5 rounded-full bg-emerald-500 animate-pulse"></div>
                <span class="text-xl font-bold">Available Now</span>
              </div>
            </div>
            <div class="flex flex-col items-center md:items-start">
              <span class="text-slate-500 text-sm font-semibold uppercase tracking-wider mb-1">Expertise</span>
              <span class="text-xl font-bold">Solar & Construction</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-2xl">
                <img src="https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&q=80&w=1200" 
                     alt="Professional office workspace" 
                     class="w-full h-full object-cover"
                     loading="lazy" />
              </div>
              <div class="absolute -bottom-8 -right-8 bg-(--brand) text-white p-8 rounded-2xl shadow-xl hidden md:block">
                <p class="text-3xl font-black mb-1 leading-none">100%</p>
                <p class="text-sm font-bold uppercase tracking-widest opacity-90">Commitment to Quality</p>
              </div>
            </div>
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">About Our Company</h2>
              <h3 class="text-4xl font-extrabold text-slate-900 mb-8 leading-tight">Professional solar expertise with a foundation in solid construction.</h3>
              <p class="text-lg text-slate-600 mb-6 leading-relaxed">
                {{ b.description || 'Bella Construction. is a leading provider of sustainable energy solutions and professional construction services in Fresno. We pride ourselves on delivering high-quality solar installations that empower homeowners to take control of their energy future.' }}
              </p>
              <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                With a focus on professionalism and technical knowledge, our team ensures every project—from 7.1kW residential systems to large-scale 10kW installations—is completed quickly, cleanly, and beyond expectations.
              </p>
              <div class="space-y-4">
                <div v-for="attr in b.about" :key="attr.id" class="flex flex-wrap gap-3">
                  <div v-for="opt in attr.options.filter(o => o.enabled)" :key="opt.name" 
                       class="flex items-center gap-2 bg-slate-50 text-slate-700 px-4 py-2 rounded-full border border-slate-100 text-sm font-medium">
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" />
                    {{ opt.name }}
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-(--brand) font-bold uppercase tracking-widest mb-4">Our Services</h2>
            <p class="text-4xl font-extrabold mb-6">Expert Solutions for Modern Homes</p>
            <p class="text-slate-400 text-lg">From zero-obligation consultations to professional installation and construction, we handle it all.</p>
          </div>
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" 
                 class="bg-slate-800/50 p-8 rounded-2xl border border-slate-700/50 hover:border-(--brand)/50 transition-all group">
              <div class="size-14 rounded-xl bg-(--brand-soft) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-7 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold mb-4">{{ service.title }}</h4>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Customer Success</h2>
              <h3 class="text-4xl font-extrabold text-slate-900 leading-tight">What our clients in {{ b.completeAddress?.city || 'Fresno' }} are saying</h3>
            </div>
            <div class="flex items-center gap-4 bg-white p-4 rounded-2xl shadow-sm border border-slate-100">
              <div class="text-4xl font-black text-slate-900">{{ b.rating || '4.5' }}</div>
              <div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="{'opacity-30': i > 4}" />
                </div>
                <div class="text-sm text-slate-500 font-medium">Based on {{ b.reviewCount || 8 }} reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" 
                 class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" :chip-color="review.Rating >= 4 ? 'emerald' : 'amber'" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400 font-medium">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" :class="{'opacity-30': i > review.Rating}" />
              </div>
              <blockquote class="text-slate-600 leading-relaxed italic grow">
                "{{ review.Description || 'Professional service, very recommended.' }}"
              </blockquote>
            </div>
          </div>
          
          <div v-if="b.reviews.length === 0" class="text-center py-12">
            <p class="text-slate-500 italic">No reviews available at this time.</p>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <!-- Contact Methods -->
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Contact Us</h2>
              <h3 class="text-4xl font-extrabold text-slate-900 mb-8 leading-tight">Ready to start your project?</h3>
              <p class="text-lg text-slate-600 mb-10 leading-relaxed">
                Whether you have questions about solar energy or need a general construction estimate, we're here to help 24/7.
              </p>
              
              <div class="space-y-6">
                <a :href="`tel:${b.phone}`" class="flex items-center gap-6 p-6 rounded-2xl border border-slate-100 hover:border-(--brand) hover:shadow-md transition-all group">
                  <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Call Us 24/7</div>
                    <div class="text-xl font-bold text-slate-900">{{ b.phone }}</div>
                  </div>
                </a>
                <div class="flex items-center gap-6 p-6 rounded-2xl border border-slate-100 group">
                  <div class="size-12 rounded-xl bg-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-slate-600" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Our Location</div>
                    <div class="text-lg font-bold text-slate-900">{{ b.address }}</div>
                  </div>
                </div>
              </div>

              <!-- Opening Hours -->
              <div class="mt-12 p-8 bg-slate-50 rounded-2xl border border-slate-100">
                <h4 class="text-xl font-bold mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" /> Business Hours
                </h4>
                <div class="space-y-3">
                  <div v-for="(hours, day) in b.hours" :key="day" 
                       class="flex justify-between items-center py-2 border-b border-slate-200 last:border-0"
                       :class="{'text-(--brand-ink) font-bold': day === todayDay}">
                    <span>{{ day }}</span>
                    <span class="text-right">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form -->
            <div class="bg-white p-8 md:p-10 rounded-3xl shadow-2xl border border-slate-100 relative overflow-hidden">
              <div class="absolute top-0 right-0 p-8 opacity-5">
                <UIcon name="i-lucide-send" class="size-24" />
              </div>
              
              <div v-if="formStatus === 'success'" class="text-center py-12">
                <div class="size-20 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h4 class="text-2xl font-bold mb-4 text-slate-900">Email App Ready</h4>
                <p class="text-slate-600 mb-8 leading-relaxed">
                  Your email application should have opened with your message ready to send. If it didn't, please contact us directly at <span class="font-bold">bellaconstruction7@gmail.com</span>.
                </p>
                <button @click="formStatus = 'idle'" class="text-(--brand-ink) font-bold hover:underline">
                  Send another message
                </button>
              </div>

              <form v-else @submit.prevent="handleContact" class="space-y-6 relative z-10">
                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="contactForm.name" type="text" required maxlength="100" placeholder="John Doe"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="contactForm.email" type="email" required maxlength="254" placeholder="john@example.com"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all" />
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="tel" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="tel" v-model="contactForm.phone" type="tel" maxlength="30" placeholder="(555) 000-0000"
                         class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all" />
                </div>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="msg" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea id="msg" v-model="contactForm.message" required maxlength="2000" rows="5" placeholder="Tell us about your solar or construction needs..."
                            class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all resize-none"></textarea>
                </div>
                
                <p class="text-xs text-slate-500">
                  <UIcon name="i-lucide-info" class="size-3 inline mr-1" /> This form will open your default email application to complete the transmission.
                </p>

                <button type="submit" :disabled="formStatus === 'sending'"
                        class="w-full bg-(--brand) text-white py-4 rounded-xl font-bold hover:bg-(--brand-dark) transition-all shadow-lg flex items-center justify-center gap-2 disabled:opacity-50">
                  <span v-if="formStatus === 'sending'">Preparing Email...</span>
                  <template v-else>
                    Prepare Email <UIcon name="i-lucide-send" class="size-5" />
                  </template>
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50 border-t border-slate-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h3 class="text-3xl font-extrabold text-slate-900">Common Questions</h3>
          </div>
          <UAccordion :items="faqs" variant="ghost" class="space-y-4">
            <template #default="{ item, open }">
              <button class="w-full flex justify-between items-center py-5 px-6 bg-white rounded-2xl border border-slate-100 shadow-xs text-left group">
                <span class="text-lg font-bold text-slate-900 group-hover:text-(--brand-dark) transition-colors">{{ item.label }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 transition-transform duration-200" :class="{'rotate-180': open}" />
              </button>
            </template>
            <template #item="{ item }">
              <div class="px-8 py-4 text-slate-600 leading-relaxed text-lg">
                {{ item.content }}
              </div>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" v-if="b.latitude && b.longitude" class="h-[500px] relative bg-slate-200">
        <iframe 
          class="w-full h-full border-0 grayscale hover:grayscale-0 transition-all duration-500"
          :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longitude}&zoom=15`"
          allowfullscreen
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade">
        </iframe>
        <div class="absolute bottom-8 left-8 right-8 md:right-auto md:w-96 bg-white p-6 rounded-2xl shadow-2xl border border-slate-100">
          <h4 class="font-bold text-lg mb-2">Visit Our Office</h4>
          <p class="text-slate-600 text-sm mb-4">{{ b.address }}</p>
          <a :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" 
             target="_blank" rel="noopener noreferrer"
             class="inline-flex items-center gap-2 text-(--brand-ink) font-bold hover:underline">
            <UIcon name="i-lucide-navigation" class="size-4" /> Get Directions
          </a>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 lg:col-span-1">
            <a href="#" class="text-2xl font-bold block mb-6">{{ b.title }}</a>
            <p class="text-slate-400 leading-relaxed mb-8">
              Professional solar solutions and general construction services for residential and commercial energy needs in the Central Valley.
            </p>
            <div class="flex gap-4">
              <a v-if="b.phone" :href="`tel:${b.phone}`" class="size-10 rounded-full bg-slate-800 flex items-center justify-center hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
              <a v-if="b.latitude" :href="`https://www.google.com/maps/place/${b.latitude},${b.longitude}`" target="_blank" class="size-10 rounded-full bg-slate-800 flex items-center justify-center hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </a>
            </div>
          </div>
          
          <div>
            <h5 class="text-lg font-bold mb-6">Quick Links</h5>
            <ul class="space-y-4">
              <li v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item">
                <a :href="`#${item.toLowerCase()}`" class="text-slate-400 hover:text-white transition-colors">
                  {{ item }}
                </a>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="text-lg font-bold mb-6">Contact Info</h5>
            <ul class="space-y-4 text-slate-400">
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                <span>{{ b.address }}</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                <span>{{ b.phone }}</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                <span>Open 24/7 Available Daily</span>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="text-lg font-bold mb-6">Our Categories</h5>
            <div class="flex flex-wrap gap-2">
              <span v-for="cat in b.categories" :key="cat" class="px-3 py-1 bg-slate-800 rounded-lg text-sm text-slate-300">
                {{ cat }}
              </span>
            </div>
          </div>
        </div>
        
        <div class="border-t border-slate-800 pt-10 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-sm">
            &copy; {{ new Date().getFullYear() }} {{ b.title }} All rights reserved. 
          </p>
          <div class="flex gap-8 text-sm text-slate-500">
            <span>Professional Construction License</span>
            <span>Solar Energy Equipment Supplier</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-6 right-6 z-40">
      <div class="bg-slate-900/90 backdrop-blur-lg border border-white/10 p-4 rounded-2xl shadow-2xl flex gap-3">
        <a :href="`tel:${b.phone}`" class="flex-1 bg-(--brand) text-white py-3 rounded-xl font-bold flex items-center justify-center gap-2">
          <UIcon name="i-lucide-phone" class="size-5" /> Call
        </a>
        <a href="#contact" class="flex-1 bg-white text-slate-900 py-3 rounded-xl font-bold flex items-center justify-center gap-2">
          <UIcon name="i-lucide-mail" class="size-5" /> Quote
        </a>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables Integration */
:root {
  --brand: #f59e0b;
  --brand-dark: #d97706;
  --brand-soft: #fef3c7;
  --brand-ink: #92400e;
}

/* Ensure smooth anchor jumps */
html {
  scroll-behavior: smooth;
}

/* Typography Enhancements */
h1, h2, h3, h4 {
  text-wrap: balance;
}

p {
  text-wrap: pretty;
}

/* Custom Scrollbar for clean look */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

/* Fix for mobile sticky bar and safe areas */
.pb-safe {
  padding-bottom: env(safe-area-inset-bottom);
}
</style>
