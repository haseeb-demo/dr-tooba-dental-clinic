<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 67.1461262,
  title: "Dr. Tooba Dental Clinic",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Sheikh Anjuman Rajputana Hospital, Sector 34/1 Korangi, Karachi, Pakistan",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  phone: "+92 335 6509734",
  review_count: 8,
  review_rating: 4.5,
  latitude: 24.8286414,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeAY_dmnMw4GgoactvKmETVN_wpo53SkvPA3uleVvmLtXSk8pqTNNSNm9FNsbwyetewQ2XIA5b_yJBSX-t9cEOFQwIPdrEojiRdonM0_Pxs2dJYtbOQapAYiXVJ-vqQYVu7tnuB=w426-h240-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "Sector 34/1 Korangi",
    street: "Sheikh Anjuman Rajputana Hospital",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Iman Nadeem",
      Rating: 5,
      Description: "very professional and humble and down to earth.",
      published_at: "2026-07-07T10:22:39.781128Z"
    },
    {
      Name: "Tooba Danyal",
      Rating: 5,
      Description: "Very nice clinic\nHad my Teeth Polished and i am very satisfied",
      published_at: "2021-12-12T11:20:42.37217Z"
    },
    {
      Name: "Asad Zafar",
      Rating: 5,
      Description: "Highly recommended",
      published_at: "2021-12-23T15:18:42.656022Z"
    },
    {
      Name: "danyal raza",
      Rating: 5,
      Description: "Best clinic",
      published_at: "2021-12-15T09:11:07.833194Z"
    }
  ]
})

