<script setup>
const props = defineProps({
  sectionTitle: {
    type: String,
    default: 'Section',
  },
})
</script>

<template>
  <div class="slidev-layout cv-page">
    <section class="cv-section-shell">
      <header class="cv-section-header">
        <h2 class="cv-section-title">{{ props.sectionTitle }}</h2>
      </header>

      <div class="cv-content">
        <slot />
      </div>
    </section>
  </div>
</template>
