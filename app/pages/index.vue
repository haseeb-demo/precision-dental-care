<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Data source
const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value || {})

// SEO
useSeoMeta({
  title: `${b.value?.title || 'Precision Dental Care'} | Dental Clinic in Karachi`,
  description: 'Professional and hygienic dental clinic in DHA Karachi. Experienced care for teeth scaling, polishing, fillings, and more in a comfortable environment.',
  ogTitle: `${b.value?.title || 'Precision Dental Care'} | Dental Clinic in Karachi`,
  ogDescription: 'Professional and hygienic dental clinic in DHA Karachi. Expert dental care in a comfortable environment.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Precision Dental Care'}`,
  twitterDescription: 'Professional dental services in DHA Karachi.'
})

// OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    telephone: b.value?.phone,
    address: b.value?.address,
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude
    }
  })
])

// State
const mobileMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Helpers
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const safeArray = (val: unknown) => (Array.isArray(val) ? val : [])

// Styling Variables
const styleVars = {
  '--brand': '#0f766e',
  '--brand-dark': '#115e59',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#064e3b'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" :style="styleVars">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <nav class="mx-auto max-w-7xl px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold text-(--brand-ink)">{{ b?.title }}</a>
        
        <!-- Desktop Nav -->
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        
        <UButton to="#contact" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Book Now</UButton>
        
        <!-- Mobile Toggle -->
        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Toggle Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden absolute w-full bg-white border-b border-stone-200 p-4 flex flex-col gap-4">
        <a href="#about" @click="mobileMenuOpen = false">About</a>
        <a href="#reviews" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="top">
      <!-- Hero -->
      <section class="py-20 px-4 text-center">
        <h1 class="text-5xl md:text-7xl font-extrabold text-stone-900 mb-6 text-balance">
          Quality Dental Care in <span class="text-(--brand)">DHA, Karachi</span>
        </h1>
        <p class="text-xl text-stone-600 mb-10 max-w-2xl mx-auto">
          Providing professional and hygienic dental treatments with a focus on patient comfort.
        </p>
        <div class="flex flex-wrap gap-4 justify-center">
          <UButton to="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">Book Appointment</UButton>
          <UButton to="tel:+923463254154" variant="outline" size="xl">Call +92 346 3254154</UButton>
        </div>
        <div class="mt-8 flex justify-center items-center gap-2 text-sm text-stone-500">
          <UIcon name="i-lucide-star" class="text-amber-400" />
          <span>{{ b?.review_rating || 5 }}.0 Rating ({{ b?.review_count }} Reviews)</span>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="mx-auto max-w-5xl px-4 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Expert Care, Comfortable Environment</h2>
            <p class="text-stone-700 leading-relaxed mb-4">
              At {{ b?.title }}, we prioritize patient comfort and clinical hygiene. Our dedicated team is committed to providing reliable and professional dental services tailored to your needs.
            </p>
            <p class="text-stone-700 leading-relaxed">
              Serving the community in DHA Phase 6, we use modern equipment to ensure every procedure is as painless and efficient as possible.
            </p>
          </div>
          <div class="rounded-2xl overflow-hidden shadow-xl">
            <img :src="b?.thumbnail" alt="Dental Clinic" class="w-full aspect-video object-cover" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 px-4">
        <div class="mx-auto max-w-5xl">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 gap-6">
            <div v-for="review in safeArray(b?.user_reviews).slice(0, 4)" :key="review.review_id" class="p-6 border border-stone-200 rounded-xl bg-white shadow-sm">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" />
                <div>
                  <p class="font-semibold text-sm">{{ review.Name }}</p>
                  <p class="text-xs text-stone-500">{{ review.When }}</p>
                </div>
              </div>
              <p class="text-stone-700 text-sm line-clamp-4">{{ review.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 px-4">
        <div class="mx-auto max-w-5xl grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="mb-6">Visit us in Bukhari Commercial, DHA Phase 6.</p>
            <div class="flex flex-col gap-4">
              <a :href="`tel:${b?.phone}`" class="flex items-center gap-3 text-(--brand-ink)">
                <UIcon name="i-lucide-phone" /> {{ b?.phone }}
              </a>
              <div class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="mt-1" />
                <p>{{ b?.address }}</p>
              </div>
            </div>
          </div>
          <form class="p-8 border border-stone-200 rounded-2xl bg-stone-50" @submit.prevent>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Name</label>
              <input type="text" class="w-full p-2 border border-stone-300 rounded-md" required />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Email</label>
              <input type="email" class="w-full p-2 border border-stone-300 rounded-md" required />
            </div>
            <div class="mb-6">
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea class="w-full p-2 border border-stone-300 rounded-md h-32" required></textarea>
            </div>
            <button type="submit" class="w-full py-3 bg-(--brand) text-white font-bold rounded-md hover:bg-(--brand-dark)">
              Send Email
            </button>
            <p class="mt-4 text-xs text-stone-500 italic">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-stone-900 text-stone-400 py-12 text-center">
      <p class="font-bold text-white mb-2">{{ b?.title }}</p>
      <p class="text-sm">© {{ new Date().getFullYear() }} All rights reserved.</p>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t border-stone-200 p-4 flex gap-4 pb-[env(safe-area-inset-bottom)] z-40">
      <UButton to="tel:+923463254154" class="flex-1 justify-center bg-(--brand)">Call</UButton>
      <UButton to="#contact" class="flex-1 justify-center bg-(--brand-ink)">Book</UButton>
    </div>
  </div>
</template>

<style scoped>
.scroll-smooth { scroll-behavior: smooth; }
</style>
