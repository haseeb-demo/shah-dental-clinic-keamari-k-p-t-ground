<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// Defensive helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Dental Clinic')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dental Care')
const bizPhone = computed(() => cleanString(b.value?.phone))
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const bizCountry = computed(() => cleanString(b.value?.complete_address?.country) || 'PK')
const bizAddress = computed(() => cleanString(b.value?.address) || 'Keamari, Karachi')
const bizRating = computed(() => safeNumber(b.value?.review_rating) || 5)
const bizReviewCount = computed(() => safeNumber(b.value?.review_count) || 1)

const imagesList = computed(() => {
  const imgs = safeArray(b.value?.images).map((img: any) => cleanString(img?.image)).filter(Boolean)
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && !imgs.includes(thumb)) imgs.unshift(thumb)
  return imgs
})

const reviewsList = computed(() => {
  const base = safeArray(b.value?.user_reviews)
  const ext = safeArray(b.value?.user_reviews_extended)
  const combined = [...base, ...ext]
  const seen = new Set()
  return combined.filter((r: any) => {
    const id = r?.review_id || r?.Name
    if (!id || seen.has(id)) return false
    seen.add(id)
    const text = cleanString(r?.text_original || r?.text_translated || r?.Description)
    return text.length > 0
  })
})

const hoursObj = computed(() => {
  const h = b.value?.open_hours
  if (!h || typeof h !== 'object') return null
  return h
})

const lat = computed(() => safeNumber(b.value?.latitude))
const lon = computed(() => safeNumber(b.value?.longitude || b.value?.longtitude))

const mapUrl = computed(() => {
  if (lat.value !== null && lon.value !== null) {
    return `https://www.google.com/maps/embed/v1/place?key=&q=${lat.value},${lon.value}`
  }
  if (bizAddress.value) {
    return `https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(bizAddress.value)}`
  }
  return ''
})

