<script setup lang="ts">
import { Binary, BrainCircuit, ChartColumn, Code2, Gamepad2, LockKeyhole, Map, Network, Search, Trophy, Workflow } from '@lucide/vue'
import PixelPanel from '../../components/PixelPanel.vue'

const workflow = [
  { title: '主题小游戏', text: '先玩一个和算法主题相关的小游戏。', icon: Gamepad2, tone: 'blue' },
  { title: '流程图补全', text: '把解决问题的步骤补充完整。', icon: Workflow, tone: 'mint' },
  { title: 'Python 代码运行', text: '改一改代码，观察运行结果。', icon: Code2, tone: 'yellow' },
  { title: '挑战任务', text: '换个问题，试试刚学到的方法。', icon: Trophy, tone: 'pink' }
]

const tracks = [
  { title: '算法入门岛', icon: Map, tone: 'blue', items: ['顺序结构', '分支结构', '多分支结构', '循环结构'] },
  { title: '密码与安全岛', icon: LockKeyhole, tone: 'mint', items: ['移位密码'] },
  { title: '查找与遍历岛', icon: Search, tone: 'yellow', items: ['二分法查找', '枚举法', '遍历与递推'] },
  { title: '排序与递归岛', icon: ChartColumn, tone: 'pink', items: ['选择排序', '冒泡排序', '递归算法'] },
  { title: '规划与图岛', icon: Network, tone: 'mint', items: ['规划算法', '图论算法', '网页排名算法'] },
  { title: 'AI 算法岛', icon: BrainCircuit, tone: 'blue', items: ['决策树', '生成式 AI', '生命游戏'] }
]
</script>

<template>
  <div class="algorithm-page">
    <section class="algorithm-hero pixel-panel">
      <div class="panel-inner algorithm-hero-inner">
        <div>
          <span class="pixel-badge">
            <Binary :size="16" aria-hidden="true" />
            五年级算法岛
          </span>
          <h1>把解决问题的步骤说清楚</h1>
          <p>怎样把一排数字从小到大排好？先用卡片试一试，再把你的方法画成流程图。</p>
        </div>
        <div class="algorithm-terminal" aria-hidden="true">
          <div class="terminal-top"><span></span><span></span><span></span></div>
          <code>for step in algorithm:<br>&nbsp;&nbsp;&nbsp;&nbsp;think(step)<br>&nbsp;&nbsp;&nbsp;&nbsp;try_it()</code>
        </div>
      </div>
    </section>

    <PixelPanel title="学习流程">
      <div class="workflow-grid">
        <article v-for="item in workflow" :key="item.title" class="workflow-card" :class="'tone-' + item.tone">
          <div class="action-icon"><component :is="item.icon" :size="28" aria-hidden="true" /></div>
          <h3>{{ item.title }}</h3>
          <p>{{ item.text }}</p>
        </article>
      </div>
    </PixelPanel>

    <PixelPanel title="岛屿地图" description="这里展示课程目录，暂不开放练习。">
      <div class="algorithm-track-grid">
        <article v-for="track in tracks" :key="track.title" class="algorithm-track-card">
          <div class="track-art" :class="'tone-' + track.tone">
            <component :is="track.icon" :size="46" aria-hidden="true" />
          </div>
          <div class="track-head">
            <h3>{{ track.title }}</h3>
            <span>{{ track.items.length }} 课时</span>
          </div>
          <div class="chip-row">
            <span v-for="name in track.items" :key="name" class="chip">{{ name }}</span>
          </div>
        </article>
      </div>
    </PixelPanel>
  </div>
</template>

<style scoped>
.algorithm-page {
  display: grid;
  gap: 18px;
}

.algorithm-hero {
  background:
    linear-gradient(135deg, rgba(223, 244, 255, 0.95), rgba(255, 244, 202, 0.74)),
    #fff;
}

.algorithm-hero-inner {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(280px, 420px);
  gap: 18px;
  align-items: center;
}

.algorithm-hero h1 {
  max-width: 780px;
  margin: 14px 0 10px;
  font-size: clamp(30px, 4vw, 50px);
  font-weight: 950;
  line-height: 1.15;
  text-wrap: balance;
}

.algorithm-hero p {
  max-width: 760px;
  margin: 0;
  color: var(--muted);
  font-size: 15px;
  font-weight: 800;
  line-height: 1.65;
}

.algorithm-terminal {
  overflow: hidden;
  border: 4px solid var(--line);
  border-radius: var(--radius);
  background: #102234;
  box-shadow: var(--shadow-small);
  color: #ddfff0;
}

.terminal-top {
  display: flex;
  gap: 8px;
  padding: 10px;
  border-bottom: 3px solid var(--line);
  background: #fff;
}

.terminal-top span {
  width: 14px;
  height: 14px;
  border: 2px solid var(--line);
  border-radius: 999px;
  background: var(--yellow);
}

.terminal-top span:nth-child(2) {
  background: var(--pink);
}

.terminal-top span:nth-child(3) {
  background: var(--mint);
}

.algorithm-terminal code {
  display: block;
  padding: 18px;
  font-family: var(--mono);
  font-size: clamp(14px, 4.5vw, 18px);
  line-height: 1.7;
}

.workflow-grid,
.algorithm-track-grid {
  display: grid;
  gap: 12px;
}

.workflow-grid {
  grid-template-columns: repeat(4, minmax(0, 1fr));
}

.workflow-card,
.algorithm-track-card {
  border: 3px solid var(--line);
  border-radius: var(--radius);
  box-shadow: var(--shadow-small);
}

.workflow-card {
  min-height: 172px;
  padding: 14px;
}

.workflow-card h3,
.algorithm-track-card h3 {
  margin: 12px 0 0;
  font-size: 18px;
  font-weight: 950;
}

.workflow-card p {
  margin: 7px 0 0;
  color: var(--muted);
  font-size: 13px;
  font-weight: 800;
  line-height: 1.5;
}

.algorithm-track-grid {
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.algorithm-track-card {
  background: #fff;
  display: flex;
  min-width: 0;
  flex-direction: column;
  padding: 14px;
}

.track-art {
  display: grid;
  place-items: center;
  height: 88px;
  overflow: hidden;
  padding: 8px;
  border: 3px solid var(--line);
  border-radius: 6px;
}

.track-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
}

.track-head span {
  color: var(--muted);
  font-size: 12px;
  font-weight: 900;
}

.chip-row {
  margin-top: 12px;
}

@media (max-width: 1180px) {
  .workflow-grid,
  .algorithm-track-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 760px) {
  .algorithm-hero-inner,
  .workflow-grid,
  .algorithm-track-grid {
    grid-template-columns: 1fr;
  }
}
</style>
