<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

/**
 * FAB'Z BEAUTY SALON - LANDING PAGE
 * Optimized for Conversion and Professionalism
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Data Normalization Helpers
const b = computed(() => live.value || null)

const clean = (val: any) => (typeof val === 'string' ? val.trim() : '')
const isNotEmpty = (val: any) => !!clean(val) && clean(val).toLowerCase() !== 'n/a'

const businessName = computed(() => b.value?.title || "Fab'z Beauty Salon")
const phoneNumber = computed(() => b.value?.phone || '')
const address = computed(() => b.value?.address || '')
const city = computed(() => b.value?.complete_address?.city || 'Islamabad')
const category = computed(() => b.value?.category || 'Beauty salon')

// 3. Brand Identity
// Primary: Deep Rose (#be185d), Soft: Rose-50 (#fff1f2), Ink: Rose-900 (#4c0519)
const brandStyles = {
  '--brand': '#be185d',
  '--brand-dark': '#9d174d',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#4c0519'
}

// 4. SEO & Metadata
useSeoMeta({
  title: `${businessName.value} | Premium ${category.value} in ${city.value}`,
  description: `Professional ${category.value} services at ${businessName.value}. Specializing in hair, makeup, and skin care. Located in ${city.value}.`,
  ogTitle: `${businessName.value} | ${category.value}`,
  ogDescription: `Visit ${businessName.value} for professional beauty treatments and styling in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

// Schema.org
useSchemaOrg([
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: businessName.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phoneNumber.value,
    image: b.value?.thumbnail,
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// 5. Reactive State
const isMenuOpen = ref(false)
const today = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  today.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
})

// 6. Logic
const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' }
]

const services = [
  { name: 'Hair Styling', desc: 'Expert haircuts, professional blow dry, and coloring.', icon: 'i-lucide-scissors' },
  { name: 'Bridal & Party Makeup', desc: 'Top-notch makeover services for your special events.', icon: 'i-lucide-sparkles' },
  { name: 'Facial & Skincare', desc: 'Professional facial treatments for glowing, healthy skin.', icon: 'i-lucide-smile' },
  { name: 'Mani & Pedi', desc: 'Complete nail care services to keep you looking polished.', icon: 'i-lucide-gem' }
]

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleForm = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${phoneNumber.value ? '' : 'info@example.com'}?subject=${subject}&body=${body}`
  // Since we don't have an email in JSON, we prioritize phone or show fallback
  const recipient = b.value?.emails?.[0] || ''
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps?q=${lat},${lng}`
  if (address.value) return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address.value)}`
  return '#'
})

const googleMapsEmbed = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (!lat || !lng) return null
  return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
})

const filteredReviews = computed(() => {
  return (b.value?.user_reviews || [])
    .filter((r: any) => isNotEmpty(r.Description) || isNotEmpty(r.text_original))
    .slice(0, 6)
})

const getInitials = (name: string) => {
  return name.split(' ').map(n => n[0]).join('').toUpperCase().slice(0, 2)
}
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white font-sans text-slate-900 antialiased">
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <!-- Logo -->
        <div class="flex shrink-0 items-center">
          <a href="#" class="text-xl font-bold tracking-tight text-(--brand-ink)">
            {{ businessName }}
          </a>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand)">
            {{ link.label }}
          </a>
          <UButton 
            v-if="phoneNumber" 
            :to="`tel:${phoneNumber}`" 
            color="pink" 
            size="sm"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-sm"
          >
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Menu Button -->
        <div class="flex md:hidden">
          <button 
            type="button" 
            @click="toggleMenu"
            class="inline-flex items-center justify-center rounded-md p-2 text-slate-600 hover:bg-slate-100 hover:text-slate-900"
            :aria-expanded="isMenuOpen"
            aria-controls="mobile-menu"
          >
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden">
        <div class="space-y-1 px-2 pt-2 pb-3 bg-white border-b border-slate-100 shadow-xl">
          <a 
            v-for="link in navLinks" 
            :key="link.to" 
            :href="link.to" 
            @click="closeMenu"
            class="block rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          >
            {{ link.label }}
          </a>
        </div>
      </div>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12">
            <div class="lg:col-span-7 xl:col-span-6">
              <div v-if="b?.review_rating" class="mb-6 flex items-center gap-2">
                <UBadge color="pink" variant="soft" class="rounded-full px-3 py-1 font-semibold text-(--brand-ink)">
                  <UIcon name="i-lucide-star" class="mr-1 size-3.5 fill-current" />
                  {{ b.review_rating }} / 5 ({{ b.review_count }} Reviews)
                </UBadge>
              </div>
              <h1 class="text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl">
                Experience Elegance at <span class="text-(--brand)">{{ businessName }}</span>
              </h1>
              <p class="mt-6 text-pretty text-lg leading-8 text-slate-600 lg:max-w-xl">
                Your premier destination for professional beauty treatments in Islamabad. We provide expert care, from stunning makeovers to relaxing spa treatments, all tailored to enhance your natural beauty.
              </p>
              <div class="mt-10 flex flex-col gap-4 sm:flex-row sm:items-center">
                <UButton 
                  v-if="phoneNumber"
                  size="xl" 
                  :to="`tel:${phoneNumber}`"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white justify-center shadow-lg px-8 py-4 text-lg"
                >
                  Book an Appointment
                </UButton>
                <UButton 
                  size="xl" 
                  variant="ghost" 
                  to="#services"
                  class="text-slate-700 hover:bg-slate-50 justify-center"
                >
                  View Services
                </UButton>
              </div>
              
              <div v-if="address" class="mt-8 flex items-start gap-3 text-sm text-slate-500">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-(--brand)" />
                <span class="max-w-md">{{ address }}</span>
              </div>
            </div>
            
            <!-- Hero Image -->
            <div class="mt-12 lg:col-span-5 lg:mt-0 xl:col-span-6">
              <div class="relative overflow-hidden rounded-3xl bg-(--brand-soft) shadow-2xl transition-transform duration-500 hover:scale-[1.01]">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  :alt="businessName"
                  class="aspect-[4/3] h-full w-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).style.display = 'none'"
                >
                <div v-else class="flex aspect-[4/3] items-center justify-center">
                  <UIcon name="i-lucide-image" class="size-16 text-(--brand)/20" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Stats -->
      <section class="bg-slate-50 py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-4 md:grid-cols-4 md:gap-8">
            <div class="rounded-2xl bg-white p-6 shadow-sm text-center">
              <div class="text-3xl font-bold text-(--brand)">4.5</div>
              <div class="mt-1 text-sm text-slate-500 uppercase tracking-wider font-semibold">Star Rating</div>
            </div>
            <div class="rounded-2xl bg-white p-6 shadow-sm text-center">
              <div class="text-3xl font-bold text-(--brand)">39+</div>
              <div class="mt-1 text-sm text-slate-500 uppercase tracking-wider font-semibold">Happy Clients</div>
            </div>
            <div class="rounded-2xl bg-white p-6 shadow-sm text-center">
              <div class="text-3xl font-bold text-(--brand)">Late</div>
              <div class="mt-1 text-sm text-slate-500 uppercase tracking-wider font-semibold">Night Hours</div>
            </div>
            <div class="rounded-2xl bg-white p-6 shadow-sm text-center">
              <div class="text-3xl font-bold text-(--brand)">PWD</div>
              <div class="mt-1 text-sm text-slate-500 uppercase tracking-wider font-semibold">Location</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Our Beauty Services</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-slate-600">
              Professional treatments delivered by our expert artists, designed to make you feel confident and refreshed.
            </p>
          </div>

          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div 
              v-for="service in services" 
              :key="service.name"
              class="group relative rounded-2xl border border-slate-100 bg-white p-8 transition-all hover:border-(--brand) hover:shadow-xl"
            >
              <div class="mb-5 inline-flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand) transition-transform group-hover:scale-110">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ service.name }}</h3>
              <p class="mt-3 text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Why Us -->
      <section id="about" class="scroll-mt-24 bg-(--brand-soft)/30 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:items-center lg:gap-16">
            <div class="lg:w-1/2">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Expert Care & Attention</h2>
              <div class="mt-6 space-y-6 text-lg text-slate-600">
                <p>
                  At {{ businessName }}, we pride ourselves on having highly trained staff who are dedicated to your comfort. Our customers frequently mention the professionalism of artists like <span class="font-semibold text-slate-900">Shehzadi</span> and <span class="font-semibold text-slate-900">Sarjeena</span>.
                </p>
                <p>
                  Whether you are looking for a magic makeover for an event or a relaxing massage, our team ensures a top-notch experience every time.
                </p>
                <ul class="mt-8 space-y-4">
                  <li v-for="item in ['Highly skilled senior artists', 'Late-night service availability', 'Convenient PWD location', 'Professional mani-pedi & skin treatments']" :key="item" class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand)" />
                    <span class="font-medium text-slate-700">{{ item }}</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="mt-12 lg:mt-0 lg:w-1/2">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-8">
                  <div class="overflow-hidden rounded-2xl shadow-md">
                    <img src="https://images.unsplash.com/photo-1560066984-138dadb4c035?auto=format&fit=crop&w=400&q=80" alt="Salon Interior" class="h-full w-full object-cover">
                  </div>
                  <div class="overflow-hidden rounded-2xl shadow-md">
                    <img src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?auto=format&fit=crop&w=400&q=80" alt="Skincare Treatment" class="h-full w-full object-cover">
                  </div>
                </div>
                <div class="space-y-4">
                  <div class="overflow-hidden rounded-2xl shadow-md">
                    <img src="https://images.unsplash.com/photo-1487412720507-e7ab37603c6f?auto=format&fit=crop&w=400&q=80" alt="Makeup Service" class="h-full w-full object-cover">
                  </div>
                  <div class="overflow-hidden rounded-2xl shadow-md">
                    <img src="https://images.unsplash.com/photo-1516975080664-ed2fc6a32937?auto=format&fit=crop&w=400&q=80" alt="Beauty Products" class="h-full w-full object-cover">
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-24 overflow-hidden">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center justify-between gap-6 md:flex-row">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Trusted by our Community</h2>
              <p class="mt-2 text-lg text-slate-600">See what our customers say about their experience at Fab'z.</p>
            </div>
            <div class="flex items-center gap-4 rounded-2xl bg-white p-4 shadow-sm border border-slate-100">
              <div class="text-center">
                <div class="text-2xl font-bold text-slate-900">{{ b?.review_rating }}</div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <div class="h-10 w-px bg-slate-200"></div>
              <div class="text-sm text-slate-500 font-medium">
                {{ b?.review_count }} Verified <br> Google Reviews
              </div>
            </div>
          </div>

          <div class="mt-16 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div 
              v-for="review in filteredReviews" 
              :key="review.review_id"
              class="flex flex-col rounded-2xl bg-white p-8 shadow-sm ring-1 ring-slate-100 transition-all hover:shadow-md"
            >
              <div class="flex items-center gap-4 mb-4">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="md"
                  class="ring-2 ring-(--brand-soft)"
                  :text="getInitials(review.Name || 'C')"
                />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-3.5', i <= (review.Rating || 5) ? 'fill-current' : 'text-slate-200']" />
              </div>
              <blockquote class="text-sm leading-relaxed text-slate-600 italic">
                "{{ review.Description || review.text_original }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2">
            <!-- Hours Card -->
            <div class="rounded-3xl bg-white p-8 shadow-sm border border-slate-100">
              <h2 class="flex items-center gap-3 text-2xl font-bold text-slate-900">
                <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                Opening Hours
              </h2>
              <div class="mt-8 space-y-4">
                <div 
                  v-for="(hours, day) in b?.open_hours" 
                  :key="day"
                  class="flex justify-between py-2 border-b border-slate-50 last:border-0"
                  :class="{ 'font-bold text-(--brand-ink) bg-(--brand-soft)/50 -mx-4 px-4 rounded-lg': day === today }"
                >
                  <span class="text-slate-600" :class="{ 'text-(--brand-ink)': day === today }">{{ day }}</span>
                  <div class="flex flex-col items-end">
                    <span v-for="range in hours" :key="range" class="text-slate-900 font-medium">{{ range }}</span>
                  </div>
                </div>
              </div>
              <div class="mt-8 rounded-xl bg-(--brand-soft) p-4 text-center">
                <p class="text-sm font-medium text-(--brand-ink)">
                  Please call ahead to confirm availability during holidays.
                </p>
              </div>
            </div>

            <!-- Map Card -->
            <div class="flex flex-col">
              <div class="mb-6">
                <h2 class="text-2xl font-bold text-slate-900">Our Location</h2>
                <p class="mt-2 text-slate-600">{{ address }}</p>
              </div>
              <div class="relative grow overflow-hidden rounded-3xl bg-slate-200 shadow-sm min-h-[300px]">
                <iframe 
                  v-if="googleMapsEmbed"
                  :src="googleMapsEmbed"
                  class="absolute inset-0 size-full border-0"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="flex h-full items-center justify-center bg-slate-100 text-slate-400">
                  <div class="text-center">
                    <UIcon name="i-lucide-map-pin-off" class="mx-auto size-12 mb-2" />
                    <p>Map not available</p>
                  </div>
                </div>
              </div>
              <div class="mt-6 flex flex-wrap gap-4">
                <UButton 
                  block
                  size="xl"
                  icon="i-lucide-navigation"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold grow"
                  :to="mapUrl"
                  target="_blank"
                >
                  Get Directions
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Get in Touch</h2>
              <p class="mt-4 text-lg text-slate-600">
                Have questions about our services or want to book a specialized treatment? Send us a message or call us directly.
              </p>

              <div class="mt-12 space-y-8">
                <div v-if="phoneNumber" class="flex items-start gap-5">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-2xl bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-lg font-bold text-slate-900">Phone</h3>
                    <p class="mt-1 text-slate-600">Available during salon hours</p>
                    <a :href="`tel:${phoneNumber}`" class="mt-2 block text-xl font-bold text-(--brand)">{{ phoneNumber }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-5">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-2xl bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-lg font-bold text-slate-900">Address</h3>
                    <p class="mt-1 text-slate-600">{{ address }}</p>
                  </div>
                </div>
                
                <div v-if="b?.link" class="flex items-start gap-5">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-2xl bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-info" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-lg font-bold text-slate-900">Google Listing</h3>
                    <a :href="b.link" target="_blank" rel="noopener noreferrer" class="mt-1 text-slate-600 hover:text-(--brand) underline">View on Google Maps</a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="rounded-3xl bg-white p-8 shadow-xl ring-1 ring-slate-100">
              <h3 class="text-2xl font-bold text-slate-900 mb-6">Send an Enquiry</h3>
              
              <form v-if="formStatus !== 'success'" @submit.prevent="handleForm" class="space-y-5">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid gap-5 sm:grid-cols-2">
                  <div class="space-y-1.5">
                    <label for="name" class="text-sm font-semibold text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="block w-full rounded-xl border-0 px-4 py-3 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) outline-hidden"
                      placeholder="Jane Doe"
                    >
                  </div>
                  <div class="space-y-1.5">
                    <label for="email" class="text-sm font-semibold text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="block w-full rounded-xl border-0 px-4 py-3 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) outline-hidden"
                      placeholder="jane@example.com"
                    >
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="phone" class="text-sm font-semibold text-slate-700">Phone Number</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="block w-full rounded-xl border-0 px-4 py-3 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) outline-hidden"
                    placeholder="+92 000 0000000"
                  >
                </div>

                <div class="space-y-1.5">
                  <label for="message" class="text-sm font-semibold text-slate-700">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    rows="4" 
                    required 
                    maxlength="2000"
                    class="block w-full rounded-xl border-0 px-4 py-3 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) outline-hidden"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="flex w-full items-center justify-center gap-2 rounded-xl bg-(--brand) px-6 py-4 text-lg font-bold text-white shadow-lg transition-all hover:bg-(--brand-dark) active:scale-[0.98] disabled:opacity-50"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    <span>{{ formStatus === 'sending' ? 'Opening Email app...' : 'Send Message' }}</span>
                  </button>
                  <p class="mt-3 text-center text-xs text-slate-400">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>

              <div v-else class="text-center py-12" aria-live="polite">
                <div class="mx-auto flex size-16 items-center justify-center rounded-full bg-green-100 text-green-600 mb-6">
                  <UIcon name="i-lucide-check" class="size-8" />
                </div>
                <h4 class="text-2xl font-bold text-slate-900">App ready!</h4>
                <p class="mt-3 text-slate-600">
                  Your email application should have opened. If it did not, please contact us directly at <span class="font-bold text-(--brand)">{{ phoneNumber }}</span>.
                </p>
                <UButton variant="ghost" class="mt-6" @click="formStatus = 'idle'">Send another message</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900">Frequently Asked Questions</h2>
          </div>
          <div class="space-y-4">
            <UAccordion 
              color="pink"
              variant="soft"
              size="xl"
              :items="[
                { label: 'What are your opening hours?', content: `We are generally open from 12:00 AM to 8:30 AM and 12:00 PM to 12:00 AM most days, including weekends.` },
                { label: 'Where is Fab\'z Beauty Salon located?', content: `We are located at House#D63, block DD Street No. 20, near masjid Abdul Rehman, PWD Housing Society Phase 1, Islamabad.` },
                { label: 'Do you offer bridal makeup?', content: 'Yes, we have senior artists specializing in bridal and party makeovers. We highly recommend booking in advance.' },
                { label: 'How can I book an appointment?', content: `You can call us directly at ${phoneNumber} to secure your slot.` }
              ]"
            />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 pt-16 pb-24 md:pb-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="col-span-2">
            <a href="#" class="text-2xl font-bold text-white tracking-tight">{{ businessName }}</a>
            <p class="mt-4 max-w-md text-slate-400 leading-relaxed">
              Premium beauty and salon services in Islamabad. Dedicated to providing professional care and stunning results for every client.
            </p>
          </div>
          <div>
            <h4 class="text-sm font-bold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="mt-4 space-y-2">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-slate-400 hover:text-(--brand)">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-sm font-bold uppercase tracking-wider text-white">Contact</h4>
            <ul class="mt-4 space-y-3">
              <li v-if="phoneNumber" class="flex items-center gap-2 text-slate-400">
                <UIcon name="i-lucide-phone" class="size-4" />
                <a :href="`tel:${phoneNumber}`" class="hover:text-(--brand)">{{ phoneNumber }}</a>
              </li>
              <li class="flex items-start gap-2 text-slate-400">
                <UIcon name="i-lucide-map-pin" class="size-4 mt-1 shrink-0" />
                <span>{{ address }}</span>
              </li>
            </ul>
          </div>
        </div>
        <div class="mt-16 border-t border-slate-800 pt-8 text-center text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 left-0 z-50 w-full md:hidden bg-white/95 border-t border-slate-100 shadow-[0_-4px_12px_rgba(0,0,0,0.05)] pb-[env(safe-area-inset-bottom)] backdrop-blur-md">
      <div class="flex items-center gap-3 p-3">
        <UButton 
          v-if="phoneNumber"
          block
          size="xl" 
          icon="i-lucide-phone"
          :to="`tel:${phoneNumber}`"
          class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold grow rounded-xl h-14"
        >
          Call
        </UButton>
        <UButton 
          block
          size="xl" 
          icon="i-lucide-navigation"
          variant="outline"
          :to="mapUrl"
          target="_blank"
          class="border-slate-200 text-slate-700 font-bold grow rounded-xl h-14"
        >
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #be185d;
  --brand-dark: #9d174d;
  --brand-soft: #fff1f2;
  --brand-ink: #4c0519;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fadeIn 0.6s ease-out forwards;
}
</style>
