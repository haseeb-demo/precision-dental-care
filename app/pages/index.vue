<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

const title = computed(() => b.value?.title || 'Precision Dental Care')
const category = computed(() => b.value?.category || 'Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const fullTitle = computed(() => `${title.value} | ${category.value} in ${city.value}`)
const description = computed(() => 'Professional dental care in Karachi DHA. Expert teeth scaling, polishing, and restorative treatments in a hygienic, comfortable environment.')

useSeoMeta({
  title: fullTitle.value,
  description: description.value,
  ogTitle: fullTitle.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: fullTitle.value,
  twitterDescription: description.value,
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
    name: title.value,
    address: {
      addressLocality: city.value,
      addressCountry: b.value?.complete_address?.country || 'PK',
      streetAddress: b.value?.complete_address?.street || ''
    },
    telephone: b.value?.phone || '',
    geo: {
      latitude: b.value?.latitude || 0,
      longitude: b.value?.longitude || 0
    }
  })
])

const isMenuOpen = ref(false)

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const reviews = computed(() => {
  const arr = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return arr.filter(r => r.Description || r.text_original).slice(0, 6)
})

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function submitForm() {
  if (form.value.website) return
  if (!form.value.name || !form.value.email || !form.value.message) return
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@precisiondental.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #0891b2; --brand-dark: #075985; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold text-slate-900">{{ title }}</a>
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand)">{{ link.name }}</a>
          <a href="#contact" class="px-4 py-2 bg-(--brand) text-white rounded-md text-sm font-semibold hover:bg-(--brand-dark)">Book Now</a>
        </div>
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMenuOpen" class="md:hidden bg-white border-t p-4 flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false" class="text-lg font-medium">{{ link.name }}</a>
      </div>
    </header>

    <main id="hero" class="scroll-mt-20">
      <section class="relative bg-slate-50 py-20 sm:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <h1 class="text-5xl sm:text-6xl font-extrabold tracking-tight text-slate-900 mb-6">{{ title }}</h1>
            <p class="text-xl text-slate-600 mb-8 max-w-2xl">{{ description }}</p>
            <div class="flex flex-wrap gap-4">
              <a href="#contact" class="px-8 py-3 bg-(--brand) text-white rounded-md font-semibold hover:bg-(--brand-dark)">Book Appointment</a>
              <a :href="`tel:${b?.phone}`" class="px-8 py-3 bg-white border border-slate-300 rounded-md font-semibold hover:bg-slate-50">{{ b?.phone || 'Call Now' }}</a>
            </div>
            <div v-if="b?.review_rating" class="mt-8 flex items-center gap-2 text-slate-700">
              <UIcon name="i-lucide-star" class="text-amber-400 size-5" />
              <span class="font-bold">{{ b.review_rating }} / 5.0</span>
              <span>({{ b.review_count }} verified reviews)</span>
            </div>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl font-bold mb-8">About Precision Dental Care</h2>
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <p class="text-lg leading-relaxed text-slate-600">
            Welcome to Precision Dental Care, your trusted partner for comprehensive oral health. Our clinic in DHA Karachi is dedicated to providing high-quality, professional dental services in a clean, hygienic, and welcoming environment. From routine scaling and polishing to restorative treatments, Dr. Osama and our experienced team prioritize your comfort and care above all else.
          </p>
          <div v-if="b?.thumbnail" class="rounded-2xl overflow-hidden shadow-lg">
            <img :src="b.thumbnail" :alt="title" class="w-full h-80 object-cover" loading="lazy" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <section id="services" class="py-20 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-12 text-center">Our Core Services</h2>
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-xl shadow-sm">
              <UIcon name="i-lucide-smile" class="text-(--brand) size-10 mb-4" />
              <h3 class="text-xl font-semibold mb-2">Preventive Care</h3>
              <p class="text-slate-600">Expert scaling and polishing to maintain your oral hygiene and brightness.</p>
            </div>
            <div class="bg-white p-8 rounded-xl shadow-sm">
              <UIcon name="i-lucide-shield-check" class="text-(--brand) size-10 mb-4" />
              <h3 class="text-xl font-semibold mb-2">Restorative Dentistry</h3>
              <p class="text-slate-600">Painless composite fillings and treatments to restore your natural smile.</p>
            </div>
            <div class="bg-white p-8 rounded-xl shadow-sm">
              <UIcon name="i-lucide-stethoscope" class="text-(--brand) size-10 mb-4" />
              <h3 class="text-xl font-semibold mb-2">Consultation</h3>
              <p class="text-slate-600">Professional diagnosis and treatment planning tailored to your individual needs.</p>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl font-bold mb-12">Selected reviews</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="rev in reviews" :key="rev.review_id" class="bg-white p-6 rounded-xl border border-slate-100 shadow-sm flex flex-col gap-4">
            <div class="flex items-center gap-3">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
              <div>
                <p class="font-semibold text-sm">{{ rev.Name }}</p>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= rev.Rating ? 'text-amber-400' : 'text-slate-300'" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-slate-600 text-sm line-clamp-4">{{ rev.Description || rev.text_original }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-6">
              <p class="flex items-center gap-4 text-slate-700">
                <UIcon name="i-lucide-map-pin" class="text-(--brand) size-6" />
                <span>{{ b?.complete_address?.street }}, {{ city }}</span>
              </p>
              <p class="flex items-center gap-4 text-slate-700">
                <UIcon name="i-lucide-phone" class="text-(--brand) size-6" />
                <a :href="`tel:${b?.phone}`">{{ b?.phone }}</a>
              </p>
            </div>
            <div v-if="b?.open_hours" class="mt-8">
              <h4 class="font-semibold mb-2">Clinic Hours</h4>
              <ul class="text-sm text-slate-600">
                <li v-for="(hours, day) in b.open_hours" :key="day" class="flex justify-between">
                  <span>{{ day }}</span>
                  <span>{{ hours.join(', ') }}</span>
                </li>
              </ul>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
            <div class="space-y-4">
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required class="w-full border p-2 rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" type="email" required class="w-full border p-2 rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required class="w-full border p-2 rounded-md h-32"></textarea>
              </div>
              <input v-model="form.website" type="text" tabindex="-1" aria-hidden="true" class="hidden" />
              <button type="submit" class="w-full py-3 bg-(--brand) text-white rounded-md font-semibold hover:bg-(--brand-dark)">Send Enquiry</button>
            </div>
            <p v-if="status === 'success'" class="mt-4 text-green-600 text-sm">Your email app should have opened. If it did not, contact us directly at info@precisiondental.com.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-slate-900 text-slate-400 py-12 px-4 text-center text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
    </footer>

    <div class="fixed bottom-0 left-0 right-0 p-4 md:hidden flex gap-4 pb-[env(safe-area-inset-bottom)] z-40">
      <a :href="`tel:${b?.phone}`" class="flex-1 py-3 bg-white text-center font-bold rounded-lg shadow-lg border">Call</a>
      <a href="#contact" class="flex-1 py-3 bg-(--brand) text-white text-center font-bold rounded-lg shadow-lg">Book</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
