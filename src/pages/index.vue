<script setup lang="ts">
import { ArrowRight, Backpack, Map, School, Sparkles } from '@lucide/vue'
import PixelPanel from '../components/PixelPanel.vue'

const quickLaunch = [
  { title: '学生首页', text: '查看今日任务和课程进度', icon: Backpack, tone: 'blue', href: '#/student' },
  { title: '五年级算法岛', text: '浏览六个学习主题和课时目录', icon: Map, tone: 'mint', href: '#/algorithms' }
]
</script>

<template>
  <section class="home-hero">
    <div class="home-copy">
      <span class="pixel-badge">
        <School :size="16" aria-hidden="true" />
        小学三至五年级 · 信息科技与人工智能
      </span>
      <h1>AI 创作学习平台</h1>
      <p>训练一个能分辨物品的模型，观察计算机怎样把数字排好队，把课堂上的发现做成自己的作品。</p>
      <div class="hero-actions">
        <a href="#/student" class="pixel-button primary hero-link">
          <Sparkles :size="20" aria-hidden="true" />
          预览学生首页
        </a>
      </div>
      <div class="paper-strip">
        <span class="chip">动手训练模型</span>
        <span class="chip">创作 AI 图片</span>
        <span class="chip">完成挑战任务</span>
      </div>
    </div>

    <PixelPanel title="快速开始" description="以下页面使用示例数据，无需登录。">
      <div class="gallery-grid">
        <a v-for="item in quickLaunch" :key="item.href" class="gallery-card" :href="item.href">
          <div class="gallery-thumb" :class="'tone-' + item.tone">
            <component :is="item.icon" :size="48" aria-hidden="true" />
          </div>
          <h3 class="action-title">{{ item.title }} <ArrowRight :size="18" aria-hidden="true" /></h3>
          <p class="action-text">{{ item.text }}</p>
        </a>
      </div>
    </PixelPanel>
  </section>
</template>
