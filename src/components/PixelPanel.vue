<script setup lang="ts">
withDefaults(defineProps<{
  title?: string
  description?: string
  compact?: boolean
}>(), {
  title: '',
  description: '',
  compact: false
})
</script>

<template>
  <section class="pixel-panel">
    <div class="panel-inner" :class="{ compact }">
      <div v-if="title || description || $slots.actions" class="panel-header">
        <div>
          <h2 v-if="title" class="panel-title">{{ title }}</h2>
          <p v-if="description" class="panel-description">{{ description }}</p>
        </div>
        <slot name="actions" />
      </div>
      <slot />
    </div>
  </section>
</template>
