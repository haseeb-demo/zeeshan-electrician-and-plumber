<script setup lang="ts">
/**
 * @file index.vue
 * @description Landing page for Zeeshan Electrician and Plumber - Islamabad, PK.
 * @business_kind service
 * @site_kind other
 */

// SEO Metadata
useHead({
  title: 'Zeeshan Electrician & Plumber | 24/7 Service in F-8 Islamabad',
  meta: [
    { name: 'description', content: 'Professional electrical and plumbing services in F-8 Markaz, Islamabad. Reliable, punctual, and available 24/7 for emergency repairs.' },
    { name: 'page-type', content: 'service' },
    { name: 'site-kind', content: 'other' }
  ],
  htmlAttrs: {
    lang: 'en',
    'data-type': 'service',
    'data-radius': 'soft',
    'data-buttons': 'solid',
    'data-motion': 'true'
  }
})

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: 'Zeeshan Electrician and Plumber',
    address: {
      streetAddress: 'P26Q+9W2, F-8 Markaz',
      addressLocality: 'Islamabad',
      addressRegion: 'Federal Capital Territory',
      addressCountry: 'PK'
    },
    telephone: '+923415439128',
    openingHours: ['Mo-Su 00:00-23:59'],
    rating: 5,
    reviewCount: 5,
    image: 'https://images.unsplash.com/photo-1621905251189-08b45d6a269e?auto=format&fit=crop&q=80&w=1200'
  })
])

const services = [
  {
    title: 'Electrical Engineering',
    description: 'Expert wiring, circuit repair, and appliance installation with precision and safety.',
    icon: 'i-lucide-zap',
    image: 'https://images.unsplash.com/photo-1621905251189-08b45d6a269e?auto=format&fit=crop&q=80&w=800'
  },
  {
    title: 'Professional Plumbing',
    description: 'Quick resolution for leaks, pipe installations, and bathroom fittings around the clock.',
    icon: 'i-lucide-droplets',
    image: 'https://images.unsplash.com/photo-1581244277943-fe4a9c777189?auto=format&fit=crop&q=80&w=800'
  }
]

const reviews = [
  {
    name: 'KHURRAM AZIZ',
    text: 'Excellent and reliable service. He is highly skilled in both electrical and plumbing work, completes tasks efficiently, and pays attention to detail.',
    rating: 5
  },
  {
    name: 'Høñ Êy',
    text: 'The team was professional, arrived on time, and completed the work efficiently. Their prices were fair.',
    rating: 5
  }
]
</script>

