<script setup lang="ts">
import { ArrowRight, Bot, ChartColumn, ClipboardCheck, Image, Languages, Mic, Palette, ScanFace, School } from '@lucide/vue'
import PixelPanel from '../components/PixelPanel.vue'

const aiCourses = [
  { title: '图像分类', text: 'AI 看图学本领', progress: 60, icon: Image, tone: 'blue' },
  { title: '人脸识别', text: '认识有趣的你', progress: 45, icon: ScanFace, tone: 'mint' },
  { title: '机器翻译', text: '跨越语言的桥梁', progress: 30, icon: Languages, tone: 'yellow' },
  { title: '语音识别', text: '让 AI 听懂你', progress: 50, icon: Mic, tone: 'blue' },
  { title: '生成式人工智能绘画', text: '创作无限可能', progress: 35, icon: Palette, tone: 'pink' }
]
</script>

<template>
  <div class="student-dashboard-page">
    <section class="student-hero-card pixel-panel">
      <div class="panel-inner student-hero-inner">
        <div class="student-hero-copy">
          <span class="pixel-badge"><School :size="16" aria-hidden="true" />五年级 · 示例班级</span>
          <h1>欢迎回来，同学！</h1>
          <p>今天还有一个任务，去算法岛看看怎样让数字排好队。</p>
        </div>
        <div class="student-robot-bubble">
          <div>
            <strong>继续加油</strong>
            <span>今天也会有新收获！</span>
          </div>
          <Bot :size="42" aria-hidden="true" />
        </div>
      </div>
    </section>

    <div class="student-focus-grid">
      <PixelPanel title="今日学习任务" description="示例班级的任务进度">
        <div class="task-count-card tone-blue">
          <ClipboardCheck :size="34" aria-hidden="true" />
          <div>
            <span>已完成任务</span>
            <strong>2 / 3</strong>
            <div class="pixel-progress" aria-hidden="true"><span style="width: 66.67%"></span></div>
          </div>
        </div>
      </PixelPanel>

      <PixelPanel title="继续学习" description="五年级算法岛 · 排序与递归">
        <div class="continue-learning-card">
          <div class="continue-icon"><ChartColumn :size="24" aria-hidden="true" /></div>
          <div>
            <h3>让数字排好队</h3>
            <p>观察相邻的两张数字卡，想一想什么时候需要交换它们。</p>
          </div>
          <a class="pixel-button primary" href="#/algorithms">
            查看算法岛 <ArrowRight :size="17" aria-hidden="true" />
          </a>
        </div>
      </PixelPanel>
    </div>

    <PixelPanel title="AI 学习乐园" description="课程进度为示例，仅供预览。">
      <div class="learning-card-grid">
        <article v-for="course in aiCourses" :key="course.title" class="learning-card">
          <div class="gallery-thumb" :class="'tone-' + course.tone">
            <component :is="course.icon" :size="36" aria-hidden="true" />
          </div>
          <h3>{{ course.title }}</h3>
          <p>{{ course.text }}</p>
          <div class="card-foot">进度 {{ course.progress }}%</div>
          <div class="pixel-progress" aria-hidden="true">
            <span :style="{ width: course.progress + '%' }"></span>
          </div>
        </article>
      </div>
    </PixelPanel>
  </div>
</template>

<style scoped>
.student-dashboard-page {
  display: grid;
  gap: 18px;
}

.student-hero-card {
  background:
    linear-gradient(135deg, rgba(223, 244, 255, 0.95), rgba(255, 244, 202, 0.72)),
    #fff;
}

.student-hero-inner {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(240px, 320px);
  align-items: center;
  gap: 18px;
}

.student-hero-copy h1 {
  margin: 14px 0 8px;
  font-size: clamp(30px, 4vw, 48px);
  font-weight: 950;
  line-height: 1.04;
}

.student-hero-copy p {
  max-width: 720px;
  margin: 0;
  color: var(--muted);
  font-size: 15px;
  font-weight: 800;
  line-height: 1.65;
}

.student-robot-bubble {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 58px;
  gap: 12px;
  align-items: center;
  padding: 12px;
  border: 3px solid var(--line);
  border-radius: var(--radius);
  background: #fff;
  box-shadow: var(--shadow-small);
}

.student-robot-bubble strong,
.student-robot-bubble span {
  display: block;
}

.student-robot-bubble strong {
  font-size: 16px;
  font-weight: 950;
}

.student-robot-bubble span {
  margin-top: 3px;
  color: var(--muted);
  font-size: 12px;
  font-weight: 850;
}

.student-robot-bubble > svg {
  color: var(--blue-deep);
}

.student-focus-grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1.4fr);
  gap: 18px;
}

.task-count-card,
.continue-learning-card,
.learning-card {
  border: 3px solid var(--line);
  border-radius: var(--radius);
  background: #fff;
  box-shadow: var(--shadow-small);
}

.task-count-card {
  display: grid;
  grid-template-columns: 58px minmax(0, 1fr);
  gap: 12px;
  align-items: center;
  padding: 12px;
}

.task-count-card > svg {
  padding: 10px;
  border: 3px solid var(--line);
  border-radius: 8px;
  background: var(--blue);
  color: #fff;
  box-sizing: content-box;
}

.task-count-card span,
.card-foot {
  color: var(--muted);
  font-size: 12px;
  font-weight: 900;
}

.task-count-card strong {
  display: block;
  margin-top: 4px;
  font-size: 34px;
  font-weight: 950;
}

.continue-learning-card {
  display: grid;
  grid-template-columns: 58px minmax(0, 1fr) auto;
  gap: 12px;
  align-items: center;
  padding: 14px;
}

.continue-icon {
  display: grid;
  place-items: center;
  width: 58px;
  height: 58px;
  border: 3px solid var(--line);
  border-radius: 8px;
  background: var(--yellow);
  color: var(--ink);
}

.continue-learning-card h3,
.learning-card h3 {
  margin: 0;
  font-size: 18px;
  font-weight: 950;
}

.continue-learning-card p,
.learning-card p {
  margin: 5px 0 0;
  color: var(--muted);
  font-size: 13px;
  font-weight: 800;
  line-height: 1.45;
}

.learning-card-grid {
  display: grid;
  gap: 12px;
  grid-template-columns: repeat(5, minmax(0, 1fr));
}

.learning-card {
  display: flex;
  min-width: 0;
  flex-direction: column;
  padding: 12px;
}

.learning-card .gallery-thumb {
  height: 88px;
}

.card-foot {
  display: flex;
  justify-content: space-between;
  gap: 8px;
  margin-top: auto;
  padding-top: 12px;
}

.pixel-progress {
  height: 10px;
  margin-top: 8px;
  overflow: hidden;
  border: 2px solid var(--line);
  border-radius: 999px;
  background: #fff;
}

.pixel-progress span {
  display: block;
  height: 100%;
  border-right: 2px solid var(--line);
  background: var(--blue);
}

@media (max-width: 1160px) {
  .learning-card-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}

@media (max-width: 980px) {
  .student-hero-inner,
  .student-focus-grid {
    grid-template-columns: 1fr;
  }

  .learning-card-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .learning-card-grid {
    grid-template-columns: 1fr;
  }

  .continue-learning-card {
    grid-template-columns: 58px minmax(0, 1fr);
  }

  .continue-learning-card .pixel-button {
    grid-column: 1 / -1;
  }
}
</style>
