<template>
  <section class="relative w-full h-svh min-h-[640px] lg:min-h-[560px] overflow-hidden bg-black">
    <img
      src="/images/contact/hero.webp"
      srcset="/images/contact/hero-sm.webp 1200w, /images/contact/hero.webp 2400w"
      sizes="100vw"
      :alt="t('contactPage.heroImageAlt')"
      fetchpriority="high"
      class="absolute inset-0 w-full h-full object-cover object-bottom"
    />
    <div class="absolute inset-0 bg-black/20" aria-hidden="true" />
    <div class="lg:hidden absolute inset-0 bg-black/25" aria-hidden="true" />

    <HomeTopNav />

    <div class="absolute inset-x-0 bottom-0 flex flex-col gap-6 px-5 pb-10 lg:left-[15.17vw] lg:right-auto lg:gap-[1.15vw] lg:p-0 lg:pb-[6.1vw]">
      <h1 class="hero-entrance hero-entrance-delay-1 font-dm-sans text-[44px] leading-[1.2] tracking-[0.05em] uppercase text-white whitespace-pre-line lg:text-[4.17vw]">
        {{ t('contactPage.heroTitle') }}
      </h1>
      <p class="hero-entrance hero-entrance-delay-2 max-w-[420px] font-dm-sans text-lg leading-snug text-white lg:w-[25.5vw] lg:max-w-none lg:text-[clamp(16px,1.04vw,20px)] lg:leading-[1.3]">
        {{ t('contactPage.heroBody') }}
      </p>
    </div>
  </section>
</template>

<script setup lang="ts">
const { t } = useI18n()
</script>
