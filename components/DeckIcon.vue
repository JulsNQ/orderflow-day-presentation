<script setup lang="ts">
withDefaults(defineProps<{
  name: string
  size?: number
  tone?: 'warm' | 'soft'
}>(), {
  size: 18,
  tone: 'warm',
})
</script>

<template>
  <span class="tv-icon-shell" :class="`is-${tone}`">
    <svg :width="size" :height="size" viewBox="0 0 24 24" fill="none" aria-hidden="true">
      <template v-if="name === 'bias'">
        <circle cx="12" cy="12" r="7.5" stroke="currentColor" stroke-width="1.6" />
        <path d="M12 5.5V12L16.5 14.5" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" />
      </template>
      <template v-else-if="name === 'structure'">
        <rect x="4.5" y="5" width="15" height="4" rx="1.2" stroke="currentColor" stroke-width="1.5" />
        <rect x="6.5" y="10.5" width="11" height="4" rx="1.2" stroke="currentColor" stroke-width="1.5" />
        <rect x="8.5" y="16" width="7" height="3" rx="1.2" stroke="currentColor" stroke-width="1.5" />
      </template>
      <template v-else-if="name === 'orderflow'">
        <path d="M5 15C6.8 15 7.7 9 9.5 9C11.3 9 12.2 16 14 16C15.8 16 16.7 7 18.5 7" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" />
        <path d="M5 18H19" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" opacity="0.6" />
      </template>
      <template v-else-if="name === 'review'">
        <circle cx="10.5" cy="10.5" r="4.8" stroke="currentColor" stroke-width="1.6" />
        <path d="M14 14L18.3 18.3" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" />
        <path d="M8.8 10.7L10.1 12L12.8 9.3" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" />
      </template>
      <template v-else-if="name === 'roadmap'">
        <path d="M5 18C8 18 8 7 12 7C16 7 16 15 19 15" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" />
        <circle cx="5" cy="18" r="1.8" fill="currentColor" />
        <circle cx="12" cy="7" r="1.8" fill="currentColor" />
        <circle cx="19" cy="15" r="1.8" fill="currentColor" />
      </template>
      <template v-else-if="name === 'community'">
        <circle cx="9" cy="10" r="2.5" stroke="currentColor" stroke-width="1.5" />
        <circle cx="15.6" cy="10.6" r="2.1" stroke="currentColor" stroke-width="1.5" />
        <path d="M4.5 18C5.1 15.7 7 14.5 9.1 14.5C11.2 14.5 13.1 15.7 13.7 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" />
        <path d="M13.3 17.6C13.8 16 15.1 15.2 16.6 15.2C18 15.2 19.3 16 19.8 17.6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" />
      </template>
      <template v-else-if="name === 'location'">
        <path d="M12 20C12 20 6.8 14.6 6.8 10.6C6.8 7.7 9.1 5.5 12 5.5C14.9 5.5 17.2 7.7 17.2 10.6C17.2 14.6 12 20 12 20Z" stroke="currentColor" stroke-width="1.5" />
        <circle cx="12" cy="10.5" r="1.9" fill="currentColor" />
      </template>
      <template v-else-if="name === 'market'">
        <path d="M6.5 17V9.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" />
        <rect x="5.2" y="11" width="2.6" height="4.4" rx="0.7" fill="currentColor" />
        <path d="M12 18.5V6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" />
        <rect x="10.7" y="8.4" width="2.6" height="5.2" rx="0.7" fill="currentColor" opacity="0.85" />
        <path d="M17.5 16V7.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" />
        <rect x="16.2" y="9.4" width="2.6" height="3.8" rx="0.7" fill="currentColor" opacity="0.7" />
      </template>
      <template v-else-if="name === 'execution'">
        <path d="M6 6L17.5 10.5L12.8 12.2L11 17L6 6Z" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round" />
      </template>
      <template v-else-if="name === 'timing'">
        <circle cx="12" cy="12" r="7.5" stroke="currentColor" stroke-width="1.6" />
        <path d="M12 8.3V12.2L14.8 13.9" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" />
      </template>
      <template v-else-if="name === 'proof'">
        <path d="M12 4.8L18 7V11.9C18 15.2 15.9 18 12 19.5C8.1 18 6 15.2 6 11.9V7L12 4.8Z" stroke="currentColor" stroke-width="1.5" />
        <path d="M12 8.2L13 10.3L15.3 10.6L13.6 12.2L14.1 14.4L12 13.3L9.9 14.4L10.4 12.2L8.7 10.6L11 10.3L12 8.2Z" fill="currentColor" />
      </template>
      <template v-else-if="name === 'call'">
        <path d="M8.2 6.5C8.6 6.1 9.3 6.1 9.7 6.5L11.4 8.2C11.8 8.6 11.8 9.3 11.4 9.7L10.4 10.7C10.9 11.7 11.7 12.5 12.8 13.1L13.8 12.1C14.2 11.7 14.9 11.7 15.3 12.1L17 13.8C17.4 14.2 17.4 14.9 17 15.3L16.2 16.1C15.5 16.8 14.4 17 13.5 16.7C10.9 15.9 8.1 13.1 7.3 10.5C7 9.6 7.2 8.5 7.9 7.8L8.2 6.5Z" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round" />
      </template>
      <template v-else-if="name === 'risk'">
        <path d="M12 5.2L18 8.1V12.2C18 15.5 15.8 18.2 12 19.5C8.2 18.2 6 15.5 6 12.2V8.1L12 5.2Z" stroke="currentColor" stroke-width="1.5" />
        <path d="M9.6 12L11.1 13.5L14.5 10.2" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" />
      </template>
      <template v-else-if="name === 'faq'">
        <path d="M12 18.5C16.4 18.5 19.5 15.8 19.5 12C19.5 8.2 16.4 5.5 12 5.5C7.6 5.5 4.5 8.2 4.5 12C4.5 14 5.4 15.7 7.1 16.9V19L9.5 17.7C10.3 18.1 11.1 18.5 12 18.5Z" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round" />
        <path d="M10.7 10.1C10.9 9.1 11.7 8.5 12.8 8.5C13.9 8.5 14.8 9.2 14.8 10.3C14.8 11.6 13.5 12 12.8 12.7C12.4 13 12.2 13.4 12.2 14" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" />
        <circle cx="12.2" cy="16.3" r="0.9" fill="currentColor" />
      </template>
      <template v-else-if="name === 'reset'">
        <path d="M18.5 11.5C18.3 8.4 15.8 6 12.6 6C10.9 6 9.4 6.7 8.3 7.8L6.6 9.5" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" />
        <path d="M6.7 6.2V9.6H10.1" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" />
        <path d="M5.5 12.5C5.7 15.6 8.2 18 11.4 18C13.1 18 14.6 17.3 15.7 16.2L17.4 14.5" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" />
        <path d="M17.3 17.8V14.4H13.9" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" />
      </template>
      <template v-else>
        <circle cx="12" cy="12" r="7.5" stroke="currentColor" stroke-width="1.6" />
      </template>
    </svg>
  </span>
</template>
