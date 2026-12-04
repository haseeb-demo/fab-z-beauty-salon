<script setup lang="ts">
import { ref, computed } from 'vue'

const business = {
  longitude: 73.1478091,
  input_id: "737f5e7b-5f04-456c-b76d-62a94f1809de",
  link: "https://www.google.com/maps/place/Fab%27z+Beauty+Salon/data=!4m7!3m6!1s0x38dfed7e41196c67:0x2eac70714b5ee059!8m2!3d33.5776249!4d73.1478091!16s%2Fg%2F11nyvm3pwl!19sChIJZ2wZQX7t3zgRWeBeS3FwrC4?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  cid: "3363186653637042265",
  title: "Fab'z Beauty Salon",
  categories: ["Beauty salon"],
  category: "Beauty salon",
  address: "House#D63, Fab'z Beauty Salon, block DD Street No. 20, near masjid Abdul Rehman, PWD Housing Society Phase 1 Pakistan Town, Islamabad, 45710, Pakistan",
  open_hours: {
    Friday: ["12–8:30 AM"],
    Monday: ["12–8:30 AM", "12 PM–12 AM"],
    Saturday: ["12 PM–12 AM"],
    Sunday: ["12–8:30 AM", "12 PM–12 AM"],
    Thursday: ["12–8:30 AM", "12 PM–12 AM"],
    Tuesday: ["12–8:30 AM", "12 PM–12 AM"],
    Wednesday: ["12–8:30 AM", "12 PM–12 AM"]
  },
  phone: "+92 318 8650332",
  plus_code: "H4HX+24 Islamabad, Pakistan",
  review_count: 39,
  review_rating: 4.5,
  reviews_per_rating: { "1": 3, "2": 0, "3": 2, "4": 2, "5": 32 },
  latitude: 33.577624899999996,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeiBrc86t4Q9BI0IwgXUqeveDTyvvld89lO2w-Kf0W-cAW22tvcE4IkkZNPec-Awg5waOqPXIUb6QPk8s7RpTG5jR5trucGVGREhKoDFLhrqG92TShHhpWReoafU8HuQKR5Q7G6uA=w427-h240-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "PWD Housing Society Phase 1 Pakistan Town",
    street: "House#D63, block DD Street No. 20, near masjid Abdul Rehman",
    city: "Islamabad",
    postal_code: "45710",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "saba sarwar",
      Rating: 5,
      Description: "Sarjeena did a great job! Very nice haircut! Best blow dry by iqra",
      When: "3 months ago",
      text_original: "Sarjeena did a great job! Very nice haircut! Best blow dry by iqra"
    },
    {
      Name: "Hafsa Jamal",
      Rating: 5,
      Description: "Ms Saba such a well trained staff loved the services everything was so good and the massage was on top❤️\nThank you",
      When: "3 months ago",
      text_original: "Ms Saba such a well trained staff loved the services everything was so good and the massage was on top❤️\nThank you"
    },
    {
      Name: "Moeeza Tayyab",
      Rating: 1,
      Description: "Went for a facial and the products they use are not the ones actually tell us about and rather than doing the facial they keep massaging your head like thats what a facial is and then they force you to leave a reiview by standing beside you and asking you to do it again and again. Its a shitty service and would not recommend going there. This is my 3rd experience with them.",
      When: "a year ago",
      text_original: "Went for a facial and the products they use are not the ones actually tell us about and rather than doing the facial they keep massaging your head like thats what a facial is and then they force you to leave a reiview by standing beside you and asking you to do it again and again. Its a shitty service and would not recommend going there. This is my 3rd experience with them."
    },
    {
      Name: "Arooj Zahra",
      Rating: 5,
      Description: "Had my senior artist party makeup from shehzadi. No doubt she has magic in her hands. So skilled for her job. Had an amazing experience for her. Will always be coming to shehzadi for my every event makeover. She is Soo nice humble and cooperative. If anybody's wants a top notch look than shehzadi from i8 branch is highly recommended ❤️",
      When: "a year ago",
      text_original: "Had my senior artist party makeup from shehzadi. No doubt she has magic in her hands. So skilled for her job. Had an amazing experience for her. Will always be coming to shehzadi for my every event makeover. She is Soo nice humble and cooperative. If anybody's wants a top notch look than shehzadi from i8 branch is highly recommended ❤️"
    },
    {
      Name: "Izzel Li",
      Rating: 4,
      Description: "Tried their meni pedi and facial. I have to admit the quality of their service is beyond professional. My skin felt like cotton, so soft and clear 😉.\nDefinitely trying it again.",
      When: "5 years ago",
      text_original: "Tried their meni pedi and facial. I have to admit the quality of their service is beyond professional. My skin felt like cotton, so soft and clear 😉.\nDefinitely trying it again."
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Visit ${business.title}, a premier beauty salon located in PWD Housing Society Phase 1 Pakistan Town, Islamabad. Professional haircuts, styling, manicures, pedicures, facials, and makeup services.`,
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: `Experience professional beauty care at ${business.title} in Islamabad. Check out our services, reviews, and opening hours.`,
  ogImage: business.thumbnail
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800
})

const mobileMenuOpen = ref(false)

const servicesList = [
  {
    title: "Hair Styling & Cuts",
    description: "Expert haircuts, styling, and professional blow dries tailored to your personal look.",
    icon: "i-lucide-scissors"
  },
  {
    title: "Facials & Skincare",
    description: "Refreshing facials designed to cleanse, nourish, and leave your skin feeling soft and clear.",
    icon: "i-lucide-sparkles"
  },
  {
    title: "Manicure & Pedicure",
    description: "Complete nail care and pampering treatments to keep your hands and feet looking pristine.",
    icon: "i-lucide-hand"
  },
  {
    title: "Event & Party Makeup",
    description: "Professional makeup artistry for weddings, parties, and special occasions by skilled senior artists.",
    icon: "i-lucide-palette"
  }
]
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-pink-100 selection:text-pink-900">
      
      <!-- Top Bar / Navigation -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex items-center justify-between h-20">
            <!-- Logo / Title -->
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-xl bg-pink-50 flex items-center justify-center text-pink-600 font-bold text-xl shadow-sm">
                F
              </div>
              <div>
                <span class="text-xl font-bold tracking-tight text-gray-900 block">{{ business.title }}</span>
                <span class="text-xs text-gray-500 font-medium uppercase tracking-wider">{{ business.category }}</span>
              </div>
            </div>

            <!-- Desktop Nav -->
            <nav class="hidden md:flex items-center gap-8">
              <a href="#about" class="text-sm font-medium text-gray-600 hover:text-pink-600 transition-colors">About</a>
              <a href="#services" class="text-sm font-medium text-gray-600 hover:text-pink-600 transition-colors">Services</a>
              <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-pink-600 transition-colors">Reviews</a>
              <a href="#hours" class="text-sm font-medium text-gray-600 hover:text-pink-600 transition-colors">Hours</a>
              <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-pink-600 transition-colors">Contact</a>
            </nav>

            <!-- Actions -->
            <div class="hidden sm:flex items-center gap-4">
              <UButton
                :to="`tel:${business.phone}`"
                icon="i-lucide-phone"
                color="neutral"
                variant="subtle"
                class="font-medium"
              >
                {{ business.phone }}
              </UButton>
              <UButton
                :to="business.link"
                target="_blank"
                icon="i-lucide-map-pin"
                color="primary"
                class="bg-pink-600 hover:bg-pink-700 text-white font-medium shadow-sm"
              >
                Get Directions
              </UButton>
            </div>

            <!-- Mobile Menu Toggle -->
            <div class="flex md:hidden items-center">
              <UButton
                variant="ghost"
                color="neutral"
                :icon="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'"
                @click="mobileMenuOpen = !mobileMenuOpen"
                aria-label="Toggle menu"
              />
            </div>
          </div>
        </div>

        <!-- Mobile Navigation Menu -->
        <div v-if="mobileMenuOpen" class="md:hidden border-t border-gray-100 bg-white px-4 pt-4 pb-6 space-y-3">
          <a
            href="#about"
            @click="mobileMenuOpen = false"
            class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50"
          >
            About
          </a>
          <a
            href="#services"
            @click="mobileMenuOpen = false"
            class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50"
          >
            Services
          </a>
          <a
            href="#reviews"
            @click="mobileMenuOpen = false"
            class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50"
          >
            Reviews
          </a>
          <a
            href="#hours"
            @click="mobileMenuOpen = false"
            class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50"
          >
            Hours
          </a>
          <a
            href="#contact"
            @click="mobileMenuOpen = false"
            class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50"
          >
            Contact
          </a>
          <div class="pt-2 flex flex-col gap-2">
            <UButton
              :to="`tel:${business.phone}`"
              icon="i-lucide-phone"
              color="neutral"
              variant="subtle"
              block
            >
              {{ business.phone }}
            </UButton>
            <UButton
              :to="business.link"
              target="_blank"
              icon="i-lucide-map-pin"
              color="primary"
              block
              class="bg-pink-600 hover:bg-pink-700 text-white"
            >
              Get Directions
            </UButton>
          </div>
        </div>
      </header>

      <main>
        <!-- Hero Section -->
        <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-gradient-to-b from-pink-50/50 to-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
              
              <!-- Hero Content -->
              <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pink-100 text-pink-800 text-xs font-semibold tracking-wide uppercase">
                  <UIcon name="i-lucide-sparkles" class="w-4 h-4" />
                  Premier Beauty Salon in Islamabad
                </div>
                
                <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-tight">
                  Enhance Your Natural Beauty at <span class="text-pink-600">{{ business.title }}</span>
                </h1>
                
                <p class="text-lg text-gray-600 max-w-2xl mx-auto lg:mx-0">
                  Step into an atmosphere of relaxation and professional care. From expert haircuts and stunning blow dries to rejuvenating facials and flawless event makeup in Islamabad.
                </p>

                <!-- Rating badge -->
                <div class="flex items-center justify-center lg:justify-start gap-3 pt-2">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                  </div>
                  <span class="text-sm font-semibold text-gray-900">{{ business.review_rating }} out of 5</span>
                  <span class="text-sm text-gray-500">({{ business.review_count }} Google Reviews)</span>
                </div>

                <!-- CTA buttons -->
                <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                  <UButton
                    :to="`tel:${business.phone}`"
                    icon="i-lucide-phone-call"
                    size="xl"
                    color="primary"
                    class="w-full sm:w-auto bg-pink-600 hover:bg-pink-700 text-white font-semibold px-8 shadow-md"
                  >
                    Call for Appointment
                  </UButton>
                  <UButton
                    :to="business.link"
                    target="_blank"
                    icon="i-lucide-navigation"
                    size="xl"
                    color="neutral"
                    variant="outline"
                    class="w-full sm:w-auto font-semibold px-8"
                  >
                    View on Google Maps
                  </UButton>
                </div>
              </div>

              <!-- Hero Image / Visual -->
              <div class="lg:col-span-5">
                <div class="relative mx-auto max-w-md lg:max-w-none">
                  <div class="absolute -inset-1 rounded-3xl bg-gradient-to-r from-pink-400 to-purple-400 opacity-30 blur-lg"></div>
                  <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-white border border-gray-100 aspect-[4/3] sm:aspect-[16/10] lg:aspect-[4/3]">
                    <img 
                      :src="business.thumbnail" 
                      :alt="business.title"
                      class="w-full h-full object-cover transform hover:scale-105 transition-transform duration-700"
                      loading="eager"
                    />
                  </div>
                </div>
              </div>

            </div>
          </div>
        </section>

        <!-- Highlights Bar -->
        <section class="border-y border-gray-100 bg-white py-8">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
              <div class="space-y-1">
                <div class="text-3xl font-bold text-gray-900">{{ business.review_rating }}★</div>
                <div class="text-sm text-gray-500 font-medium">Overall Client Rating</div>
              </div>
              <div class="space-y-1">
                <div class="text-3xl font-bold text-gray-900">{{ business.review_count }}+</div>
                <div class="text-sm text-gray-500 font-medium">Verified Reviews</div>
              </div>
              <div class="space-y-1">
                <div class="text-3xl font-bold text-gray-900">Expert</div>
                <div class="text-sm text-gray-500 font-medium">Skilled Stylists</div>
              </div>
              <div class="space-y-1">
                <div class="text-3xl font-bold text-gray-900">Islamabad</div>
                <div class="text-sm text-gray-500 font-medium">Pakistan Town Phase 1</div>
              </div>
            </div>
          </div>
        </section>

        <!-- About Section -->
        <section id="about" class="py-20 lg:py-28 bg-gray-50/50">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
              
              <!-- Left Thumbnail / Image Card -->
              <div class="lg:col-span-6">
                <div class="relative rounded-2xl overflow-hidden shadow-xl bg-white border border-gray-200 aspect-[4/3]">
                  <img 
                    :src="business.thumbnail" 
                    :alt="`${business.title} Interior`"
                    class="w-full h-full object-cover"
                    loading="lazy"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/50 via-transparent to-transparent flex items-end p-6">
                    <div class="text-white">
                      <span class="text-xs uppercase tracking-wider font-semibold bg-pink-600 px-2.5 py-1 rounded-md">Welcome</span>
                      <p class="text-lg font-bold mt-1">Your comfort and satisfaction are our top priorities.</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Right Content -->
              <div class="lg:col-span-6 space-y-6">
                <div class="inline-flex items-center gap-2 text-pink-600 text-sm font-semibold tracking-wide uppercase">
                  <UIcon name="i-lucide-heart" class="w-4 h-4" />
                  About Our Salon
                </div>

                <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
                  Dedicated to Professional Beauty Care & Styling
                </h2>

                <p class="text-gray-600 leading-relaxed">
                  Located in PWD Housing Society Phase 1 Pakistan Town, Islamabad, <strong class="text-gray-900">{{ business.title }}</strong> offers an inviting sanctuary for clients looking to unwind and refresh their personal style. 
                </p>

                <p class="text-gray-600 leading-relaxed">
                  Our trained staff provides attentive care across a variety of beauty services, ensuring you receive personalized attention from the moment you walk through our doors.
                </p>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                  <div class="flex items-start gap-3">
                    <div class="w-8 h-8 rounded-lg bg-pink-100 flex items-center justify-center text-pink-600 flex-shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-5 h-5" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-gray-900 text-sm">Trained Staff</h3>
                      <p class="text-xs text-gray-500">Experienced beauty and hair professionals.</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <div class="w-8 h-8 rounded-lg bg-pink-100 flex items-center justify-center text-pink-600 flex-shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-5 h-5" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-gray-900 text-sm">Quality Products</h3>
                      <p class="text-xs text-gray-500">Carefully selected products for radiant results.</p>
                    </div>
                  </div>
                </div>

                <div class="pt-4">
                  <UButton
                    :to="`tel:${business.phone}`"
                    color="primary"
                    icon="i-lucide-phone"
                    class="bg-pink-600 hover:bg-pink-700 text-white font-medium"
                  >
                    Book Your Visit Today
                  </UButton>
                </div>
              </div>

            </div>
          </div>
        </section>

        <!-- Services Section -->
        <section id="services" class="py-20 lg:py-28 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
              <span class="text-pink-600 text-sm font-semibold tracking-wide uppercase">Our Offerings</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
                Beauty & Personal Care Services
              </h2>
              <p class="text-gray-600 text-base sm:text-lg">
                Explore our core salon services designed to help you look and feel your absolute best.
              </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
              <div 
                v-for="(service, index) in servicesList" 
                :key="index"
                class="bg-gray-50/50 rounded-2xl p-8 border border-gray-100 hover:border-pink-200 transition-all duration-300 hover:shadow-lg flex flex-col justify-between group"
              >
                <div class="space-y-4">
                  <div class="w-12 h-12 rounded-xl bg-pink-100 flex items-center justify-center text-pink-600 group-hover:bg-pink-600 group-hover:text-white transition-colors duration-300">
                    <UIcon :name="service.icon" class="w-6 h-6" />
                  </div>
                  <h3 class="text-xl font-bold text-gray-900">{{ service.title }}</h3>
                  <p class="text-gray-600 text-sm leading-relaxed">{{ service.description }}</p>
                </div>

                <div class="pt-6 mt-6 border-t border-gray-200/60">
                  <a :href="`tel:${business.phone}`" class="inline-flex items-center gap-1.5 text-sm font-semibold text-pink-600 hover:text-pink-700">
                    Inquire / Book
                    <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                  </a>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Customer Reviews Section -->
        <section id="reviews" class="py-20 lg:py-28 bg-gray-50/50">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
              <span class="text-pink-600 text-sm font-semibold tracking-wide uppercase">Testimonials</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
                What Our Clients Say
              </h2>
              <div class="flex items-center justify-center gap-2 pt-2">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <span class="font-bold text-gray-900 text-lg">{{ business.review_rating }}</span>
                <span class="text-gray-500">({{ business.review_count }} reviews on Google)</span>
              </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
              <div 
                v-for="(review, index) in business.user_reviews" 
                :key="index"
                class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm flex flex-col justify-between space-y-6"
              >
                <div class="space-y-4">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center text-amber-500">
                      <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                    </div>
                    <span class="text-xs text-gray-400 font-medium">{{ review.When }}</span>
                  </div>

                  <p class="text-gray-700 text-sm italic leading-relaxed">
                    "{{ review.text_original || review.Description }}"
                  </p>
                </div>

                <div class="flex items-center gap-3 pt-4 border-t border-gray-100">
                  <div class="w-10 h-10 rounded-full bg-pink-100 flex items-center justify-center text-pink-700 font-bold text-sm">
                    {{ review.Name.charAt(0).toUpperCase() }}
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">{{ review.Name }}</h3>
                    <span class="text-xs text-gray-500">Google Reviewer</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Hours & Location Section -->
        <section id="hours" class="py-20 lg:py-28 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
              
              <!-- Opening Hours Card -->
              <div class="lg:col-span-6 bg-gray-50 rounded-2xl p-8 border border-gray-100 flex flex-col justify-between">
                <div>
                  <div class="inline-flex items-center gap-2 text-pink-600 text-sm font-semibold tracking-wide uppercase mb-3">
                    <UIcon name="i-lucide-clock" class="w-4 h-4" />
                    Operating Schedule
                  </div>
                  <h3 class="text-2xl font-bold text-gray-900 mb-6">Opening Hours</h3>

                  <div class="space-y-3">
                    <div 
                      v-for="(times, day) in business.open_hours" 
                      :key="day"
                      class="flex items-center justify-between py-2.5 border-b border-gray-200/60 text-sm"
                    >
                      <span class="font-medium text-gray-800">{{ day }}</span>
                      <span class="text-gray-600 font-semibold">{{ times.join(', ') }}</span>
                    </div>
                  </div>
                </div>

                <div class="mt-8 pt-6 border-t border-gray-200">
                  <p class="text-xs text-gray-500 mb-4">Times are listed according to {{ business.timezone }} timezone.</p>
                  <UButton
                    :to="`tel:${business.phone}`"
                    icon="i-lucide-phone"
                    color="primary"
                    block
                    class="bg-pink-600 hover:bg-pink-700 text-white font-medium"
                  >
                    Call to Confirm Slot
                  </UButton>
                </div>
              </div>

              <!-- Location & Visit Card -->
              <div id="contact" class="lg:col-span-6 bg-gray-50 rounded-2xl p-8 border border-gray-100 flex flex-col justify-between">
                <div>
                  <div class="inline-flex items-center gap-2 text-pink-600 text-sm font-semibold tracking-wide uppercase mb-3">
                    <UIcon name="i-lucide-map-pin" class="w-4 h-4" />
                    Visit Us
                  </div>
                  <h3 class="text-2xl font-bold text-gray-900 mb-6">Location & Contact</h3>

                  <div class="space-y-4 text-sm text-gray-700">
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-map" class="w-5 h-5 text-pink-600 flex-shrink-0 mt-0.5" />
                      <div>
                        <strong class="block text-gray-900 mb-0.5">Address:</strong>
                        <span>{{ business.address }}</span>
                      </div>
                    </div>

                    <div class="flex items-center gap-3">
                      <UIcon name="i-lucide-phone" class="w-5 h-5 text-pink-600 flex-shrink-0" />
                      <div>
                        <strong class="block text-gray-900 mb-0.5">Phone:</strong>
                        <a :href="`tel:${business.phone}`" class="text-pink-600 font-semibold hover:underline">{{ business.phone }}</a>
                      </div>
                    </div>

                    <div class="flex items-center gap-3">
                      <UIcon name="i-lucide-navigation-2" class="w-5 h-5 text-pink-600 flex-shrink-0" />
                      <div>
                        <strong class="block text-gray-900 mb-0.5">Plus Code:</strong>
                        <span>{{ business.plus_code }}</span>
                      </div>
                    </div>
                  </div>
                </div>

                <div class="mt-8 pt-6 border-t border-gray-200">
                  <UButton
                    :to="business.link"
                    target="_blank"
                    icon="i-lucide-map-pin"
                    color="primary"
                    block
                    class="bg-pink-600 hover:bg-pink-700 text-white font-medium"
                  >
                    Open in Google Maps
                  </UButton>
                </div>
              </div>

            </div>
          </div>
        </section>

      </main>

      <!-- Footer -->
      <footer class="bg-gray-900 text-gray-300 py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-gray-800">
            
            <!-- Col 1 -->
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-pink-600 flex items-center justify-center text-white font-bold text-xl">
                  F
                </div>
                <span class="text-xl font-bold tracking-tight text-white">{{ business.title }}</span>
              </div>
              <p class="text-sm text-gray-400 max-w-xs">
                Your premier destination for professional beauty treatments, hair care, and styling in Islamabad.
              </p>
            </div>

            <!-- Col 2 -->
            <div class="space-y-3">
              <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Quick Links</h4>
              <ul class="space-y-2 text-sm">
                <li><a href="#about" class="hover:text-pink-400 transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-pink-400 transition-colors">Services</a></li>
                <li><a href="#reviews" class="hover:text-pink-400 transition-colors">Client Reviews</a></li>
                <li><a href="#hours" class="hover:text-pink-400 transition-colors">Opening Hours</a></li>
                <li><a href="#contact" class="hover:text-pink-400 transition-colors">Contact & Location</a></li>
              </ul>
            </div>

            <!-- Col 3 -->
            <div class="space-y-3">
              <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Get in Touch</h4>
              <p class="text-sm text-gray-400">{{ business.address }}</p>
              <p class="text-sm">
                <a :href="`tel:${business.phone}`" class="text-pink-400 hover:underline font-semibold">{{ business.phone }}</a>
              </p>
              <div class="pt-2">
                <UButton
                  :to="business.link"
                  target="_blank"
                  icon="i-lucide-map-pin"
                  size="sm"
                  color="neutral"
                  variant="subtle"
                  class="bg-gray-800 text-white hover:bg-gray-700"
                >
                  Get Directions
                </UButton>
              </div>
            </div>

          </div>

          <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
            <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
            <p>Powered by Nuxt & Nuxt UI.</p>
          </div>
        </div>
      </footer>

    </div>
  </UApp>
</template>
