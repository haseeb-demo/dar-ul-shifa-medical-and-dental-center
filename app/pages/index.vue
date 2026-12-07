<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & OG Images
useSeoMeta({
  title: `${b.value?.title || 'Medical Center'} | Doctor in Karachi`,
  description: 'Professional medical and dental care services in Karachi. Providing quality healthcare with accessibility and dedicated service.',
  ogTitle: `${b.value?.title || 'Medical Center'} | Doctor in Karachi`,
  ogDescription: 'Professional medical and dental care services in Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Medical Center'}`,
  twitterDescription: 'Professional medical and dental care services in Karachi.'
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

definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Brand Theme
const brandColor = '#0891b2' // Cyan-600
const brandDark = '#0e7490' // Cyan-700
const brandSoft = '#e0f2fe' // Cyan-100
const brandInk = '#155e75' // Cyan-800

// Navigation State
const mobileMenuOpen = ref(false)

// Form State
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  if (!form.value.name || !form.value.email || !form.value.message) return
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}

// Helpers
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-slate-900"
    :style="{ 
      '--brand': brandColor, 
      '--brand-dark': brandDark, 
      '--brand-soft': brandSoft, 
      '--brand-ink': brandInk 
    }"
  >
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold text-(--brand-ink)">{{ b?.title }}</a>
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton :to="`tel:${b?.phone}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button @click="mobileMenuOpen = !mobileMenuOpen" class="md:hidden" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Mobile Menu -->
    <div v-if="mobileMenuOpen" class="md:hidden fixed inset-0 z-40 bg-white p-4 pt-24" role="dialog">
      <div class="flex flex-col gap-6 text-2xl font-bold">
        <a href="#about" @click="mobileMenuOpen = false">About</a>
        <a href="#reviews" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false">Contact</a>
      </div>
    </div>

    <main>
      <!-- Hero -->
      <section id="top" class="max-w-7xl mx-auto px-4 py-20 lg:py-32">
        <h1 class="text-5xl lg:text-7xl font-extrabold text-slate-950 tracking-tighter mb-6">{{ b?.title }}</h1>
        <p class="text-xl text-slate-600 mb-10 max-w-2xl">Quality medical and dental healthcare services located in Karachi. Dedicated to patient care and community wellness.</p>
        <div class="flex flex-wrap gap-4">
          <UButton :to="`tel:${b?.phone}`" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
          <UButton :to="b?.link" target="_blank" variant="outline" size="lg">Get Directions</UButton>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div v-if="b?.review_rating" class="p-4 bg-white rounded-lg shadow-xs">
            <p class="text-xs text-slate-500 uppercase tracking-wider">Rating</p>
            <p class="text-2xl font-bold">{{ b.review_rating }} / 5</p>
          </div>
          <div class="p-4 bg-white rounded-lg shadow-xs">
            <p class="text-xs text-slate-500 uppercase tracking-wider">Status</p>
            <p class="text-2xl font-bold">Open</p>
          </div>
          <div class="p-4 bg-white rounded-lg shadow-xs">
            <p class="text-xs text-slate-500 uppercase tracking-wider">Category</p>
            <p class="text-2xl font-bold">{{ b?.category }}</p>
          </div>
          <div class="p-4 bg-white rounded-lg shadow-xs">
            <p class="text-xs text-slate-500 uppercase tracking-wider">Accessibility</p>
            <p class="text-sm font-bold mt-1">Wheelchair accessible</p>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="max-w-4xl mx-auto px-4 py-20">
        <h2 class="text-3xl font-bold mb-6">About Us</h2>
        <p class="text-lg text-slate-700 leading-relaxed">Dar ul Shifa Medical and Dental Center provides specialized healthcare services in Karachi. Our team is committed to delivering quality medical and dental care in a professional environment, ensuring accessibility for all patients.</p>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="max-w-7xl mx-auto px-4 py-20 bg-white">
        <h2 class="text-3xl font-bold mb-10">Selected Reviews</h2>
        <div v-if="b?.user_reviews?.length" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div v-for="review in b.user_reviews" :key="review.review_id" class="p-6 bg-slate-50 rounded-xl">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-bold text-sm">{{ review.Name }}</p>
                <div class="text-(--brand-ink)">{{ '★'.repeat(review.Rating) }}</div>
              </div>
            </div>
            <p class="text-sm text-slate-600 line-clamp-4">{{ review.text_original }}</p>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="max-w-7xl mx-auto px-4 py-20">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <p><UIcon name="i-lucide-map-pin" class="mr-2" /> {{ b?.complete_address?.borough }}, {{ b?.complete_address?.city }}</p>
              <p><UIcon name="i-lucide-phone" class="mr-2" /> {{ b?.phone }}</p>
            </div>
          </div>
          <div class="p-8 bg-slate-50 rounded-2xl">
            <form @submit.prevent="submitForm" class="space-y-4">
              <input type="hidden" name="website" v-model="form.website" tabindex="-1" aria-hidden="true" />
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required class="w-full p-2 border border-slate-300 rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" type="email" required class="w-full p-2 border border-slate-300 rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required class="w-full p-2 border border-slate-300 rounded-md h-24" />
              </div>
              <button type="submit" class="w-full py-3 bg-(--brand) text-white font-bold rounded-md hover:bg-(--brand-dark)">Send Enquiry</button>
              <p class="text-xs text-slate-500 text-center">This form opens your email app with your message ready to send.</p>
            </form>
            <div v-if="status === 'success'" class="mt-4 p-4 bg-green-50 text-green-800 rounded-md text-sm">
              Your email app should have opened. If it did not, contact us directly at our listed phone number.
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-100 py-12 text-center text-sm text-slate-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand)">Call</UButton>
      <UButton :to="b?.link" target="_blank" variant="outline" class="flex-1">Directions</UButton>
    </div>
  </div>
</template>

<style>
.bg-\(--brand\) { background-color: var(--brand); }
.hover\:bg-\(--brand-dark\):hover { background-color: var(--brand-dark); }
.text-\(--brand-ink\) { color: var(--brand-ink); }
</style>
