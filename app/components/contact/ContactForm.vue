<template>
  <section id="inquiry" class="w-full px-5 pt-8 pb-20 lg:pl-[13vw] lg:pr-[5.26vw] lg:pt-0 lg:pb-[4vw]">
    <div
      v-motion
      :initial="{ opacity: 0, y: 24 }"
      :visible-once="{ opacity: 1, y: 0, transition: { duration: 500 } }"
      class="flex flex-col gap-5 lg:flex-row lg:justify-between lg:items-start"
    >
      <h2 class="font-dm-sans text-[36px] leading-[1.2] tracking-[0.05em] uppercase text-black whitespace-pre-line lg:text-[4.17vw]">
        {{ t('contactPage.form.heading') }}
      </h2>
      <p class="max-w-[420px] font-dm-sans text-base leading-[1.25] text-black lg:mt-[6.2vw] lg:w-[15.26vw] lg:max-w-none lg:text-[clamp(14px,1.04vw,20px)]">
        {{ t('contactPage.form.body') }}
      </p>
    </div>

    <form
      v-motion
      :initial="{ opacity: 0, y: 32 }"
      :visible-once="{ opacity: 1, y: 0, transition: { duration: 600, delay: 100 } }"
      class="mt-12 flex flex-col gap-8 lg:mt-[4.75vw] lg:flex-row lg:gap-[6.22vw]"
      @submit.prevent="submit"
    >
      <div class="flex flex-col gap-8 lg:w-[35.57vw] lg:shrink-0 lg:gap-[4.17vw]">
        <label v-for="field in fields" :key="field.key" class="flex flex-col gap-1 lg:gap-[0.21vw]">
          <span :class="labelClass">
            {{ t(field.labelKey) }} <span class="text-[#C23A1B]" aria-hidden="true">*</span>
          </span>
          <input
            v-model.trim="form[field.key]"
            :type="field.type"
            :autocomplete="field.autocomplete"
            :placeholder="t(field.placeholderKey)"
            required
            :class="[fieldClass, 'h-12 lg:h-[3.13vw]']"
          />
        </label>
      </div>

      <div class="flex flex-col gap-8 lg:flex-1 lg:min-w-0 lg:gap-[4.17vw]">
        <fieldset class="m-0 p-0 border-0 min-w-0">
          <legend :class="[labelClass, 'p-0']">
            {{ t('contactPage.form.category') }} <span class="text-[#C23A1B]" aria-hidden="true">*</span>
          </legend>
          <div class="mt-4 flex flex-wrap gap-2 lg:mt-[1.67vw] lg:gap-[0.42vw]">
            <button
              v-for="key in categories"
              :key="key"
              type="button"
              :aria-pressed="form.category === key"
              class="h-9 px-4 rounded-full font-dm-sans text-base leading-none whitespace-nowrap transition-colors lg:h-[1.8vw] lg:px-[0.79vw] lg:text-[clamp(13px,1.04vw,20px)]"
              :class="form.category === key
                ? 'bg-black text-white'
                : 'bg-transparent text-black border-[0.5px] border-[#B4B4B4] hover:border-black'"
              @click="form.category = key"
            >
              {{ t(key) }}
            </button>
          </div>
        </fieldset>

        <div class="flex flex-col">
          <label class="flex flex-col gap-1 lg:gap-[0.21vw]">
            <span :class="labelClass">
              {{ t('contactPage.form.needs') }} <span class="text-[#C23A1B]" aria-hidden="true">*</span>
            </span>
            <textarea
              v-model.trim="form.needs"
              required
              rows="6"
              :placeholder="t('contactPage.form.needsPlaceholder')"
              :class="[fieldClass, 'py-2 resize-y leading-[1.75] lg:h-[17.03vw]']"
            />
          </label>

          <div class="mt-6 flex items-end justify-between gap-4 lg:mt-[1.67vw]">
            <p class="font-dm-sans text-sm text-[#C23A1B] lg:pl-[0.57vw] lg:text-[clamp(13px,0.94vw,18px)]">
              * {{ t('contactPage.form.required') }}
            </p>
            <button
              type="submit"
              class="h-12 px-8 rounded-full bg-[#2042EA] font-dm-sans text-base uppercase text-white transition-colors hover:bg-black lg:h-[3.23vw] lg:w-[8.13vw] lg:px-0 lg:text-[clamp(13px,0.94vw,18px)]"
            >
              {{ t('contactPage.form.submit') }}
            </button>
          </div>
        </div>
      </div>
    </form>
  </section>
</template>

<script setup lang="ts">
const { t } = useI18n()

const EMAIL = 'carissa@repairproject.id'

const labelClass = 'font-dm-sans text-lg leading-[1.3] text-[#111827] lg:text-[1.25vw]'
const fieldClass = 'w-full px-3 bg-transparent border border-[#E2DED2] rounded-none font-dm-sans text-lg text-black placeholder:text-[#9CA3AF] outline-none transition-colors focus:border-[#2042EA] lg:px-[0.63vw] lg:text-[1.25vw]'

type FieldKey = 'name' | 'phone' | 'email' | 'company'

const fields: { key: FieldKey, type: string, autocomplete: string, labelKey: string, placeholderKey: string }[] = [
  { key: 'name', type: 'text', autocomplete: 'name', labelKey: 'contactPage.form.name', placeholderKey: 'contactPage.form.namePlaceholder' },
  { key: 'phone', type: 'tel', autocomplete: 'tel', labelKey: 'contactPage.form.phone', placeholderKey: 'contactPage.form.phonePlaceholder' },
  { key: 'email', type: 'email', autocomplete: 'email', labelKey: 'contactPage.form.email', placeholderKey: 'contactPage.form.emailPlaceholder' },
  { key: 'company', type: 'text', autocomplete: 'organization', labelKey: 'contactPage.form.company', placeholderKey: 'contactPage.form.companyPlaceholder' },
]

const categories = [
  'contactPage.form.cat.design',
  'contactPage.form.cat.event',
  'contactPage.form.cat.product',
  'contactPage.form.cat.csr',
]

const form = reactive({
  name: '',
  phone: '',
  email: '',
  company: '',
  category: categories[0],
  needs: '',
})

function submit() {
  const details = [
    `${t('contactPage.form.name')}: ${form.name}`,
    `${t('contactPage.form.phone')}: ${form.phone}`,
    `${t('contactPage.form.email')}: ${form.email}`,
    `${t('contactPage.form.company')}: ${form.company}`,
    `${t('contactPage.form.category')}: ${t(form.category)}`,
  ]
  const subject = `${t('contactPage.form.emailSubject')} — ${t(form.category)} — ${form.name}`
  const body = `${details.join('\n')}\n\n${form.needs}`
  window.location.href = `mailto:${EMAIL}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
}
</script>
