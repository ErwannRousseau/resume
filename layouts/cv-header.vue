<script setup>
import { computed } from 'vue'

const props = defineProps({
  name: {
    type: String,
    default: 'First Last Name',
  },
  jobTitle: {
    type: String,
    default: 'Job Title',
  },
  photo: {
    type: String,
    default: '/photo-placeholder.svg',
  },
  email: {
    type: String,
    default: '',
  },
  phone: {
    type: String,
    default: '',
  },
  location: {
    type: String,
    default: '',
  },
  linkedin: {
    type: String,
    default: '',
  },
  github: {
    type: String,
    default: '',
  },
  website: {
    type: String,
    default: '',
  },
})

const contacts = computed(() => {
  const values = [
    { label: 'Email', value: props.email },
    { label: 'Phone', value: props.phone },
    { label: 'Location', value: props.location },
    { label: 'LinkedIn', value: props.linkedin },
    { label: 'GitHub', value: props.github },
    { label: 'Website', value: props.website },
  ]

  return values.filter((item) => item.value)
})
</script>

<template>
  <div class="slidev-layout cv-page">
    <header class="cv-header-block">
      <div class="cv-photo-frame">
        <img :src="props.photo" alt="Profile photo" class="cv-photo" />
      </div>

      <div class="cv-identity-block">
        <h1 class="cv-name">{{ props.name }}</h1>
        <p class="cv-role">{{ props.jobTitle }}</p>

        <ul class="cv-contact-list">
          <li v-for="item in contacts" :key="item.label">
            <span>{{ item.label }}:</span>
            {{ item.value }}
          </li>
        </ul>
      </div>
    </header>

    <main class="cv-content">
      <slot />
    </main>
  </div>
</template>
