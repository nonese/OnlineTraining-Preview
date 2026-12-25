<script setup lang="ts">
import { computed, onUnmounted, ref } from 'vue'
import { ShieldCheck } from '@lucide/vue'
import Home from './pages/index.vue'
import Student from './pages/student.vue'
import Algorithms from './pages/algorithms/index.vue'

const pages = [
  { href: '#/', title: '平台首页', component: Home },
  { href: '#/student', title: '学生首页', component: Student },
  { href: '#/algorithms', title: '算法岛', component: Algorithms }
]
const hash = ref(location.hash)
const page = computed(() => pages.find(item => item.href === hash.value) ?? pages[0])

function showPage() {
  hash.value = location.hash
  document.title = page.value.title + ' · OnlineTraining'
  window.scrollTo(0, 0)
}

showPage()
window.addEventListener('hashchange', showPage)
onUnmounted(() => window.removeEventListener('hashchange', showPage))
</script>

<template>
  <header class="landing-header">
    <a href="#/" class="landing-brand">
      <span class="brand-robot"><ShieldCheck :size="26" aria-hidden="true" /></span>
      <span>
        <strong>OnlineTraining</strong>
        <small>AI 创作学习平台 · 页面预览</small>
      </span>
    </a>
    <nav class="landing-nav" aria-label="页面导航">
      <a
        v-for="item in pages" :key="item.href" class="tab-button"
        :href="item.href" :class="{ 'is-active': page === item }"
        :aria-current="page === item ? 'page' : undefined"
      >{{ item.title }}</a>
    </nav>
  </header>
  <main class="landing-main">
    <component :is="page.component" />
  </main>
</template>