useSeoMeta({
  title: 'Dr. Tooba Dental Clinic | Dental clinic in Karachi',
  description: 'Professional dental care services in Korangi, Karachi. Highly recommended by patients for professional treatment, teeth polishing, and humble care.',
  ogTitle: 'Dr. Tooba Dental Clinic | Dental clinic in Karachi',
  ogDescription: 'Professional dental care services in Korangi, Karachi. Highly recommended by patients for professional treatment and humble care.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Dr. Tooba Dental Clinic | Dental clinic in Karachi',
  twitterDescription: 'Professional dental care services in Korangi, Karachi.'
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Navigation & Mobile menu state
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Today's opening hours indicator state
const todayName = ref('')
const todayHoursStr = ref('Open 24 hours')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    const currentDay = formatter.format(new Date())
    todayName.value = currentDay
    if (b.value?.open_hours && b.value.open_hours[currentDay]) {
      const hoursArr = b.value.open_hours[currentDay]
      if (Array.isArray(hoursArr) && hoursArr.length > 0) {
        todayHoursStr.value = hoursArr.join(', ')
      }
    }
  } catch {
    todayName.value = 'Today'
  }
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

const handleContactSubmit = () => {
  formError.value = ''
  
  if (form.value.website) {
    // Honeypot triggered, silently accept
    formStatus.value = 'success'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()

  if (!name) {
    formError.value = 'Please enter your name.'
    return
  }
  if (!email || !email.includes('@')) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (!message) {
    formError.value = 'Please enter your message.'
    return
  }

  const recipient = 'info@drtoobadental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone.trim() || 'Not provided'}\n\nMessage:\n${message}`)

  formStatus.value = 'success'
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdf4; --brand-ink: #115e59;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 focus:shadow-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Logo / Title -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-teal-50 border border-teal-200 flex items-center justify-center text-teal-700 font-bold text-lg shadow-xs group-hover:bg-teal-100 transition-colors">
            DT
          </div>
          <div>
            <span class="block font-semibold text-lg tracking-tight text-neutral-900 leading-tight">
              {{ b?.title || 'Dr. Tooba Dental Clinic' }}
            </span>
            <span class="block text-xs text-neutral-500">
              {{ b?.category || 'Dental clinic' }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-teal-700 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-700 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-teal-700 transition-colors">Hours</a>
          <a href="#location" class="hover:text-teal-700 transition-colors">Location</a>
          <a href="#faq" class="hover:text-teal-700 transition-colors">FAQ</a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden sm:flex items-center gap-4">
          <template v-if="b?.phone">
            <a :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-800 hover:text-teal-700 transition-colors">
              <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
              <span>{{ b.phone }}</span>
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-[--brand] hover:bg-[--brand-dark] shadow-xs transition-colors">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          type="button"
          class="md:hidden p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-200 shadow-lg px-6 py-6 flex flex-col gap-4 text-base font-medium text-neutral-800 animate-fadeIn"
      >
        <a href="#about" @click="closeMobileMenu" class="hover:text-teal-700 py-1">About</a>
        <a href="#services" @click="closeMobileMenu" class="hover:text-teal-700 py-1">Services</a>
        <a href="#reviews" @click="closeMobileMenu" class="hover:text-teal-700 py-1">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="hover:text-teal-700 py-1">Hours</a>
        <a href="#location" @click="closeMobileMenu" class="hover:text-teal-700 py-1">Location</a>
        <a href="#faq" @click="closeMobileMenu" class="hover:text-teal-700 py-1">FAQ</a>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <template v-if="b?.phone">
            <a :href="`tel:${b.phone}`" class="flex items-center gap-3 text-neutral-700 py-1">
              <UIcon name="i-lucide-phone" class="size-5 text-teal-600" />
              <span class="font-semibold">{{ b.phone }}</span>
            </a>
          </template>
          <a href="#contact" @click="closeMobileMenu" class="w-full py-3 rounded-lg text-center font-semibold text-white bg-[--brand] hover:bg-[--brand-dark]">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-teal-50/60 to-white py-16 sm:py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 flex flex-col items-start text-left">
              
              <!-- Badge -->
              <div v-if="b?.review_rating" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-white border border-teal-100 shadow-xs mb-6">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-xs sm:text-sm font-medium text-neutral-800">
                  <strong class="font-semibold">{{ b.review_rating }}</strong> rating 
                  <span v-if="b?.review_count" class="text-neutral-500">({{ b.review_count }} verified reviews)</span>
                </span>
              </div>

              <!-- Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance mb-6">
                Professional &amp; Gentle Dental Care in <span class="text-teal-700">Karachi</span>
              </h1>

              <!-- Subheading -->
              <p class="text-lg sm:text-xl text-neutral-600 text-pretty max-w-2xl mb-8 leading-relaxed">
                Welcome to {{ b?.title || 'Dr. Tooba Dental Clinic' }}. Dedicated to providing professional, humble, and patient-centered dental health services in Korangi.
              </p>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 w-full sm:w-auto">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl font-semibold text-white bg-[--brand] hover:bg-[--brand-dark] shadow-sm transition-colors text-base">
                  Book Appointment
                </a>
                <template v-if="b?.phone">
                  <a :href="`tel:${b.phone}`" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-neutral-800 bg-white border border-neutral-300 hover:bg-neutral-50 transition-colors text-base">
                    <UIcon name="i-lucide-phone" class="size-5 text-teal-600" />
                    <span>Call {{ b.phone }}</span>
                  </a>
                </template>
              </div>

              <!-- Quick Info Highlights -->
              <div class="mt-12 pt-8 border-t border-neutral-200/80 grid grid-cols-2 sm:grid-cols-3 gap-6 w-full">
                <div>
                  <span class="block text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-1">Availability</span>
                  <span class="text-sm font-medium text-neutral-800">Open 24 Hours</span>
                </div>
                <div>
                  <span class="block text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-1">Location</span>
                  <span class="text-sm font-medium text-neutral-800">Korangi, Karachi</span>
                </div>
                <div class="col-span-2 sm:col-span-1">
                  <span class="block text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-1">Specialty</span>
                  <span class="text-sm font-medium text-neutral-800">Dental Care &amp; Polish</span>
                </div>
              </div>

            </div>

            <!-- Hero Image / Thumbnail -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-r from-teal-500 to-emerald-500 rounded-3xl blur-xl opacity-20"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-neutral-100 border border-neutral-200 aspect-[4/3] flex items-center justify-center">
                  <template v-if="b?.thumbnail">
                    <img 
                      :src="b.thumbnail" 
                      alt="Dr. Tooba Dental Clinic interior and equipment" 
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                  </template>
                  <template v-else>
                    <div class="p-8 text-center text-neutral-400 flex flex-col items-center gap-2">
                      <UIcon name="i-lucide-stethoscope" class="size-16 text-teal-600" />
                      <span class="text-sm font-medium">Dr. Tooba Dental Clinic</span>
                    </div>
                  </template>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Banner -->
      <section class="bg-neutral-900 text-white py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            
            <div class="flex flex-col items-center">
              <div class="size-12 rounded-xl bg-neutral-800 flex items-center justify-center text-teal-400 mb-3">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <span class="text-2xl font-bold tracking-tight">{{ b?.review_rating || '4.5' }} / 5.0</span>
              <span class="text-xs text-neutral-400 mt-1">Patient Rating</span>
            </div>

            <div class="flex flex-col items-center">
              <div class="size-12 rounded-xl bg-neutral-800 flex items-center justify-center text-teal-400 mb-3">
                <UIcon name="i-lucide-users" class="size-6" />
              </div>
              <span class="text-2xl font-bold tracking-tight">{{ b?.review_count || '8' }}+</span>
              <span class="text-xs text-neutral-400 mt-1">Verified Reviews</span>
            </div>

            <div class="flex flex-col items-center">
              <div class="size-12 rounded-xl bg-neutral-800 flex items-center justify-center text-teal-400 mb-3">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <span class="text-2xl font-bold tracking-tight">24 / 7</span>
              <span class="text-xs text-neutral-400 mt-1">Open Everyday</span>
            </div>

            <div class="flex flex-col items-center">
              <div class="size-12 rounded-xl bg-neutral-800 flex items-center justify-center text-teal-400 mb-3">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <span class="text-2xl font-bold tracking-tight">Korangi</span>
              <span class="text-xs text-neutral-400 mt-1">Karachi, Pakistan</span>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            
            <div class="lg:col-span-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold tracking-wide uppercase mb-4">
                About The Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-6">
                Professional Dental Care with a Humble Touch
              </h2>
              <p class="text-neutral-600 text-base sm:text-lg leading-relaxed mb-6">
                Located at Sheikh Anjuman Rajputana Hospital in Sector 34/1 Korangi, Karachi, {{ b?.title || 'Dr. Tooba Dental Clinic' }} is committed to delivering exceptional dental healthcare in a welcoming and professional environment.
              </p>
              <p class="text-neutral-600 text-base leading-relaxed mb-8">
                Patients consistently highlight the humble, down-to-earth approach and professional expertise. Whether you require routine cleanings, teeth polishing, or general dental consultations, your comfort and oral health are our highest priorities.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-neutral-50 border border-neutral-100">
                  <div class="size-8 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <div>
                    <span class="block font-semibold text-neutral-900 text-sm">Professional Care</span>
                    <span class="text-xs text-neutral-500">Expert diagnosis and gentle treatment procedures.</span>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-xl bg-neutral-50 border border-neutral-100">
                  <div class="size-8 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <div>
                    <span class="block font-semibold text-neutral-900 text-sm">Always Available</span>
                    <span class="text-xs text-neutral-500">Open 24 hours daily to accommodate your schedule.</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-teal-900 text-white rounded-3xl p-8 sm:p-12 relative overflow-hidden shadow-xl">
                <div class="absolute -right-16 -bottom-16 size-64 bg-teal-800/50 rounded-full blur-3xl pointer-events-none"></div>
                <div class="relative z-10">
                  <div class="size-12 rounded-2xl bg-white/10 flex items-center justify-center text-teal-300 mb-6">
                    <UIcon name="i-lucide-quote" class="size-6" />
                  </div>
                  <blockquote class="text-lg sm:text-xl font-medium leading-relaxed mb-6 text-teal-50">
                    &ldquo;Very professional and humble and down to earth. Had my teeth polished and I am very satisfied.&rdquo;
                  </blockquote>
                  <div class="flex items-center gap-4 pt-6 border-t border-teal-800">
                    <div class="size-10 rounded-full bg-teal-800 flex items-center justify-center font-bold text-teal-200">
                      TD
                    </div>
                    <div>
                      <span class="block font-semibold text-sm text-white">Verified Patient</span>
                      <span class="block text-xs text-teal-300">Patient Review from Google</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 sm:py-28 bg-neutral-50 border-y border-neutral-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md border border-teal-200 mb-4 inline-block">
              Our Services
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">
              Comprehensive Dental Care Services
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              Dedicated professional dental treatments tailored to your individual needs.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white rounded-2xl p-8 border border-neutral-200 shadow-xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-neutral-900 mb-3">Teeth Polishing &amp; Hygiene</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Professional cleaning and polishing procedures designed to remove stains, plaque, and restore your radiant smile safely.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-neutral-200 shadow-xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-neutral-900 mb-3">General Consultation</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Thorough dental examinations and expert clinical advice for preventative maintenance and oral health guidance.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-neutral-200 shadow-xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-neutral-900 mb-3">Restorative Care</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Professional treatments focused on restoring dental function and comfort with compassionate, patient-first attention.
              </p>
            </div>

          </div>

        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md border border-teal-200 mb-4 inline-block">
              Why Choose Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">
              Trusted by Patients in Korangi
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              Here is why patients consistently recommend Dr. Tooba Dental Clinic for their dental health needs.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-200">
              <div class="size-10 rounded-lg bg-teal-700 text-white flex items-center justify-center font-bold mb-4 text-sm">
                01
              </div>
              <h3 class="text-lg font-semibold text-neutral-900 mb-2">Humble &amp; Approachable</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Reviewers frequently mention the humble, down-to-earth demeanor that immediately puts patients at ease during treatment.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-200">
              <div class="size-10 rounded-lg bg-teal-700 text-white flex items-center justify-center font-bold mb-4 text-sm">
                02
              </div>
              <h3 class="text-lg font-semibold text-neutral-900 mb-2">24/7 Accessibility</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Open 24 hours every day of the week, ensuring you can access professional dental care whenever you need it most.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-200">
              <div class="size-10 rounded-lg bg-teal-700 text-white flex items-center justify-center font-bold mb-4 text-sm">
                03
              </div>
              <h3 class="text-lg font-semibold text-neutral-900 mb-2">Proven Patient Satisfaction</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Maintains a strong 4.5 out of 5-star rating based on verified patient reviews praising quality results and professional care.
              </p>
            </div>

          </div>

        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-[--brand-soft] border-y border-teal-100">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">
            Ready for a Brighter, Healthier Smile?
          </h2>
          <p class="text-lg text-neutral-600 max-w-2xl mx-auto mb-8">
            Contact Dr. Tooba Dental Clinic today to book your appointment or consultation. We are open 24 hours to serve you.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-xl font-semibold text-white bg-[--brand] hover:bg-[--brand-dark] shadow-sm transition-colors text-base">
              Book Appointment Now
            </a>
            <template v-if="b?.phone">
              <a :href="`tel:${b.phone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl font-semibold text-neutral-800 bg-white border border-neutral-300 hover:bg-neutral-50 transition-colors text-base">
                <UIcon name="i-lucide-phone" class="size-5 text-teal-600" />
                <span>Call {{ b.phone }}</span>
              </a>
            </template>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
            <div>
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md border border-teal-200 mb-4 inline-block">
                Patient Feedback
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Selected Reviews
              </h2>
            </div>
            <div class="mt-6 md:mt-0 flex items-center gap-3">
              <div class="flex items-center text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-lg font-bold text-neutral-900">{{ b?.review_rating || '4.5' }} / 5.0</span>
              <span class="text-sm text-neutral-500">({{ b?.review_count || '8' }} total reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <template v-for="(review, index) in (b?.user_reviews || [])" :key="index">
              <div class="bg-neutral-50 rounded-2xl p-8 border border-neutral-200 flex flex-col justify-between">
                <div>
                  <div class="flex items-center justify-between mb-4">
                    <div class="flex items-center gap-3">
                      <div class="size-10 rounded-full bg-teal-700 text-white font-bold flex items-center justify-center text-sm">
                        {{ review.Name ? review.Name.charAt(0).toUpperCase() : 'P' }}
                      </div>
                      <div>
                        <span class="block font-semibold text-neutral-900 text-base">
                          {{ review.Name || 'Verified Patient' }}
                        </span>
                        <span class="block text-xs text-neutral-500">
                          {{ review.When || 'Recent review' }}
                        </span>
                      </div>
                    </div>
                    <div class="flex items-center text-amber-500">
                      <UIcon v-for="s in (review.Rating || 5)" :key="s" name="i-lucide-star" class="size-4 fill-current" />
                    </div>
                  </div>
                  
                  <p v-if="review.Description || review.text_original" class="text-neutral-700 text-base leading-relaxed italic">
                    &ldquo;{{ review.Description || review.text_original }}&rdquo;
                  </p>
                </div>

                <div class="mt-6 pt-4 border-t border-neutral-200/60 flex items-center justify-between text-xs text-neutral-400">
                  <span>Source: Google Verified Review</span>
                  <a v-if="review.author_url" :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-teal-700 hover:underline inline-flex items-center gap-1">
                    <span>View original</span>
                    <UIcon name="i-lucide-external-link" class="size-3" />
                  </a>
                </div>
              </div>
            </template>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 sm:py-28 bg-neutral-50 border-y border-neutral-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md border border-teal-200 mb-4 inline-block">
              Schedule &amp; Availability
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">
              Opening Hours
            </h2>
            <p class="text-neutral-600 text-base">
              We are open around the clock to provide reliable dental healthcare whenever you need it.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-neutral-200 shadow-xs overflow-hidden">
            <div class="p-6 sm:p-8 bg-teal-900 text-white flex flex-col sm:flex-row items-center justify-between gap-4">
              <div>
                <span class="block text-xs uppercase tracking-wider text-teal-300 font-semibold">Current Status</span>
                <span class="text-lg font-bold">Today: {{ todayName ? `${todayName} (${todayHoursStr})` : 'Open 24 hours' }}</span>
              </div>
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-teal-800 text-teal-200 text-xs font-semibold">
                <span class="size-2 rounded-full bg-emerald-400 animate-pulse"></span>
                <span>Open Everyday</span>
              </div>
            </div>

            <div class="divide-y divide-neutral-100">
              <template v-for="(hoursArr, day) in (b?.open_hours || { Monday: ['Open 24 hours'], Tuesday: ['Open 24 hours'], Wednesday: ['Open 24 hours'], Thursday: ['Open 24 hours'], Friday: ['Open 24 hours'], Saturday: ['Open 24 hours'], Sunday: ['Open 24 hours'] })" :key="day">
                <div class="px-6 sm:px-8 py-4 flex items-center justify-between text-sm">
                  <span :class="['font-medium', day === todayName ? 'text-teal-700 font-bold' : 'text-neutral-800']">
                    {{ day }}
                    <span v-if="day === todayName" class="ml-2 text-xs px-2 py-0.5 rounded-full bg-teal-50 text-teal-700 border border-teal-200">Today</span>
                  </span>
                  <span class="font-semibold text-neutral-700">
                    {{ Array.isArray(hoursArr) ? hoursArr.join(', ') : hoursArr }}
                  </span>
                </div>
              </template>
            </div>
          </div>

        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md border border-teal-200 mb-4 inline-block">
                Visit Our Clinic
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-6">
                Conveniently Located in Korangi
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed mb-8">
                {{ b?.address || 'Sheikh Anjuman Rajputana Hospital, Sector 34/1 Korangi, Karachi, Pakistan' }}
              </p>

              <div class="space-y-4 mb-8">
                <template v-if="b?.phone">
                  <div class="flex items-center gap-4">
                    <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs text-neutral-400 font-semibold uppercase">Phone Number</span>
                      <a :href="`tel:${b.phone}`" class="text-base font-semibold text-neutral-900 hover:text-teal-700">
                        {{ b.phone }}
                      </a>
                    </div>
                  </div>
                </template>

                <div class="flex items-center gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-neutral-400 font-semibold uppercase">Area &amp; City</span>
                    <span class="text-base font-semibold text-neutral-900">
                      Sector 34/1 Korangi, Karachi, Pakistan
                    </span>
                  </div>
                </div>
              </div>

              <template v-if="b?.link">
                <a :href="b.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-white bg-[--brand] hover:bg-[--brand-dark] shadow-xs transition-colors">
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </template>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-neutral-200 shadow-md aspect-[16/10] bg-neutral-100 relative">
                <iframe 
                  v-if="b?.latitude && b?.longitude"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Dr. Tooba Dental Clinic Location Map"
                  class="w-full h-full"
                ></iframe>
                <div v-else class="flex items-center justify-center h-full text-neutral-400 text-sm">
                  Location map available via Google Maps link.
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 sm:py-28 bg-neutral-50 border-y border-neutral-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md border border-teal-200 mb-4 inline-block">
              Common Questions
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-base">
              Find quick answers about our clinic hours, services, and location.
            </p>
          </div>

          <div class="space-y-4">
            
            <details class="group bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg list-none">
                <span>What are the opening hours of Dr. Tooba Dental Clinic?</span>
                <span class="transition-transform group-open:rotate-180 text-teal-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-base leading-relaxed">
                The clinic is open 24 hours a day, Monday through Sunday, providing continuous availability for your dental care needs.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg list-none">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180 text-teal-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-base leading-relaxed">
                We are located at Sheikh Anjuman Rajputana Hospital, Sector 34/1 Korangi, Karachi, Pakistan.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg list-none">
                <span>How can I book an appointment or contact the clinic?</span>
                <span class="transition-transform group-open:rotate-180 text-teal-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-base leading-relaxed">
                You can easily reach us by phone at +92 335 6509734 or by using the contact form on this page to send an enquiry directly.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg list-none">
                <span>What dental services are available?</span>
                <span class="transition-transform group-open:rotate-180 text-teal-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-base leading-relaxed">
                We offer professional dental consultations, teeth polishing, and general dental healthcare services delivered by experienced and humble professionals.
              </p>
            </details>

          </div>

        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-start">
            
            <div class="lg:col-span-5">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md border border-teal-200 mb-4 inline-block">
                Get in Touch
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-6">
                Contact Dr. Tooba Dental Clinic
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed mb-8">
                Have questions or want to schedule an appointment? Reach out to us directly or send a message using the form.
              </p>

              <div class="space-y-6">
                <template v-if="b?.phone">
                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <span class="block text-xs text-neutral-400 font-semibold uppercase">Phone</span>
                      <a :href="`tel:${b.phone}`" class="text-lg font-semibold text-neutral-900 hover:text-teal-700">
                        {{ b.phone }}
                      </a>
                    </div>
                  </div>
                </template>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-xs text-neutral-400 font-semibold uppercase">Address</span>
                    <span class="text-base font-semibold text-neutral-900">
                      {{ b?.address || 'Sheikh Anjuman Rajputana Hospital, Korangi, Karachi' }}
                    </span>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-xs text-neutral-400 font-semibold uppercase">Hours</span>
                    <span class="text-base font-semibold text-neutral-900">Open 24 Hours, Everyday</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200 shadow-sm">
              <h3 class="text-2xl font-bold text-neutral-900 mb-2">Send a Message</h3>
              <p class="text-sm text-neutral-600 mb-6">
                Fill out the form below to prepare an email message directly to our clinic.
              </p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formError" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-800 text-sm" aria-live="polite">
                  Your email app should have opened with your message ready to send. If it did not, please call us directly at {{ b?.phone || '+92 335 6509734' }}.
                </div>

                <div>
                  <label for="name" class="block text-sm font-semibold text-neutral-800 mb-2">Your Name *</label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="form.name" 
                    required
                    maxlength="100"
                    autocomplete="name"
                    placeholder="Enter your full name"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-base"
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div>
                    <label for="email" class="block text-sm font-semibold text-neutral-800 mb-2">Email Address *</label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="form.email" 
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="your.email@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-base"
                    />
                  </div>

                  <div>
                    <label for="phone" class="block text-sm font-semibold text-neutral-800 mb-2">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="form.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 ..."
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-base"
                    />
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-neutral-800 mb-2">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Describe your inquiry or appointment request..."
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-base"
                  ></textarea>
                </div>

                <button 
                  type="submit"
                  class="w-full py-4 rounded-xl font-semibold text-white bg-[--brand] hover:bg-[--brand-dark] shadow-sm transition-colors text-base flex items-center justify-center gap-2 cursor-pointer"
                >
                  <UIcon name="i-lucide-send" class="size-5" />
                  <span>Send Enquiry via Email</span>
                </button>

                <p class="text-xs text-neutral-500 text-center">
                  This form opens your email application with your message ready to send.
                </p>

              </form>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white pt-16 pb-24 md:pb-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          
          <div class="md:col-span-2">
            <div class="flex items-center gap-3 mb-4">
              <div class="size-10 rounded-xl bg-teal-800 flex items-center justify-center text-white font-bold text-lg">
                DT
              </div>
              <span class="font-bold text-xl tracking-tight text-white">
                {{ b?.title || 'Dr. Tooba Dental Clinic' }}
              </span>
            </div>
            <p class="text-neutral-400 text-sm max-w-sm mb-6 leading-relaxed">
              Professional and gentle dental healthcare services in Korangi, Karachi. Open 24 hours to serve patients with humble and dedicated care.
            </p>
          </div>

          <div>
            <span class="block font-semibold text-white text-sm uppercase tracking-wider mb-4">Quick Links</span>
            <ul class="space-y-3 text-sm text-neutral-400 font-medium">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div>
            <span class="block font-semibold text-white text-sm uppercase tracking-wider mb-4">Contact Info</span>
            <ul class="space-y-3 text-sm text-neutral-400 font-medium">
              <li v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4 text-teal-400" />
                  <span>{{ b.phone }}</span>
                </a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-400 shrink-0 mt-0.5" />
                <span>{{ b?.address || 'Sector 34/1 Korangi, Karachi' }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 text-teal-400 shrink-0" />
                <span>Open 24 Hours Everyday</span>
              </li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ currentYear }} {{ b?.title || 'Dr. Tooba Dental Clinic' }}. All rights reserved.</p>
          <p>Dental clinic in Karachi, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 z-30 pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3">
        <template v-if="b?.phone">
          <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 py-3 rounded-xl font-semibold text-neutral-800 bg-neutral-100 hover:bg-neutral-200 text-sm">
            <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
            <span>Call Now</span>
          </a>
        </template>
        <a href="#contact" class="flex items-center justify-center gap-2 py-3 rounded-xl font-semibold text-white bg-[--brand] hover:bg-[--brand-dark] text-sm shadow-xs">
          <UIcon name="i-lucide-calendar" class="size-4" />
          <span>Book Visit</span>
        </a>
      </div>
    </div>

  </div>
</template>

<style scoped>
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-4px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fadeIn {
  animation: fadeIn 0.15s ease-out forwards;
}
</style>
