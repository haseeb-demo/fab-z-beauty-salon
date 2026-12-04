<script setup lang="ts">
/**
 * Fab'z Beauty Salon - Landing Page
 * Created with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "Fab'z Beauty Salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "House#D63, Block DD Street No. 20, near masjid Abdul Rehman, PWD Housing Society Phase 1 Pakistan Town, Islamabad, 45710, Pakistan",
  complete_address: {
    borough: "PWD Housing Society Phase 1 Pakistan Town",
    street: "House#D63, block DD Street No. 20, near masjid Abdul Rehman",
    city: "Islamabad",
    postal_code: "45710",
    state: "",
    country: "PK"
  },
  phone: "+92 318 8650332",
  review_count: 39,
  review_rating: 4.5,
  reviews_per_rating: {
    "1": 3,
    "2": 0,
    "3": 2,
    "4": 2,
    "5": 32
  },
  latitude: 33.5776249,
  longitude: 73.1478091,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeiBrc86t4Q9BI0IwgXUqeveDTyvvld89lO2w-Kf0W-cAW22tvcE4IkkZNPec-Awg5waOqPXIUb6QPk8s7RpTG5jR5trucGVGREhKoDFLhrqG92TShHhpWReoafU8HuQKR5Q7G6uA=w1200-h800-p-k-no",
  open_hours: {
    "Monday": ["12–8:30 AM", "12 PM–12 AM"],
    "Tuesday": ["12–8:30 AM", "12 PM–12 AM"],
    "Wednesday": ["12–8:30 AM", "12 PM–12 AM"],
    "Thursday": ["12–8:30 AM", "12 PM–12 AM"],
    "Friday": ["12–8:30 AM"],
    "Saturday": ["12 PM–12 AM"],
    "Sunday": ["12–8:30 AM", "12 PM–12 AM"]
  },
  user_reviews: [
    {
      Name: "saba sarwar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocL1p0QlgC0N1DX1FSzEHvhjpHnsJBFYGEMfSAI329k5ZA9mjw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Sarjeena did a great job! Very nice haircut! Best blow dry by iqra",
      published_at: "2026-08-31T10:36:10.022638Z"
    },
    {
      Name: "Hafsa Jamal",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKEzzB-JccL0yrnmajVB6LgeHbUVVA89jU9tV8pDATsrx4_bw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Ms Saba such a well trained staff loved the services everything was so good and the massage was on top❤️\nThank you",
      published_at: "2026-08-13T11:01:32.395314Z"
    },
    {
      Name: "Arooj Zahra",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLMMjBHk61zUH59Kv64OR21BDxucbP2x_10puN9n23JpyUd_Q=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Had my senior artist party makeup from shehzadi. No doubt she has magic in her hands. So skilled for her job. Had an amazing experience for her. Will always be coming to shehzadi for my every event makeover.",
      published_at: "2025-06-19T08:54:33.232753Z"
    },
    {
      Name: "Izzel Li",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVlqh0-K3RMnzk_870r-vZqZps6mlsSF19qtFwL2izj5gQvMkVC=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "Tried their meni pedi and facial. I have to admit the quality of their service is beyond professional. My skin felt like cotton, so soft and clear 😉.",
      published_at: "2021-04-18T17:22:55.833438Z"
    }
  ]
}

// Accent Color Configuration
const brandStyles = {
  '--brand': '#be123c', // rose-700
  '--brand-dark': '#9f1239', // rose-800
  '--brand-soft': '#fff1f2', // rose-50
  '--brand-ink': '#881337', // rose-900
}

// Computed Data
const phoneDigits = computed(() => business.phone.replace(/\D/g, ''))
const displayAddress = computed(() => {
  const c = business.complete_address
  return `${c.street}, ${c.city}, ${c.postal_code}, Pakistan`
})

const services = [
  { name: 'Professional Haircuts', description: 'Expert styling and cutting by Sarjeena and team.' },
  { name: 'Blow Dry & Styling', description: 'Premium blow dry services for every occasion.' },
  { name: 'Facial Treatments', description: 'Deep cleansing and skin rejuvenation for soft, clear skin.' },
  { name: 'Mani-Pedi', description: 'Complete hand and foot care services.' },
  { name: 'Event Makeup', description: 'Senior artist makeup for parties and special occasions.' },
  { name: 'Relaxing Massage', description: 'Professional massage services as mentioned by our guests.' }
]

const todayWeekday = ref<string | null>(null)
onMounted(() => {
  try {
    todayWeekday.value = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: business.timezone 
    }).format(new Date())
  } catch (e) {
    todayWeekday.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// Mobile Menu State
const isMenuOpen = ref(false)
const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}
const closeMenu = () => {
  isMenuOpen.value = false
}

// SEO
const city = business.complete_address.city
const title = `${business.title} | ${business.category} in ${city}`
const description = `Professional beauty services in ${business.complete_address.borough}, ${city}. Offering expert haircuts, facials, makeup, and mani-pedi services with a ${business.review_rating} star rating.`

useSeoMeta({
  title,
  ogTitle: title,
  description,
  ogDescription: description,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: 'PK',
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
])

// Mandatory OG Images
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

// Helpers
const formatDate = (dateStr: string) => {
  const date = new Date(dateStr)
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(date)
}
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-gray-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center">
          <a href="#" class="text-xl font-serif font-bold text-gray-900 tracking-tight" @click="closeMenu">
            Fab'z<span class="text-(--brand-ink)">.</span>
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center space-x-8">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <a :href="`tel:${phoneDigits}`" class="inline-flex items-center justify-center px-5 py-2.5 rounded-full bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) transition-all shadow-sm focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 outline-hidden">
            Call to Book
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button" 
          class="md:hidden p-2 text-gray-600 hover:text-gray-900 focus:outline-hidden"
          @click="toggleMenu"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-18 left-0 right-0 bg-white border-b border-gray-100 shadow-xl p-4 space-y-4">
          <a href="#about" class="block px-4 py-2 text-base font-medium text-gray-900 rounded-lg hover:bg-gray-50" @click="closeMenu">About</a>
          <a href="#services" class="block px-4 py-2 text-base font-medium text-gray-900 rounded-lg hover:bg-gray-50" @click="closeMenu">Services</a>
          <a href="#reviews" class="block px-4 py-2 text-base font-medium text-gray-900 rounded-lg hover:bg-gray-50" @click="closeMenu">Reviews</a>
          <a href="#contact" class="block px-4 py-2 text-base font-medium text-gray-900 rounded-lg hover:bg-gray-50" @click="closeMenu">Contact</a>
          <a :href="`tel:${phoneDigits}`" class="block w-full text-center px-4 py-3 rounded-xl bg-(--brand) text-white font-bold shadow-md" @click="closeMenu">
            Call Now: {{ business.phone }}
          </a>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 z-10">
              <UBadge color="neutral" variant="soft" class="mb-6 rounded-full px-3 py-1 text-(--brand-ink) bg-(--brand-soft)">
                Professional Beauty Studio
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-gray-900 leading-tight tracking-tight mb-6">
                {{ business.title }}
              </h1>
              <p class="text-lg sm:text-xl text-gray-600 leading-relaxed mb-10 max-w-2xl text-pretty">
                Discover your best self at Islamabad's premier beauty destination. From expert hair transformations to rejuvenating skincare, we provide professional care tailored to your needs.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4 mb-12">
                <a :href="`tel:${phoneDigits}`" class="inline-flex items-center justify-center px-8 py-4 rounded-full bg-(--brand) text-white text-lg font-bold hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-xl focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 outline-hidden">
                  Book an Appointment
                </a>
                <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-8 py-4 rounded-full bg-white border border-gray-200 text-gray-700 text-lg font-semibold hover:bg-gray-50 transition-all shadow-sm">
                  Get Directions
                </a>
              </div>

              <div class="flex items-center space-x-4 text-sm text-gray-500">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(business.review_rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-4 fill-current" />
                </div>
                <span><span class="font-bold text-gray-900">{{ business.review_rating }}</span> on Google · {{ business.review_count }} Reviews</span>
              </div>
            </div>

            <div class="mt-12 lg:mt-0 lg:col-span-6 relative">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl aspect-4/3 lg:aspect-square">
                <img 
                  :src="business.thumbnail" 
                  :alt="`${business.title} – ${business.category}`"
                  width="800"
                  height="800"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.parentElement.classList.add('hidden')"
                />
                <div class="absolute inset-0 ring-1 ring-black/10 rounded-3xl pointer-events-none"></div>
              </div>
              <!-- Floating Decor -->
              <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl hidden sm:block border border-gray-50">
                <div class="flex items-center space-x-3">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-gray-500 font-medium">Available Today</p>
                    <p class="text-sm font-bold text-gray-900" v-if="todayWeekday">
                      {{ business.open_hours[todayWeekday as keyof typeof business.open_hours]?.join(' & ') || 'Check Hours' }}
                    </p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <div class="bg-gray-50 py-8 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-1">Rating</p>
              <p class="text-2xl font-serif font-bold text-gray-900">{{ business.review_rating }}/5.0</p>
            </div>
            <div class="text-center">
              <p class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-1">Reviews</p>
              <p class="text-2xl font-serif font-bold text-gray-900">{{ business.review_count }} Total</p>
            </div>
            <div class="text-center">
              <p class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-1">Location</p>
              <p class="text-xl font-serif font-bold text-gray-900">{{ business.complete_address.city }}</p>
            </div>
            <div class="text-center">
              <p class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-1">Service</p>
              <p class="text-xl font-serif font-bold text-gray-900">Professional</p>
            </div>
          </div>
        </div>
      </div>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:items-center lg:space-x-16">
            <div class="lg:w-1/2 mb-12 lg:mb-0">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 mb-8">Elevating Beauty Standards in Islamabad</h2>
              <div class="space-y-6 text-lg text-gray-600 leading-relaxed text-pretty">
                <p>
                  At {{ business.title }}, we believe that beauty is an art form. Our salon in PWD Housing Society has become a trusted sanctuary for those seeking premium grooming and relaxation services.
                </p>
                <p>
                  Our highly trained staff, including specialists like Sarjeena and Saba, are dedicated to providing a personalized experience. Whether you're here for a routine haircut or a complete event makeover, we use magic in our hands to ensure you leave feeling confident and refreshed.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-2 gap-4">
                <div class="flex items-center space-x-2 text-sm font-medium text-gray-700">
                  <UIcon name="i-lucide-check-circle-2" class="text-emerald-500 size-5" />
                  <span>Trained Specialists</span>
                </div>
                <div class="flex items-center space-x-2 text-sm font-medium text-gray-700">
                  <UIcon name="i-lucide-check-circle-2" class="text-emerald-500 size-5" />
                  <span>Premium Products</span>
                </div>
                <div class="flex items-center space-x-2 text-sm font-medium text-gray-700">
                  <UIcon name="i-lucide-check-circle-2" class="text-emerald-500 size-5" />
                  <span>Modern Techniques</span>
                </div>
                <div class="flex items-center space-x-2 text-sm font-medium text-gray-700">
                  <UIcon name="i-lucide-check-circle-2" class="text-emerald-500 size-5" />
                  <span>Relaxing Ambience</span>
                </div>
              </div>
            </div>
            <div class="lg:w-1/2">
              <div class="grid grid-cols-2 gap-4">
                <div class="bg-(--brand-soft) rounded-3xl aspect-square flex flex-col items-center justify-center p-8 text-center">
                  <UIcon name="i-lucide-smile" class="size-12 text-(--brand-ink) mb-4" />
                  <p class="text-3xl font-serif font-bold text-gray-900">30+</p>
                  <p class="text-sm text-gray-600 font-medium">Happy Clients Daily</p>
                </div>
                <div class="bg-gray-50 rounded-3xl aspect-square flex flex-col items-center justify-center p-8 text-center border border-gray-100">
                  <UIcon name="i-lucide-award" class="size-12 text-gray-400 mb-4" />
                  <p class="text-3xl font-serif font-bold text-gray-900">4.5</p>
                  <p class="text-sm text-gray-600 font-medium">Star Experience</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-32 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 mb-4">Our Signature Services</h2>
            <p class="text-lg text-gray-600">Tailored beauty solutions designed by our expert stylists and artists.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.name" class="bg-white p-8 rounded-2xl shadow-xs border border-gray-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink) mb-6">
                <UIcon :name="service.name.includes('Hair') ? 'i-lucide-scissors' : service.name.includes('Facial') ? 'i-lucide-sparkles' : 'i-lucide-heart'" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">{{ service.name }}</h3>
              <p class="text-gray-600 leading-relaxed mb-6">{{ service.description }}</p>
            </div>
          </div>
          
          <div class="mt-16 text-center">
            <p class="text-gray-500 mb-6 italic">Reviewers frequently mention our expert facials and relaxing massages.</p>
            <a :href="`tel:${phoneDigits}`" class="inline-flex items-center text-(--brand-ink) font-bold hover:underline">
              Call us for full service menu & pricing <UIcon name="i-lucide-arrow-right" class="ml-2 size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-32 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:items-start lg:space-x-16">
            <div class="lg:w-1/3 mb-16 lg:mb-0">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 mb-6">Voices of Our Guests</h2>
              <p class="text-lg text-gray-600 mb-8">Join the many clients who have experienced our magic touch in Islamabad.</p>
              
              <div class="bg-gray-50 rounded-2xl p-8 border border-gray-100">
                <div class="flex items-center justify-between mb-6">
                  <div>
                    <p class="text-5xl font-serif font-bold text-gray-900">{{ business.review_rating }}</p>
                    <div class="flex items-center text-amber-500 mt-2">
                      <UIcon v-for="i in 5" :key="i" :name="i <= 4 ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
                    </div>
                  </div>
                  <p class="text-sm text-gray-500 font-medium">Based on<br>{{ business.review_count }} Google reviews</p>
                </div>

                <div class="space-y-3">
                  <div v-for="star in ['5', '4', '3', '2', '1']" :key="star" class="flex items-center space-x-3 text-sm">
                    <span class="w-3 font-medium text-gray-600">{{ star }}</span>
                    <div class="flex-1 h-2 bg-gray-200 rounded-full overflow-hidden">
                      <div 
                        class="h-full bg-amber-400" 
                        :style="{ width: `${(Number(business.reviews_per_rating[star as keyof typeof business.reviews_per_rating]) / business.review_count) * 100}%` }"
                      ></div>
                    </div>
                    <span class="w-8 text-right text-gray-400">{{ business.reviews_per_rating[star as keyof typeof business.reviews_per_rating] }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:w-2/3">
              <div class="grid sm:grid-cols-2 gap-6">
                <div v-for="review in business.user_reviews" :key="review.Name" class="bg-white p-8 rounded-2xl shadow-xs border border-gray-100 flex flex-col">
                  <div class="flex items-center space-x-3 mb-6">
                    <div class="size-10 rounded-full bg-gray-100 overflow-hidden flex-shrink-0">
                      <img :src="review.ProfilePicture" :alt="review.Name" width="40" height="40" class="w-full h-full object-cover" @error="(e: any) => e.target.classList.add('hidden')" />
                      <div class="w-full h-full flex items-center justify-center text-gray-400 font-bold bg-gray-100" v-if="!review.ProfilePicture">
                        {{ review.Name.charAt(0) }}
                      </div>
                    </div>
                    <div>
                      <p class="text-sm font-bold text-gray-900">{{ review.Name }}</p>
                      <p class="text-xs text-gray-400">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-500 mb-4">
                    <UIcon v-for="i in 5" :key="i" :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star'" class="size-3 fill-current" :class="i > review.Rating ? 'text-gray-200' : ''" />
                  </div>
                  <blockquote class="text-gray-600 text-sm leading-relaxed whitespace-pre-line text-pretty">
                    "{{ review.Description }}"
                  </blockquote>
                </div>
              </div>
              <div class="mt-8 text-center">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-gray-400 hover:text-gray-900 transition-colors uppercase tracking-widest">
                  Read All Reviews on Google
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="contact" class="py-20 lg:py-32 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 mb-8">Find Us in Islamabad</h2>
              
              <div class="space-y-8 mb-12">
                <div class="flex items-start space-x-4">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-gray-900 uppercase tracking-wider mb-1">Our Location</p>
                    <p class="text-lg text-gray-600 leading-relaxed">{{ displayAddress }}</p>
                    <p class="text-sm text-gray-400 mt-1">Near Masjid Abdul Rehman, Pakistan Town</p>
                  </div>
                </div>

                <div class="flex items-start space-x-4">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-gray-900 uppercase tracking-wider mb-1">Contact Details</p>
                    <a :href="`tel:${phoneDigits}`" class="text-2xl font-serif font-bold text-gray-900 hover:text-(--brand-ink) transition-colors">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <!-- Hours Table -->
              <div class="bg-white rounded-3xl p-8 border border-gray-200 shadow-xs">
                <h3 class="text-xl font-bold text-gray-900 mb-6 flex items-center">
                  <UIcon name="i-lucide-clock" class="mr-2 text-gray-400" /> Opening Hours
                </h3>
                <ul class="space-y-4">
                  <li 
                    v-for="(hours, day) in business.open_hours" 
                    :key="day"
                    class="flex justify-between items-center text-sm py-1 border-b border-gray-50 last:border-0"
                    :class="{ 'text-(--brand-ink) font-bold': todayWeekday === day }"
                  >
                    <span class="flex items-center">
                      {{ day }}
                      <span v-if="todayWeekday === day" class="ml-2 inline-block size-1.5 rounded-full bg-(--brand-ink)"></span>
                    </span>
                    <span class="text-gray-500" :class="{ 'text-(--brand-ink)': todayWeekday === day }">
                      {{ hours.join(' & ') }}
                    </span>
                  </li>
                </ul>
              </div>
            </div>

            <!-- Map -->
            <div class="h-[500px] lg:h-full min-h-[500px] rounded-3xl overflow-hidden shadow-xl border border-gray-200 relative group">
              <iframe
                src="https://www.google.com/maps?q=33.5776249,73.1478091&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen="false"
                loading="lazy"
                title="Map showing Fab'z Beauty Salon location in Islamabad"
                referrerpolicy="no-referrer-when-downgrade"
                class="absolute inset-0 grayscale contrast-125 opacity-90 group-hover:grayscale-0 group-hover:opacity-100 transition-all duration-700"
              ></iframe>
              <div class="absolute bottom-6 left-6 right-6 flex flex-col sm:flex-row gap-3">
                <a 
                  :href="`https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="flex-1 bg-white px-6 py-4 rounded-2xl shadow-xl text-center font-bold text-gray-900 hover:bg-gray-50 transition-colors flex items-center justify-center"
                >
                  <UIcon name="i-lucide-navigation" class="mr-2" /> Open in Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Final CTA -->
      <section class="py-20 lg:py-32 bg-(--brand-ink) text-white overflow-hidden relative">
        <div class="absolute top-0 right-0 -translate-y-1/2 translate-x-1/2 size-96 bg-white/5 rounded-full blur-3xl"></div>
        <div class="absolute bottom-0 left-0 translate-y-1/2 -translate-x-1/2 size-96 bg-white/5 rounded-full blur-3xl"></div>
        
        <div class="max-w-4xl mx-auto px-4 text-center relative z-10">
          <h2 class="text-4xl sm:text-5xl font-serif font-bold mb-8">Ready to transform your look?</h2>
          <p class="text-xl text-rose-100 mb-12 leading-relaxed">
            Call us today to schedule your session with our expert artists. We look forward to welcoming you to {{ business.title }}.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-6">
            <a :href="`tel:${phoneDigits}`" class="w-full sm:w-auto px-10 py-5 rounded-full bg-white text-(--brand-ink) text-xl font-bold hover:bg-rose-50 transition-all shadow-xl">
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 md:col-span-2">
            <a href="#" class="text-2xl font-serif font-bold tracking-tight mb-6 inline-block">
              Fab'z<span class="text-(--brand)">.</span>
            </a>
            <p class="text-gray-400 max-w-sm mb-8 leading-relaxed">
              Islamabad's premium beauty salon specializing in expert hair, skin, and event makeover services.
            </p>
            <div class="flex space-x-6 text-gray-500">
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors" aria-label="Google Maps">
                <UIcon name="i-lucide-map" class="size-6" />
              </a>
            </div>
          </div>

          <div>
            <h4 class="text-sm font-bold uppercase tracking-widest text-gray-500 mb-6">Navigation</h4>
            <ul class="space-y-4 text-gray-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Guest Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Location & Hours</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold uppercase tracking-widest text-gray-500 mb-6">Connect</h4>
            <ul class="space-y-4 text-gray-400">
              <li class="flex items-center">
                <UIcon name="i-lucide-phone" class="mr-3 size-4" />
                <a :href="`tel:${phoneDigits}`" class="hover:text-white">{{ business.phone }}</a>
              </li>
              <li class="flex items-start">
                <UIcon name="i-lucide-map-pin" class="mr-3 size-4 mt-1" />
                <span class="text-sm">{{ business.complete_address.city }}, Pakistan</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-800 flex flex-col md:flex-row justify-between items-center text-sm text-gray-500 space-y-4 md:space-y-0 text-center md:text-left">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Professional Beauty Services in Islamabad</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --brand: #be123c;
  --brand-dark: #9f1239;
  --brand-soft: #fff1f2;
  --brand-ink: #881337;
}

body {
  font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

h1, h2, h3, .font-serif {
  font-family: ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
}

.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
