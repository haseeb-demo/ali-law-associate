<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// --- Helper Functions ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return result.toLowerCase() === 'n/a' ? '' : result
}

function safeArray<T>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

// --- SEO & Metadata ---
const businessName = computed(() => cleanString(b.value?.title) || 'Ali Law Associate')
const category = computed(() => cleanString(b.value?.category) || 'Attorney')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const title = computed(() => `${businessName.value} | ${category.value} in ${city.value}`)
const description = computed(() => 
  `Professional legal services provided by ${businessName.value} in ${city.value}. We offer trusted, diligent, and clear legal assistance for all your attorney needs.`
)

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value,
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

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// --- Navigation State ---
const isMenuOpen = ref(false)
const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

// --- Form State ---
const form = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'success'>('idle')

const submitForm = () => {
  const mailto = `mailto:${encodeURIComponent('info@alilawassociate.com')}` +
    `?subject=${encodeURIComponent(`Enquiry from ${form.value.name} via website`)}` +
    `&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  
  window.location.href = mailto
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #1a365d; --brand-dark: #1e4976; --brand-soft: #f0f4f8; --brand-ink: #1a365d;">
    
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold text-(--brand)">{{ businessName }}</a>
        
        <div class="hidden md:flex gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        
        <UButton to="#contact" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Enquire Now</UButton>
        <button class="md:hidden" @click="toggleMenu" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Mobile Menu -->
    <div v-if="isMenuOpen" class="fixed inset-0 z-40 bg-white md:hidden p-4">
      <div class="flex justify-end pt-4 pb-8"><button @click="closeMenu"><UIcon name="i-lucide-x" class="size-6"/></button></div>
      <div class="flex flex-col gap-6 text-lg font-medium">
        <a href="#about" @click="closeMenu">About</a>
        <a href="#services" @click="closeMenu">Services</a>
        <a href="#reviews" @click="closeMenu">Reviews</a>
        <a href="#contact" @click="closeMenu">Contact</a>
      </div>
    </div>

    <!-- Hero -->
    <section id="hero" class="relative py-20 bg-(--brand-soft)">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <UBadge variant="soft" class="mb-4">Top Rated Attorney in Lahore</UBadge>
        <h1 class="text-4xl md:text-6xl font-bold text-gray-900 mb-6 text-balance">Professional Legal Representation You Can Trust</h1>
        <p class="text-lg text-gray-600 max-w-2xl mx-auto mb-10">Providing reliable, confidential, and committed legal support for individuals and businesses in Lahore.</p>
        <div class="flex gap-4 justify-center">
          <UButton to="#contact" size="lg" class="bg-(--brand)">Request Consultation</UButton>
          <UButton to="#services" variant="outline" size="lg">Explore Services</UButton>
        </div>
      </div>
    </section>

    <!-- About -->
    <section id="about" class="py-20 max-w-7xl mx-auto px-4">
      <div class="grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h2 class="text-3xl font-bold mb-6">Committed to Legal Excellence</h2>
          <p class="text-gray-600 mb-4">Ali Law Associate is a premier legal platform dedicated to navigating complex legal landscapes with clarity and diligence. Our team is fully versed in up-to-date laws and precedents, ensuring every case is handled with the highest level of professional standard.</p>
          <p class="text-gray-600">We prioritize our clients' confidentiality and support, providing refined, expert advice tailored to individual legal needs.</p>
        </div>
        <div class="bg-(--brand-soft) h-64 rounded-2xl flex items-center justify-center">
          <UIcon name="i-lucide-scale" class="size-20 text-(--brand)" />
        </div>
      </div>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4">
        <div class="text-center mb-12">
          <h2 class="text-3xl font-bold mb-2">Selected Reviews</h2>
          <p class="text-gray-600">Rated {{ b?.review_rating }} out of 5 stars by {{ b?.review_count }} clients</p>
        </div>
        <div class="grid md:grid-cols-3 gap-6">
          <div v-for="review in safeArray(b?.user_reviews).slice(0, 3)" :key="review.review_id" class="bg-white p-6 rounded-xl border border-gray-100 shadow-sm">
            <div class="flex gap-2 mb-4">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-yellow-400" />
            </div>
            <p class="text-gray-600 text-sm mb-4 line-clamp-4 italic">"{{ review.Description }}"</p>
            <p class="font-bold text-sm">{{ review.Name }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Form -->
    <section id="contact" class="py-20 max-w-7xl mx-auto px-4">
      <div class="grid md:grid-cols-2 gap-16">
        <div>
          <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
          <p class="text-gray-600 mb-8">Have a legal enquiry? Reach out to us for a consultation. Our team is responsive and ready to assist you.</p>
          <div class="space-y-4">
            <div class="flex items-center gap-4 text-gray-700">
              <UIcon name="i-lucide-phone" class="size-5" /> {{ b?.phone }}
            </div>
            <div class="flex items-center gap-4 text-gray-700">
              <UIcon name="i-lucide-map-pin" class="size-5" /> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}
            </div>
          </div>
        </div>
        
        <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl border border-gray-100 shadow-lg">
          <div v-if="formStatus === 'success'" class="p-4 bg-green-50 text-green-800 rounded-lg">
            Your email app should have opened. If it did not, contact us directly at <a href="mailto:info@alilawassociate.com" class="font-bold underline">info@alilawassociate.com</a>
          </div>
          <div v-else class="space-y-4">
            <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full border p-2 rounded-lg" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full border p-2 rounded-lg" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required rows="4" class="w-full border p-2 rounded-lg"></textarea>
            </div>
            <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
            <UButton type="submit" class="w-full bg-(--brand)">Send Enquiry</UButton>
          </div>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="font-bold text-white mb-2">{{ businessName }}</p>
        <p class="text-sm mb-4">Professional legal representation serving the community in {{ city }}.</p>
        <p class="text-xs">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile CTA -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center bg-gray-800">Call Now</UButton>
      <UButton to="#contact" class="flex-1 justify-center bg-(--brand)">Message</UButton>
    </div>
  </div>
</template>

<style>
html { scroll-behavior: smooth; }
</style>