<template>
  <div class="bg-white text-slate-900 selection:bg-blue-100 selection:text-blue-900">
    <!-- Navigation -->
    <nav class="fixed top-0 z-50 w-full border-b border-slate-100 bg-white/80 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-6">
        <div class="flex items-center gap-2">
          <div class="flex h-8 w-8 items-center justify-center rounded-lg bg-blue-600 text-white">
            <UIcon name="i-lucide-hammer" class="h-5 w-5" />
          </div>
          <span class="text-lg font-bold tracking-tight">Zeeshan</span>
        </div>
        <div class="flex items-center gap-4">
          <UButton
            to="tel:+923415439128"
            color="neutral"
            variant="ghost"
            class="hidden md:flex"
            icon="i-lucide-phone"
          >
            +92 341 5439128
          </UButton>
          <UButton
            to="tel:+923415439128"
            color="primary"
            class="font-semibold shadow-lg shadow-blue-500/20"
          >
            Emergency Call
          </UButton>
        </div>
      </div>
    </nav>

    <main>
      <!-- Hero Section -->
      <section 
        class="relative flex min-h-screen items-center pt-16 overflow-hidden" 
        data-enter
      >
        <div class="absolute inset-0 -z-10">
          <img 
            src="https://images.unsplash.com/photo-1558223108-630d95e9f5c2?auto=format&fit=crop&q=80&w=2000" 
            alt="Electrician working" 
            class="h-full w-full object-cover brightness-[0.9]"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-white via-white/80 to-transparent" />
        </div>

        <div class="mx-auto w-full max-w-7xl px-6">
          <div class="max-w-2xl">
            <div class="mb-6 inline-flex items-center gap-2 rounded-full bg-blue-50 px-4 py-1.5 text-sm font-semibold text-blue-700 ring-1 ring-inset ring-blue-700/10">
              <span class="relative flex h-2 w-2">
                <span class="absolute inline-flex h-full w-full animate-ping rounded-full bg-blue-400 opacity-75"></span>
                <span class="relative inline-flex h-2 w-2 rounded-full bg-blue-500"></span>
              </span>
              Available Now 24/7 in Islamabad
            </div>
            <h1 class="text-5xl font-extrabold tracking-tight text-slate-900 md:text-7xl">
              Reliable <span class="text-blue-600">Electrical</span> & Plumbing Services.
            </h1>
            <p class="mt-8 text-xl leading-relaxed text-slate-600">
              Licensed technician serving F-8 Markaz and surrounding areas. From emergency repairs to complete installations, we deliver professional quality with 100% punctuality.
            </p>
            <div class="mt-10 flex flex-wrap gap-4">
              <UButton
                size="xl"
                to="tel:+923415439128"
                icon="i-lucide-phone-call"
                class="px-8 shadow-xl shadow-blue-500/25"
              >
                Call Zeeshan Now
              </UButton>
              <UButton
                size="xl"
                variant="outline"
                color="neutral"
                to="https://www.google.com/maps/place/Zeeshan+Electrician+and+Plumber"
                class="px-8"
              >
                View Location
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section class="py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-6">
          <div class="flex flex-col items-start justify-between gap-8 md:flex-row md:items-end">
            <div class="max-w-xl">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 md:text-4xl">Complete Home Maintenance</h2>
              <p class="mt-4 text-lg text-slate-600">
                Highly skilled in both technical fields, ensuring your home systems run efficiently without delay.
              </p>
            </div>
            <div class="flex items-center gap-8 border-l border-slate-200 pl-8">
              <div>
                <div class="text-3xl font-bold text-blue-600">5.0</div>
                <div class="text-sm font-medium text-slate-500 uppercase tracking-wider">Rating</div>
              </div>
              <div>
                <div class="text-3xl font-bold text-blue-600">24/7</div>
                <div class="text-sm font-medium text-slate-500 uppercase tracking-wider">Service</div>
              </div>
            </div>
          </div>

          <div class="mt-16 grid gap-8 md:grid-cols-2">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="group relative overflow-hidden rounded-2xl bg-white p-8 shadow-sm transition-all hover:shadow-xl hover:-translate-y-1"
            >
              <div class="mb-6 flex h-12 w-12 items-center justify-center rounded-xl bg-blue-600 text-white transition-transform group-hover:scale-110">
                <UIcon :name="service.icon" class="h-6 w-6" />
              </div>
              <h3 class="text-2xl font-bold text-slate-900">{{ service.title }}</h3>
              <p class="mt-4 text-slate-600 leading-relaxed">{{ service.description }}</p>
              <div class="mt-8 aspect-video overflow-hidden rounded-xl bg-slate-100">
                <img :src="service.image" :alt="service.title" class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section class="py-24 overflow-hidden bg-white">
        <div class="mx-auto max-w-7xl px-6">
          <h2 class="text-3xl font-bold tracking-tight text-slate-900">What Our Clients Say</h2>
          <div class="mt-12 grid gap-6 md:grid-cols-3">
            <div 
              v-for="review in reviews" 
              :key="review.name"
              class="flex flex-col justify-between rounded-2xl border border-slate-100 p-8 shadow-sm transition-colors hover:border-blue-200"
            >
              <div>
                <div class="flex gap-1 mb-4">
                  <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="h-5 w-5 text-amber-400 fill-amber-400" />
                </div>
                <p class="italic text-slate-700 leading-relaxed">"{{ review.text }}"</p>
              </div>
              <div class="mt-8 flex items-center gap-3">
                <div class="h-10 w-10 rounded-full bg-blue-100 flex items-center justify-center font-bold text-blue-600">
                  {{ review.name[0] }}
                </div>
                <div class="text-sm font-bold text-slate-900">{{ review.name }}</div>
              </div>
            </div>
            
            <!-- Google Review Badge -->
            <div class="flex flex-col items-center justify-center rounded-2xl bg-slate-900 p-8 text-center text-white">
              <UIcon name="i-lucide-map-pin" class="mb-4 h-8 w-8 text-blue-400" />
              <div class="text-2xl font-bold">5.0 Star Rating</div>
              <p class="mt-2 text-slate-400">On Google Maps</p>
              <UButton
                variant="link"
                color="primary"
                to="https://www.google.com/maps/place/Zeeshan+Electrician+and+Plumber"
                class="mt-4"
              >
                Read all 5 reviews
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact/Location Section -->
      <section class="py-24 bg-slate-900 text-white">
        <div class="mx-auto max-w-7xl px-6">
          <div class="grid gap-16 lg:grid-cols-2 lg:items-center">
            <div>
              <h2 class="text-4xl font-bold tracking-tight">Visit us in F-8 Markaz</h2>
              <p class="mt-6 text-lg text-slate-300">
                Located centrally in Islamabad to provide rapid response across the city. Open 24 hours every day for your peace of mind.
              </p>
              
              <div class="mt-10 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg bg-blue-600/20 text-blue-400">
                    <UIcon name="i-lucide-map-pin" class="h-5 w-5" />
                  </div>
                  <div>
                    <div class="font-bold">Address</div>
                    <div class="mt-1 text-slate-400">P26Q+9W2, F-8 Markaz F-8, Islamabad</div>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg bg-blue-600/20 text-blue-400">
                    <UIcon name="i-lucide-clock" class="h-5 w-5" />
                  </div>
                  <div>
                    <div class="font-bold">Working Hours</div>
                    <div class="mt-1 text-slate-400">Open 24 Hours · Monday to Sunday</div>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg bg-blue-600/20 text-blue-400">
                    <UIcon name="i-lucide-phone" class="h-5 w-5" />
                  </div>
                  <div>
                    <div class="font-bold">Direct Line</div>
                    <div class="mt-1 text-slate-400">+92 341 5439128</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="relative overflow-hidden rounded-3xl border border-white/10">
              <iframe 
                src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3319.1418!2d73.037564!3d33.7108956!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x38dfbf004e3aa9dd%3A0x14af44d106f4bda7!2sZeeshan%20Electrician%20and%20Plumber!5e0!3m2!1sen!2spk!4v1717420000000!5m2!1sen!2spk"
                class="aspect-square w-full filter grayscale invert"
                frameborder="0"
                loading="lazy"
              ></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-100 py-12">
      <div class="mx-auto max-w-7xl px-6">
        <div class="flex flex-col items-center justify-between gap-6 md:flex-row">
          <div class="flex items-center gap-2">
            <div class="flex h-6 w-6 items-center justify-center rounded bg-blue-600 text-white">
              <UIcon name="i-lucide-hammer" class="h-4 w-4" />
            </div>
            <span class="font-bold">Zeeshan Electrician and Plumber</span>
          </div>
          <div class="text-sm text-slate-500">
            © {{ new Date().getFullYear() }} Zeeshan Bhai. All rights reserved.
          </div>
        </div>
        <div class="mt-8 text-center text-[10px] text-slate-300 uppercase tracking-widest">
          F-8 Markaz, Islamabad · Professional Services
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/* Motion Layer */
[data-enter] {
  animation: slide-up 1.2s cubic-bezier(0.2, 0.8, 0.2, 1);
}

@keyframes slide-up {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.hover-lift {
  transition: transform 0.2s ease;
}
.hover-lift:hover {
  transform: translateY(-2px);
}
</style>