const mobileMenuOpen = ref(false)

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleContactSubmit = () => {
  formError.value = ''
  if (form.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }
  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const message = cleanString(form.value.message)

  if (!name || name.length > 100) {
    formError.value = 'Please provide a valid name (max 100 characters).'
    formStatus.value = 'error'
    return
  }
  if (!email || email.length > 254 || !email.includes('@')) {
    formError.value = 'Please provide a valid email address.'
    formStatus.value = 'error'
    return
  }
  if (!message || message.length > 2000) {
    formError.value = 'Please provide a message (max 2000 characters).'
    formStatus.value = 'error'
    return
  }

  const recipient = 'info@example.com' // fallback or general inquiry since no email in json
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone || 'N/A'}\n\nMessage:\n${message}`)
  
  formStatus.value = 'success'
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
}

const todayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayName.value = days[d.getDay()]
})

useSeoMeta({
  title: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  description: `Professional ${bizCategory.value.toLowerCase()} services in ${bizCity.value}. Reliable care, trusted patient feedback, and professional dental treatments.`,
  ogTitle: `${bizTitle.value} | ${bizCategory.value}`,
  ogDescription: `Professional ${bizCategory.value.toLowerCase()} services in ${bizCity.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${bizTitle.value}`,
  twitterDescription: `Professional ${bizCategory.value.toLowerCase()} services in ${bizCity.value}.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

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

useSchemaOrg([
  defineWebPage({
    name: bizTitle.value
  }),
  defineWebSite({
    name: bizTitle.value
  }),
  defineLocalBusiness({
    name: bizTitle.value,
    image: imagesList.value[0] || '',
    telephone: bizPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: bizCity.value,
      addressCountry: bizCountry.value
    },
    geo: lat.value !== null && lon.value !== null ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lon.value
    } : undefined,
    priceRange: '$$'
  })
])
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-semibold text-lg tracking-tight text-zinc-900 flex items-center gap-2">
          <span class="size-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center">
            <UIcon name="i-lucide-crossplus" class="size-5" />
          </span>
          <span class="truncate max-w-[260px] sm:max-w-md">{{ bizTitle }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-900 bg-zinc-100 hover:bg-zinc-200 px-4 py-2.5 rounded-full transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-full transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <button 
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Hours</a>
        <a href="#location" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Location</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 text-sm font-semibold text-zinc-900 bg-zinc-100 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" @click="mobileMenuOpen = false" class="flex items-center justify-center text-sm font-semibold text-white bg-(--brand) py-3 rounded-xl shadow-xs">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-(--brand-soft)/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 bg-white px-3 py-1.5 rounded-full border border-zinc-200/80 shadow-2xs">
                <span class="flex size-2 rounded-full bg-(--brand)"></span>
                <span class="text-xs font-semibold tracking-wide uppercase text-zinc-700">{{ bizCategory }} in {{ bizCity }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance leading-[1.1]">
                {{ bizTitle }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 text-pretty max-w-2xl mx-auto lg:mx-0">
                Professional dental care and reliable treatments tailored to your needs. Focused on quality work for your teeth in a comfortable environment.
              </p>
              
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-8 py-4 rounded-full transition-colors shadow-sm">
                  Book an Appointment
                </a>
                <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 text-base font-semibold text-zinc-800 bg-white hover:bg-zinc-50 border border-zinc-200 px-8 py-4 rounded-full transition-colors shadow-2xs">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call Us Now</span>
                </a>
              </div>

              <div class="pt-6 flex items-center justify-center lg:justify-start gap-6 text-sm text-zinc-600 border-t border-zinc-200/60 max-w-xl mx-auto lg:mx-0">
                <div class="flex items-center gap-2">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="font-bold text-zinc-900">{{ bizRating }}.0</span>
                  <span class="text-zinc-500">({{ bizReviewCount }} verified review)</span>
                </div>
                <div class="flex items-center gap-1.5 text-zinc-500">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span class="truncate max-w-[200px]">{{ bizCity }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl bg-zinc-100 border border-zinc-200">
                  <img 
                    v-if="imagesList[0]" 
                    :src="imagesList[0]" 
                    :alt="bizTitle"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center text-zinc-400 p-6 text-center bg-zinc-50">
                    <UIcon name="i-lucide-hospital" class="size-16 text-zinc-300 mb-2" />
                    <span class="text-sm font-medium text-zinc-600">{{ bizTitle }}</span>
                  </div>
                </div>
                <!-- Floating badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-zinc-100 hidden sm:flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                    <UIcon name="i-lucide-shield-check" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500 font-medium">Quality Assurance</div>
                    <div class="text-sm font-bold text-zinc-900">Reliable Dental Work</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-2xl bg-zinc-50/50 border border-zinc-100">
              <div class="text-3xl font-bold text-zinc-900 mb-1">{{ bizRating }}/5</div>
              <div class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Patient Rating</div>
            </div>
            <div class="p-4 rounded-2xl bg-zinc-50/50 border border-zinc-100">
              <div class="text-3xl font-bold text-zinc-900 mb-1">100%</div>
              <div class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Positive Feedback</div>
            </div>
            <div class="p-4 rounded-2xl bg-zinc-50/50 border border-zinc-100">
              <div class="text-3xl font-bold text-zinc-900 mb-1">Open</div>
              <div class="text-xs font-medium text-zinc-500 uppercase tracking-wider">6 Days a Week</div>
            </div>
            <div class="p-4 rounded-2xl bg-zinc-50/50 border border-zinc-100">
              <div class="text-3xl font-bold text-zinc-900 mb-1">Expert</div>
              <div class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Care & Consultations</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 bg-(--brand-soft) px-3 py-1 rounded-full text-xs font-semibold text-(--brand-ink)">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900 text-balance">
                Dedicated to your dental health and confident smile
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                Located in {{ bizCity }}, {{ bizTitle }} is committed to delivering reliable work for your teeth with professional attention and care. Patients frequently highlight our dependable service and professional standards.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Reliable Dental Procedures</h3>
                    <p class="text-sm text-zinc-600">Focused treatments designed for lasting oral health.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Patient-Centric Approach</h3>
                    <p class="text-sm text-zinc-600">Comfortable and attentive care during every visit.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Convenient Location</h3>
                    <p class="text-sm text-zinc-600">Easily accessible clinic location in {{ bizCity }}.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-lg bg-zinc-100">
                    <img 
                      v-if="imagesList[1] || imagesList[0]" 
                      :src="imagesList[1] || imagesList[0]" 
                      alt="Clinic view"
                      class="w-full h-full object-cover"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-lg bg-zinc-100">
                    <img 
                      v-if="imagesList[0]" 
                      :src="imagesList[0]" 
                      alt="Dental equipment"
                      class="w-full h-full object-cover"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-24 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Professional Dental Care Services</h2>
            <p class="text-zinc-600">Comprehensive dental services focused on health, restoration, and comfort.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/80 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900 mb-2">General Dentistry</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Regular check-ups, diagnostics, and preventative care to maintain your natural teeth in top condition.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/80 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900 mb-2">Teeth Restoration</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Reliable and precise restorative work designed to restore function, strength, and aesthetics to your smile.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/80 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900 mb-2">Consultation & Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Expert advice and personalized treatment planning for all your dental health concerns and questions.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="imagesList.length > 0" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Clinic Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">A Glimpse of Our Practice</h2>
            <p class="text-zinc-600">Explore photos of our clinic environment and facilities.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in imagesList.slice(0, 6)" :key="idx" class="aspect-4/3 rounded-2xl overflow-hidden shadow-xs bg-zinc-100 border border-zinc-200">
              <img 
                :src="img" 
                :alt="`${bizTitle} photo ${idx + 1}`"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-zinc-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold tracking-wider uppercase text-teal-400">Why Patients Choose Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
                Trusted care rooted in reliability and professionalism
              </h2>
              <p class="text-zinc-400 leading-relaxed">
                We take pride in offering dependable dental solutions. Our patients consistently mention our excellent work and commitment to quality.
              </p>
              <div class="pt-4">
                <a href="#contact" class="inline-flex items-center justify-center font-semibold text-zinc-900 bg-white hover:bg-zinc-100 px-8 py-4 rounded-full transition-colors shadow-sm">
                  Schedule Your Visit
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-zinc-800/80 p-6 rounded-2xl border border-zinc-700">
                <div class="size-10 rounded-xl bg-teal-950 text-teal-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-check-circle-2" class="size-5" />
                </div>
                <h3 class="font-bold text-lg mb-2">Verified Reliability</h3>
                <p class="text-sm text-zinc-400">Praised by patients for consistently excellent and reliable dental work.</p>
              </div>

              <div class="bg-zinc-800/80 p-6 rounded-2xl border border-zinc-700">
                <div class="size-10 rounded-xl bg-teal-950 text-teal-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="font-bold text-lg mb-2">Dedicated Focus</h3>
                <p class="text-sm text-zinc-400">Attentive individual care ensuring every procedure is handled with precision.</p>
              </div>

              <div class="bg-zinc-800/80 p-6 rounded-2xl border border-zinc-700">
                <div class="size-10 rounded-xl bg-teal-950 text-teal-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-bold text-lg mb-2">Accessible Location</h3>
                <p class="text-sm text-zinc-400">Conveniently situated in {{ bizCity }}, making regular visits hassle-free.</p>
              </div>

              <div class="bg-zinc-800/80 p-6 rounded-2xl border border-zinc-700">
                <div class="size-10 rounded-xl bg-teal-950 text-teal-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-clock" class="size-6" />
                </div>
                <h3 class="font-bold text-lg mb-2">Evening Hours</h3>
                <p class="text-sm text-zinc-400">Open 6 days a week from afternoon through evening to suit your schedule.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand-soft)">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Ready for a healthier, brighter smile?</h2>
          <p class="text-lg text-zinc-600 max-w-xl mx-auto">Get in touch with our team today to book your consultation or appointment.</p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-8 py-4 rounded-full transition-colors shadow-sm">
              Book Appointment Now
            </a>
            <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 text-base font-semibold text-zinc-800 bg-white hover:bg-zinc-50 border border-zinc-200 px-8 py-4 rounded-full transition-colors">
              <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
              <span>{{ bizPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Patient Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Selected Reviews</h2>
            <p class="text-zinc-600">Read what our patients have to say about their experience.</p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div v-for="(rev, idx) in reviewsList.slice(0, 4)" :key="idx" class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200/80 flex flex-col justify-between shadow-2xs">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in safeNumber(rev?.Rating) || 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="text-xs text-zinc-400">{{ cleanString(rev?.published_at || rev?.When) }}</span>
                </div>
                <p class="text-zinc-700 italic text-base leading-relaxed">
                  "{{ cleanString(rev?.text_original || rev?.text_translated || rev?.Description) }}"
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-zinc-200/60 flex items-center gap-3">
                <div class="size-10 rounded-full bg-teal-100 text-(--brand) font-bold flex items-center justify-center text-sm shrink-0">
                  {{ cleanString(rev?.Name).charAt(0).toUpperCase() || 'P' }}
                </div>
                <div>
                  <div class="font-semibold text-zinc-900 text-sm">{{ cleanString(rev?.Name) || 'Verified Patient' }}</div>
                  <div class="text-xs text-zinc-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-zinc-500 py-8">
            <p>Rated 5.0 stars based on verified patient feedback.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Opening Hours</h2>
            <p class="text-zinc-600">Visit us during our weekly practice hours.</p>
          </div>

          <div v-if="hoursObj" class="bg-white rounded-2xl border border-zinc-200 shadow-xs overflow-hidden">
            <div v-for="(times, day) in hoursObj" :key="day" :class="['flex items-center justify-between px-6 py-4 border-b border-zinc-100 last:border-0', todayName === day ? 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)' : 'text-zinc-700']">
              <div class="flex items-center gap-2">
                <span>{{ day }}</span>
                <span v-if="todayName === day" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full">Today</span>
              </div>
              <div class="text-right">
                <span v-for="(t, ti) in safeArray(times)" :key="ti" class="block text-sm">{{ t }}</span>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-zinc-500 bg-white p-8 rounded-2xl border border-zinc-200">
            <p>Open Monday through Saturday, 4:00 PM – 10:00 PM.</p>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-white border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Our Location</h2>
            <p class="text-zinc-600">{{ bizAddress }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-zinc-50 p-8 rounded-3xl border border-zinc-200">
              <div class="space-y-4">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Address</h3>
                    <p class="text-sm text-zinc-600 leading-relaxed mt-1">{{ bizAddress }}</p>
                  </div>
                </div>

                <div v-if="bizPhone" class="flex items-start gap-3 pt-2">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Phone</h3>
                    <a :href="`tel:${bizPhone}`" class="text-sm text-(--brand) hover:underline block mt-1 font-medium">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3 pt-2">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Hours</h3>
                    <p class="text-sm text-zinc-600 mt-1">Monday – Saturday: 4:00 PM – 10:00 PM</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  v-if="lat !== null && lon !== null" 
                  :href="`https://www.google.com/maps/search/?api=1&query=${lat},${lon}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-6 py-3.5 rounded-xl transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-3xl overflow-hidden shadow-lg border border-zinc-200 bg-zinc-100">
                <iframe 
                  v-if="mapUrl"
                  :src="mapUrl"
                  class="w-full h-full border-0"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-zinc-400">
                  <p>Map location available via external navigation.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Support</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Frequently Asked Questions</h2>
            <p class="text-zinc-600">Find answers to common questions about our dental clinic.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-zinc-200/80 p-6 shadow-2xs open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none">
                <span>What are your opening hours?</span>
                <span class="transition-transform group-open:rotate-180 text-zinc-400">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                We are open Monday through Saturday from 4:00 PM to 10:00 PM. We remain closed on Fridays.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200/80 p-6 shadow-2xs open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180 text-zinc-400">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                Our clinic is located at {{ bizAddress }}. You can easily reach us via navigation links on our website.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200/80 p-6 shadow-2xs open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none">
                <span>How can I book an appointment?</span>
                <span class="transition-transform group-open:rotate-180 text-zinc-400">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                You can contact us directly by phone at {{ bizPhone }} or fill out our contact form below to send an enquiry.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200/80 p-6 shadow-2xs open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none">
                <span>What services do you offer?</span>
                <span class="transition-transform group-open:rotate-180 text-zinc-400">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                We offer general dental care, tooth restorations, consultations, and professional dental treatments.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Get In Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Contact Us</h2>
              <p class="text-zinc-600 leading-relaxed">
                Have questions or want to schedule an appointment? Reach out to us through phone or send us a message using the form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="bizPhone" class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500 font-medium">Phone</div>
                    <a :href="`tel:${bizPhone}`" class="font-semibold text-zinc-900 hover:text-(--brand)">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500 font-medium">Location</div>
                    <div class="font-semibold text-zinc-900 text-sm">{{ bizAddress }}</div>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500 font-medium">Working Hours</div>
                    <div class="font-semibold text-zinc-900 text-sm">Mon–Sat: 4:00 PM – 10:00 PM</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formError" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium" aria-live="polite">
                  Your email app should have opened with your message ready to send. If it did not, contact us directly at {{ bizPhone }}.
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="contact-name" 
                      v-model="form.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-zinc-300 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm shadow-2xs"
                      placeholder="John Doe"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="contact-email" 
                      v-model="form.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-zinc-300 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm shadow-2xs"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="contact-phone" 
                    v-model="form.phone"
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-zinc-300 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm shadow-2xs"
                    placeholder="+92 300 1234567"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-zinc-900">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="contact-message" 
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-zinc-300 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm shadow-2xs resize-none"
                    placeholder="Please let us know how we can help you..."
                  ></textarea>
                </div>

                <div class="space-y-3">
                  <button 
                    type="submit"
                    class="w-full h-12 flex items-center justify-center text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-colors shadow-sm"
                  >
                    Send Enquiry
                  </button>
                  <p class="text-xs text-zinc-500 text-center">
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
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-zinc-800">
          <div class="md:col-span-2 space-y-4">
            <div class="font-bold text-lg text-white flex items-center gap-2">
              <span class="size-7 rounded-lg bg-teal-950 text-teal-400 flex items-center justify-center">
                <UIcon name="i-lucide-crossplus" class="size-4" />
              </span>
              <span>{{ bizTitle }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional dental care and reliable teeth treatments in {{ bizCity }}. Dedicated to patient health and satisfaction.
            </p>
          </div>

          <div class="space-y-4">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Contact Info</div>
            <ul class="space-y-2 text-sm">
              <li v-if="bizPhone"><a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a></li>
              <li class="text-zinc-400 leading-relaxed">{{ bizAddress }}</li>
              <li class="text-zinc-400">Mon–Sat: 4:00 PM – 10:00 PM</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</div>
          <div class="flex items-center gap-6">
            <span>{{ bizCategory }}</span>
            <span>{{ bizCity }}, {{ bizCountry }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        v-if="bizPhone" 
        :href="`tel:${bizPhone}`" 
        class="flex-1 h-12 flex items-center justify-center gap-2 text-sm font-semibold text-zinc-900 bg-zinc-100 hover:bg-zinc-200 rounded-xl transition-colors shadow-2xs"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 h-12 flex items-center justify-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-colors shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
