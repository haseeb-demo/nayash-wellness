<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback data embedded verbatim from prompt
const staticData = {
  "longitude": 67.0645406,
  "input_id": "8656dd96-a306-404d-8d8d-890c8711178d",
  "link": "https://www.google.com/maps/place/Nayash+Wellness/data=!4m7!3m6!1s0x3eb33df4f3d643eb:0xe7771300c19c323d!8m2!3d24.791184!4d67.0645406!16s%2Fg%2F11wfx5hspn!19sChIJ60PW8_Q9sz4RPTKcwQATd-c?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "16678820638959088189",
  "title": "Nayash Wellness",
  "categories": [
    "Dentist"
  ],
  "category": "Dentist",
  "address": "50-c, Nayash Wellness, Azam Building, Lane 13, Bukhari Commercial Area Phase 6 Defence Housing Authority, Karachi, 75500, Pakistan",
  "open_hours": {
    "Friday": [
      "11 AM–7 PM"
    ],
    "Monday": [
      "11 AM–7 PM"
    ],
    "Saturday": [
      "11 AM–7 PM"
    ],
    "Sunday": [
      "Closed"
    ],
    "Thursday": [
      "11 AM–7 PM"
    ],
    "Tuesday": [
      "11 AM–7 PM"
    ],
    "Wednesday": [
      "11 AM–7 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 300 8292498",
  "plus_code": "Q3R7+FR Defence Housing Authority, Karachi, Pakistan",
  "review_count": 6,
  "review_rating": 5,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 6
  },
  "latitude": 24.791183999999998,
  "longtitude": 67.0645406,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLfhsYg2dGwO_MmRoJOqs6Pt_aNVBtY436J1tgiMQOfN4fxwh3OdoZSksaF3Gq52F-KKEVMK1-VkIxlAKbhy3I4JS66jMI2ZcDDavBa8b84bfvEZZRPjZm4YWTDVI1Zse5pFKaox=w720-h240-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33df4f3d643eb:0xe7771300c19c323d",
  "street_view_url": "",
  "place_id": "ChIJ60PW8_Q9sz4RPTKcwQATd-c",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "101496056481332956370",
    "name": "Nayash Wellness (Owner)",
    "link": "https://www.google.com/maps/contrib/101496056481332956370"
  },
  "complete_address": {
    "borough": "Bukhari Commercial Area Phase 6 Defence Housing Authority",
    "street": "50-c, Azam Building, Lane 13",
    "city": "Karachi",
    "postal_code": "75500",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Rameen Asad",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLvBecl7Ej7CJGYk-Qky6IWyjk0qRtHwPLLk2YBEpKWhCARng=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Had an absolutely amazing experience here for my teeth scaling! The service was incredible, and the entire procedure was completely painless. Dr hiba doctor is so professional, welcoming, and genuinely cares about her patients. Highly recommend this clinic to everyone i'll definitely be coming back!\"",
      "Images": null,
      "When": "6 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2poNVVsQnhjRTlJUzNKM1dtZFhlR281WTFacloxRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/111524762691711627867/reviews?hl=en-US",
      "posted_at_unix_micros": 1780670198778450,
      "updated_at_unix_micros": 1780670198778450,
      "language": "en",
      "translated_lang": "",
      "text_original": "Had an absolutely amazing experience here for my teeth scaling! The service was incredible, and the entire procedure was completely painless. Dr hiba doctor is so professional, welcoming, and genuinely cares about her patients. Highly recommend this clinic to everyone i'll definitely be coming back!\"",
      "text_translated": "",
      "reply_text_original": "Thank you for your dedicated support to Nayash Wellness. ",
      "reply_language": "en",
      "reply_posted_at_unix_micros": 1780745771000000,
      "reply_updated_at_unix_micros": 1780745771000000,
      "published_at": "2026-06-05T14:36:38.77845Z"
    },
    {
      "Name": "Umer Khan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKZd7KSpz6nKsjs8Aov6jT9GLJUuwYZy7gNi8gA5sJcGDEztQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I had a really good experience at Nayash wellness.The environment was clean and well-maintained, and the staff were polite and professional. The dentist, Dr Hiba explained everything clearly before starting the treatment. I would definitely recommend it for routine dental check-ups and treatments.",
      "Images": null,
      "When": "5 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xWbk0ySlhXVUpIVWpGeFgydGhPVUl6VjFOeGFWRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/116081224046752012603/reviews?hl=en-US",
      "posted_at_unix_micros": 1780939659184213,
      "updated_at_unix_micros": 1780939659184213,
      "language": "en",
      "translated_lang": "",
      "text_original": "I had a really good experience at Nayash wellness.The environment was clean and well-maintained, and the staff were polite and professional. The dentist, Dr Hiba explained everything clearly before starting the treatment. I would definitely recommend it for routine dental check-ups and treatments.",
      "text_translated": "",
      "published_at": "2026-06-08T17:27:39.184213Z"
    },
    {
      "Name": "Zainab Hayat",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVu-QGQQJLTfbqViKXJs42RRBTgVftn9L3TmwAmNe82hzc2Pzk=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I got a tooth gem from Nayash Wellness. Loved the professionalism and vibe/ambiance of the place. Would highly recommend.",
      "Images": null,
      "When": "3 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25oVlYybGxSVXhSUW5GZldtOVdkbGR2VjAwNGRXYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/106436011441125861679/reviews?hl=en-US",
      "posted_at_unix_micros": 1787056357407024,
      "updated_at_unix_micros": 1787056357407024,
      "language": "en",
      "translated_lang": "",
      "text_original": "I got a tooth gem from Nayash Wellness.Loved the professionalism and vibe/ambiance of the place. Would highly recommend.",
      "text_translated": "",
      "published_at": "2026-08-18T12:32:37.407024Z"
    },
    {
      "Name": "Farah Durrani",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVHY5Vj3IdMPKnUWwAtftbmdUf_BaYLKkydk544bzxYfMLCBx5ItA=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "Excellent service upon arrival and seamless experience throughout deep cleaning, addressed my cavity upfront and gave all ways to keep teeth in tip top condition, highly recommend Dr, Imtiaz for any type of service needing done!",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25hVVdrWXdTRVUzU25Od1FtWkxkek5QWDNGWWVWRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/107775060176136523357/reviews?hl=en-US",
      "posted_at_unix_micros": 1750666607537574,
      "updated_at_unix_micros": 1750666607537574,
      "language": "en",
      "translated_lang": "",
      "text_original": "Excellent service upon arrival and seamless experience throughout deep cleaning, addressed my cavity upfront and gave all ways to keep teeth in tip top condition, highly recommend Dr, Imtiaz for any type of service needing done!",
      "text_translated": "",
      "reply_text_original": "Thank you for your dedicated support to Nayash Wellness. ",
      "reply_language": "en",
      "reply_posted_at_unix_micros": 1780745750000000,
      "reply_updated_at_unix_micros": 1780745750000000,
      "published_at": "2025-06-23T08:16:47.537574Z"
    },
    {
      "Name": "tayyaba khan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIwP59JxU8E2fpyxEBSqaNdNJIo8_1tund-MYnHKtNTIUejJA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Had the best hydrafacial ..excellent aesthetic, weight management and dental services.\nHighly recommend.",
      "Images": null,
      "When": "7 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25JNU9FNUtiM1o2WDBzMGVFSmtSbHBzWTJNemVIYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/109377989114436196721/reviews?hl=en-US",
      "posted_at_unix_micros": 1776429352577812,
      "updated_at_unix_micros": 1776429352577812,
      "language": "en",
      "translated_lang": "",
      "text_original": "Had the best hydrafacial ..excellent aesthetic, weight management and dental services.\nHighly recommend.",
      "text_translated": "",
      "published_at": "2026-04-17T12:35:52.577812Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => live.value || staticData)

// SEO Meta
const businessTitle = computed(() => b.value?.title || 'Nayash Wellness')
const businessCategory = computed(() => b.value?.category || 'Dentist')
const businessCity = computed(() => b.value?.complete_address?.city || 'Karachi')
const seoTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`)
const seoDescription = computed(() => b.value?.description || `${businessTitle.value} provides expert dental and wellness care in ${businessCity.value}. Professional treatments, painless procedures, and patient-first care.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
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
  defineLocalBusiness({
    name: businessTitle.value,
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address || '',
      addressLocality: b.value?.complete_address?.city || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    priceRange: b.value?.price_range || '$$',
    openingHoursSpecification: b.value?.open_hours ? Object.entries(b.value.open_hours).map(([day, hours]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[0] || '09:00' : undefined,
      closes: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[1] || '17:00' : undefined
    })).filter(h => h.opens) : undefined
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)

// Today's hours logic
const todayName = ref('')
const todayHoursDisplay = ref('')
onMounted(() => {
  if (b.value?.open_hours) {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const currentDay = days[new Date().getDay()]
    todayName.value = currentDay
    const hoursArr = b.value.open_hours[currentDay]
    if (Array.isArray(hoursArr) && hoursArr.length > 0) {
      todayHoursDisplay.value = hoursArr[0]
    }
  }
})

// Contact Form State & Validation
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  formErrorMsg.value = ''
  
  if (form.value.website.trim() !== '') {
    // Honeypot triggered, fail silently with fake success
    formStatus.value = 'success'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()
  const phone = form.value.phone.trim()

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid name (up to 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid email address.'
    return
  }

  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a message (up to 2000 characters).'
    return
  }

  if (phone && phone.length > 30) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Phone number is too long (maximum 30 characters).'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto
  const recipient = (b.value?.emails && b.value.emails[0]) ? b.value.emails[0] : ''
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoLink = recipient 
    ? `mailto:${recipient}?subject=${subject}&body=${body}`
    : `mailto:?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Unable to open email client automatically. Please contact us directly via phone or email.'
  }
}

// Reviews list computation
const reviewsList = computed(() => {
  if (!b.value?.user_reviews) return []
  return Array.isArray(b.value.user_reviews) ? b.value.user_reviews.filter(r => r && (r.Description || r.text_original)) : []
})

// FAQs computation based on actual data
const faqs = computed(() => {
  const list = []
  if (b.value?.address) {
    list.push({
      q: 'Where is the clinic located?',
      a: `We are located at ${b.value.address}.`
    })
  }
  if (b.value?.phone) {
    list.push({
      q: 'How can I schedule an appointment or contact you?',
      a: `You can easily reach us by phone at ${b.value.phone} or by filling out our online contact form.`
    })
  }
  if (b.value?.open_hours) {
    list.push({
      q: 'What are your operating hours?',
      a: 'We are open from Monday through Saturday (11 AM – 7 PM) and closed on Sundays.'
    })
  }
  list.push({
    q: 'What services do you offer?',
    a: 'We offer professional dental care including teeth scaling, deep cleanings, cavity treatments, as well as select wellness and aesthetic services like hydrafacials and tooth gems.'
  })
  list.push({
    q: 'Are walk-ins welcome or should I book in advance?',
    a: 'We recommend calling ahead at ' + (b.value?.phone || 'our listed number') + ' to book your visit and ensure prompt, dedicated attention.'
  })
  return list
})

// Clean address string helper
const displayAddress = computed(() => b.value?.address || 'Defence Housing Authority, Karachi')
const cleanPhone = computed(() => b.value?.phone || '')
const cleanRating = computed(() => b.value?.review_rating || 5)
const cleanReviewCount = computed(() => b.value?.review_count || 0)
const mapsEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon) {
    return `https://www.google.com/maps/embed/v1/place?key=&q=${lat},${lon}`
  }
  const addr = encodeURIComponent(b.value?.address || 'Nayash Wellness Karachi')
  return `https://maps.google.com/maps?q=${addr}&output=embed`
})
const googleMapsLink = computed(() => b.value?.link || 'https://maps.google.com')
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-800 font-sans antialiased selection:bg-teal-100 selection:text-teal-900">
    <!-- Skip to content link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 focus:shadow-md"
    >
      Skip to content
    </a>

    <!-- Sticky Navigation Bar -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Title -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-teal-800 text-white flex items-center justify-center font-bold text-lg shadow-sm group-hover:bg-teal-900 transition-colors">
            {{ businessTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-bold text-slate-900 text-lg sm:text-xl tracking-tight block leading-tight">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 font-medium uppercase tracking-wider block">
              {{ businessCategory }} Clinic
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-teal-800 transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-teal-800 transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-teal-800 transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-teal-800 transition-colors">Location</a>
          <a href="#faq" class="text-sm font-medium text-slate-600 hover:text-teal-800 transition-colors">FAQ</a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden md:flex items-center gap-4">
          <a 
            v-if="cleanPhone"
            :href="`tel:${cleanPhone}`" 
            class="text-sm font-semibold text-slate-700 hover:text-teal-800 flex items-center gap-2"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
            <span>{{ cleanPhone }}</span>
          </a>
          <a 
            href="#contact" 
            class="inline-flex items-center justify-center px-5 py-2.5 rounded-xl bg-teal-800 hover:bg-teal-900 text-white text-sm font-medium shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-700 focus:ring-offset-2"
          >
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-700"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <span class="sr-only">Open main menu</span>
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-800"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a 
          href="#services" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-800"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-800"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a 
          href="#location" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-800"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a 
          href="#faq" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-800"
          @click="mobileMenuOpen = false"
        >
          FAQ
        </a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <a 
            v-if="cleanPhone"
            :href="`tel:${cleanPhone}`" 
            class="flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 text-slate-800 font-medium"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
            <span>{{ cleanPhone }}</span>
          </a>
          <a 
            href="#contact" 
            class="flex items-center justify-center py-3 rounded-xl bg-teal-800 text-white font-medium shadow-sm"
            @click="mobileMenuOpen = false"
          >
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-20 md:pb-28 overflow-hidden bg-gradient-to-b from-teal-50/60 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <!-- Badge -->
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-teal-100/80 text-teal-900 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4 text-teal-800" />
                <span>Professional {{ businessCategory }} Care in {{ businessCity }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.15]">
                Your smile and wellness, <span class="text-teal-800">expertly cared for.</span>
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Welcome to {{ businessTitle }}. Located in the heart of {{ businessCity }}, we provide professional dental and aesthetic wellness treatments in a welcoming, clean, and modern environment.
              </p>

              <!-- Rating badge pill -->
              <div v-if="cleanReviewCount > 0" class="flex flex-wrap items-center justify-center lg:justify-start gap-3 pt-1">
                <div class="flex items-center gap-1 bg-amber-50 border border-amber-200/60 px-3 py-1.5 rounded-xl shadow-2xs">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-sm font-bold text-slate-800 ml-1">{{ cleanRating.toFixed(1) }}</span>
                  <span class="text-xs text-slate-500 font-medium">({{ cleanReviewCount }} verified Google reviews)</span>
                </div>
              </div>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-xl bg-teal-800 hover:bg-teal-900 text-white font-semibold shadow-md hover:shadow-lg transition-all text-base focus:outline-hidden focus:ring-2 focus:ring-teal-700 focus:ring-offset-2"
                >
                  <span>Book Your Visit</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5 ml-2" />
                </a>
                <a 
                  v-if="cleanPhone"
                  :href="`tel:${cleanPhone}`" 
                  class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-xl bg-white hover:bg-slate-50 text-slate-800 font-semibold border border-slate-200 shadow-2xs transition-all text-base"
                >
                  <UIcon name="i-lucide-phone" class="size-5 mr-2 text-teal-800" />
                  <span>Call {{ cleanPhone }}</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-teal-200/40 rounded-3xl blur-xl -z-10"></div>
                <div class="rounded-2xl overflow-hidden shadow-2xl border border-slate-200/80 bg-white aspect-4/3 relative">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    :alt="businessTitle"
                    class="w-full h-full object-cover"
                    fetchpriority="high"
                    loading="eager"
                    referrerpolicy="no-referrer"
                    @error="$event.target.style.display = 'none'"
                  />
                  <div v-else class="w-full h-full bg-gradient-to-br from-teal-800 to-teal-950 flex flex-col items-center justify-center text-white p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-teal-300 mb-4" />
                    <h3 class="text-xl font-bold">{{ businessTitle }}</h3>
                    <p class="text-sm text-teal-100 mt-2">{{ businessCategory }} & Wellness Clinic</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-y border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="inline-flex p-2 rounded-lg bg-teal-50 text-teal-800 mb-1">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400">Location</h3>
              <p class="text-sm font-semibold text-slate-800 truncate px-2">{{ businessCity }}</p>
            </div>
            <div class="space-y-1">
              <div class="inline-flex p-2 rounded-lg bg-teal-50 text-teal-800 mb-1">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400">Today's Hours</h3>
              <p class="text-sm font-semibold text-slate-800">{{ todayHoursDisplay || '11 AM – 7 PM' }}</p>
            </div>
            <div class="space-y-1">
              <div class="inline-flex p-2 rounded-lg bg-teal-50 text-teal-800 mb-1">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400">Patient Rating</h3>
              <p class="text-sm font-semibold text-slate-800">5.0 / 5.0 ({{ cleanReviewCount }} reviews)</p>
            </div>
            <div class="space-y-1">
              <div class="inline-flex p-2 rounded-lg bg-teal-50 text-teal-800 mb-1">
                <UIcon name="i-lucide-check-circle" class="size-5" />
              </div>
              <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400">Service Type</h3>
              <p class="text-sm font-semibold text-slate-800">{{ businessCategory }} & Wellness</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                <span>About the Clinic</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight text-balance">
                Dedicated to professional care, precision, and patient comfort.
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                At {{ businessTitle }}, we believe that visiting the clinic should be a comfortable, reassuring experience. Located in {{ businessCity }}, our practice is dedicated to delivering meticulous dental care and contemporary wellness treatments tailored to your personal needs.
              </p>
              <p class="text-slate-600 text-base leading-relaxed">
                Patients consistently highlight our clean, modern environment, polite and professional staff, and clear explanations before any procedure begins. Whether you require routine dental check-ups, deep cleanings, or aesthetic enhancements, we are here to ensure your visit is seamless and painless.
              </p>

              <div class="pt-2 grid grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <div class="size-8 rounded-lg bg-teal-50 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Painless Procedures</h3>
                    <p class="text-xs text-slate-500">Gentle and attentive care</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-8 rounded-lg bg-teal-50 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Modern Standards</h3>
                    <p class="text-xs text-slate-500">Clean, well-maintained facility</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-gradient-to-br from-teal-900 to-slate-900 rounded-3xl p-8 sm:p-10 text-white shadow-xl relative overflow-hidden">
                <div class="absolute -right-10 -bottom-10 w-60 h-60 bg-teal-800/30 rounded-full blur-3xl pointer-events-none"></div>
                <h3 class="text-2xl font-bold mb-4">Why Patients Recommend Us</h3>
                <blockquote class="text-teal-100 italic mb-6 text-base leading-relaxed">
                  "The environment was clean and well-maintained, and the staff were polite and professional. The dentist explained everything clearly before starting the treatment."
                </blockquote>
                <div class="flex items-center gap-4 pt-4 border-t border-teal-800/60">
                  <div class="size-10 rounded-full bg-teal-800 flex items-center justify-center font-bold text-white text-sm">
                    UK
                  </div>
                  <div>
                    <div class="font-semibold text-sm">Umer Khan</div>
                    <div class="text-xs text-teal-200">Verified Patient Review</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-20 md:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              <span>Our Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Professional Treatments Tailored For You
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Explore our core dental and wellness offerings delivered with precision and care.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200/80 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Dental Scaling & Cleaning</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Comprehensive and completely painless teeth scaling and deep cleaning procedures designed to maintain optimal oral hygiene and tooth health.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center text-sm font-semibold text-teal-800">
                <span>Professional care</span>
              </div>
            </div>

            <!-- Service 2 -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200/80 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Cavity & General Treatments</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Upfront evaluation and treatment of cavities along with expert guidance on keeping your teeth in tip-top condition for the long term.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center text-sm font-semibold text-teal-800">
                <span>Expert diagnosis</span>
              </div>
            </div>

            <!-- Service 3 -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200/80 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Aesthetic & Wellness Care</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Specialized aesthetic services including tooth gems, hydrafacials, and weight management consultations to enhance your natural confidence.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center text-sm font-semibold text-teal-800">
                <span>Advanced aesthetics</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              <span>Why Choose Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              What Our Patients Say About Our Standards
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Every point below is reflected directly in real patient feedback.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/60 space-y-3">
              <div class="size-10 rounded-xl bg-teal-800 text-white flex items-center justify-center font-bold">1</div>
              <h3 class="font-bold text-slate-900 text-lg">Painless & Gentle Experience</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Patients frequently mention that procedures like teeth scaling are completely painless and performed with exceptional care.
              </p>
            </div>
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/60 space-y-3">
              <div class="size-10 rounded-xl bg-teal-800 text-white flex items-center justify-center font-bold">2</div>
              <h3 class="font-bold text-slate-900 text-lg">Clear & Transparent Communication</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Reviewers highlight that our dentists explain every step clearly before beginning treatment, ensuring complete peace of mind.
              </p>
            </div>
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/60 space-y-3">
              <div class="size-10 rounded-xl bg-teal-800 text-white flex items-center justify-center font-bold">3</div>
              <h3 class="font-bold text-slate-900 text-lg">Spotless Ambiance</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Enjoy a clean, well-maintained, and welcoming environment from the moment you arrive at our clinic.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-teal-900 text-white relative overflow-hidden">
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#ffffff_1px,transparent_1px)] [background-size:16px_16px]"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-balance">
            Ready for a healthier, more confident smile?
          </h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-base sm:text-lg">
            Schedule your routine check-up or dental consultation with us in {{ businessCity }} today.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-4">
            <a 
              href="#contact" 
              class="px-8 py-4 rounded-xl bg-white text-teal-900 font-semibold hover:bg-teal-50 shadow-md transition-all text-base"
            >
              Book Appointment Now
            </a>
            <a 
              v-if="cleanPhone"
              :href="`tel:${cleanPhone}`" 
              class="px-8 py-4 rounded-xl bg-teal-800 hover:bg-teal-700 text-white font-semibold border border-teal-700 transition-all text-base flex items-center gap-2"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ cleanPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              <span>Patient Testimonials</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Selected Reviews
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Read authentic feedback from patients who have visited {{ businessTitle }}.
            </p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in reviewsList.slice(0, 6)" 
              :key="rev.review_id || idx"
              class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200/80 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-xs text-slate-400 font-medium">{{ rev.When || 'Recently' }}</span>
                </div>
                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.text_original || rev.Description }}"
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center gap-3">
                <div class="size-10 rounded-full bg-teal-100 text-teal-900 flex items-center justify-center font-bold text-sm shrink-0 overflow-hidden">
                  <img 
                    v-if="rev.ProfilePicture" 
                    :src="rev.ProfilePicture" 
                    :alt="rev.Name"
                    class="w-full h-full object-cover"
                    referrerpolicy="no-referrer"
                    @error="$event.target.style.display = 'none'"
                  />
                  <span v-else>{{ rev.Name ? rev.Name.charAt(0) : 'P' }}</span>
                </div>
                <div>
                  <div class="font-semibold text-slate-900 text-sm">{{ rev.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-slate-500">Google Verified Review</div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-slate-500 py-12">
            No reviews available at this time.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section class="py-20 md:py-28 bg-white border-t border-slate-200">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                <span>Schedule</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Opening Hours
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                We are open six days a week to accommodate your routine check-ups, cleanings, and wellness treatments.
              </p>
              <div class="p-4 rounded-xl bg-teal-50 border border-teal-100 text-teal-900 text-sm font-medium flex items-center gap-3">
                <UIcon name="i-lucide-info" class="size-5 text-teal-700 shrink-0" />
                <span>Please call ahead to confirm your time slot before visiting.</span>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl border border-slate-200/80 p-6 sm:p-8 shadow-xs">
                <div v-if="b?.open_hours" class="divide-y divide-slate-200">
                  <div 
                    v-for="(hours, day) in b.open_hours" 
                    :key="day"
                    class="py-3.5 flex items-center justify-between text-sm"
                    :class="{ 'font-bold text-teal-900 bg-teal-50/50 px-3 rounded-lg': todayName === day }"
                  >
                    <span class="text-slate-700">{{ day }}</span>
                    <span class="font-medium" :class="Array.isArray(hours) && hours[0] === 'Closed' ? 'text-rose-600' : 'text-slate-900'">
                      {{ Array.isArray(hours) ? hours.join(', ') : hours }}
                    </span>
                  </div>
                </div>
                <div v-else class="text-slate-500 text-sm py-4">
                  Hours information currently unavailable.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              <span>Find Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Clinic Location & Directions
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Visit our facility conveniently located in {{ businessCity }}.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Clinic Address</h3>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-teal-800 shrink-0 mt-1" />
                  <p class="text-slate-700 text-sm leading-relaxed">{{ displayAddress }}</p>
                </div>
                <div v-if="cleanPhone" class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-teal-800 shrink-0" />
                  <a :href="`tel:${cleanPhone}`" class="text-slate-700 hover:text-teal-800 text-sm font-medium">{{ cleanPhone }}</a>
                </div>
              </div>

              <div class="pt-6 border-t border-slate-100">
                <a 
                  :href="googleMapsLink" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center px-6 py-3 rounded-xl bg-teal-800 hover:bg-teal-900 text-white font-semibold text-sm shadow-sm transition-all"
                >
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4 ml-2" />
                </a>
              </div>
            </div>

            <!-- Map Iframe Container -->
            <div class="lg:col-span-7 h-96 lg:h-auto rounded-2xl overflow-hidden border border-slate-200/80 shadow-xs bg-white">
              <iframe 
                :src="mapsEmbedUrl"
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
                class="w-full h-full min-h-[350px]"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              <span>FAQ</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Got questions about our services or visiting the clinic? Find answers below.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqs" 
              :key="idx"
              class="group bg-slate-50 border border-slate-200/80 rounded-2xl p-6 open:bg-white open:shadow-xs transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base select-none">
                <span>{{ faq.q }}</span>
                <span class="ml-4 transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              <span>Get in Touch</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Contact & Bookings
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Reach out to us directly or send an enquiry using our form.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-8">
              <div>
                <h3 class="text-xl font-bold text-slate-900 mb-2">Direct Contact</h3>
                <p class="text-slate-600 text-sm">We are ready to assist you with your dental and wellness inquiries.</p>
              </div>

              <div class="space-y-6">
                <div v-if="cleanPhone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h4 class="text-xs font-semibold uppercase tracking-wider text-slate-400">Phone</h4>
                    <a :href="`tel:${cleanPhone}`" class="text-slate-800 font-semibold hover:text-teal-800 text-base">{{ cleanPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h4 class="text-xs font-semibold uppercase tracking-wider text-slate-400">Location</h4>
                    <p class="text-slate-800 font-semibold text-sm">{{ displayAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h4 class="text-xs font-semibold uppercase tracking-wider text-slate-400">Hours</h4>
                    <p class="text-slate-800 font-semibold text-sm">Mon - Sat: 11 AM – 7 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-slate-200/80 shadow-xs">
              <h3 class="text-xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-600 text-sm mb-6">Fill out the form below to prepare an email message for our team.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-slate-700">Full Name <span class="text-rose-600">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="form.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Your name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-teal-700 focus:outline-hidden text-slate-800 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-slate-700">Email Address <span class="text-rose-600">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="form.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="you@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-teal-700 focus:outline-hidden text-slate-800 text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="form.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-teal-700 focus:outline-hidden text-slate-800 text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-slate-700">Message <span class="text-rose-600">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    maxlength="2000"
                    rows="4"
                    placeholder="Tell us about your appointment request or questions..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-teal-700 focus:outline-hidden text-slate-800 text-sm resize-y"
                  ></textarea>
                </div>

                <!-- Feedback & Errors -->
                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-rose-50 border border-rose-200 text-rose-800 text-sm" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-900 text-sm" aria-live="polite">
                  Your email app should have opened with your message ready. If it did not, please call us directly at {{ cleanPhone }}.
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full py-4 px-6 rounded-xl bg-teal-800 hover:bg-teal-900 text-white font-semibold text-sm shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-700 focus:ring-offset-2 min-h-[44px]"
                  >
                    Send Enquiry via Email App
                  </button>
                  <p class="text-xs text-slate-500 text-center mt-3">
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
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-slate-800">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-lg bg-teal-800 text-white flex items-center justify-center font-bold text-sm">
                {{ businessTitle.charAt(0) }}
              </div>
              <span class="font-bold text-white text-lg tracking-tight">
                {{ businessTitle }}
              </span>
            </div>
            <p class="text-sm text-slate-400 max-w-md leading-relaxed">
              Professional dental care and aesthetic wellness in {{ businessCity }}. Dedicated to painless procedures, modern hygiene standards, and patient-first care.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="cleanPhone">
                <a :href="`tel:${cleanPhone}`" class="hover:text-white transition-colors">{{ cleanPhone }}</a>
              </li>
              <li class="text-slate-400 text-xs leading-relaxed">
                {{ displayAddress }}
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a :href="googleMapsLink" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps Profile</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        v-if="cleanPhone"
        :href="`tel:${cleanPhone}`"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold text-sm transition-all min-h-[44px]"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-teal-800" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-teal-800 hover:bg-teal-900 text-white font-semibold text-sm shadow-sm transition-all min-h-[44px]"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
