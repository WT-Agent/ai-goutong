<template>
  <section class="nomads-showcase-section">
    <div class="showcase-header">
      <div class="header-left">
        <h2 class="showcase-title">高情商沟通实战模版库 (Nomads Showcase)</h2>
        <p class="showcase-subtitle">精选职场与人际高频沟通场景，点击“一键套用”生成精准话术与策略</p>
      </div>
      <span class="showcase-badge">已收录 {{ showcaseItems.length }} 个沟通范本</span>
    </div>

    <div class="showcase-grid">
      <div 
        v-for="item in showcaseItems" 
        :key="item.id" 
        class="glass-card showcase-card"
      >
        <div class="card-header">
          <span class="scenario-tag">{{ item.tag }}</span>
          <span class="usage-count">{{ item.usageCount }} 次应用</span>
        </div>

        <div class="card-content">
          <h3 class="item-title">{{ item.title }}</h3>
          <p class="item-prompt">“{{ item.prompt }}”</p>
        </div>

        <div class="card-action">
          <button class="apply-btn" @click="applyTemplate(item)">
            <span>一键套用</span>
            <svg class="arrow-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="5" y1="12" x2="19" y2="12"></line>
              <polyline points="12 5 19 12 12 19"></polyline>
            </svg>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue';

const props = defineProps<{
  appTitle?: string;
}>();

const emit = defineEmits<{
  (e: 'apply-template', payload: { 
    prompt: string; 
    communicationType?: string;
    targetPerson?: string;
    toneMode?: string;
  }): void;
}>();

export interface ShowcaseItem {
  id: string;
  tag: string;
  title: string;
  prompt: string;
  communicationType: string;
  targetPerson: string;
  toneMode: string;
  usageCount: string;
}

const showcaseItems = computed<ShowcaseItem[]>(() => [
  {
    id: 'goutong-1',
    tag: '向上汇报',
    title: '申请加薪与职级晋升',
    prompt: '在公司入职满两年，带队完成核心项目增长30%，希望向直属领导正式提出加薪15%及晋升高级经理的诉求，如何有理有据地沟通？',
    communicationType: '职场向上汇报与加薪资源申请',
    targetPerson: '直属领导上司',
    toneMode: '尊重体贴委婉',
    usageCount: '38.2k'
  },
  {
    id: 'goutong-2',
    tag: '跨部门协作',
    title: '打破踢皮球与推诿僵局',
    prompt: '产品上线遇到跨部门研发与数据分析人员互相推诿数据接口责任，如何高情商梳理责任链条并推动项目按时交付？',
    communicationType: '跨部门协作推进与推诿解套',
    targetPerson: '同级跨部门同事',
    toneMode: '坚定明确原则',
    usageCount: '42.5k'
  },
  {
    id: 'goutong-3',
    tag: '优雅拒绝',
    title: '拒绝同事临时帮忙顶班',
    prompt: '同部门同事经常在周末前夕临时找我帮忙顶班值班，我已经连续帮忙三次，这次周末有个人安排，如何委婉且坚定地拒绝？',
    communicationType: '优雅拒绝不合理工作与借钱',
    targetPerson: '同级跨部门同事',
    toneMode: '坚定明确原则',
    usageCount: '29.7k'
  },
  {
    id: 'goutong-4',
    tag: '客户危机',
    title: '安抚愤怒客户退款诉求',
    prompt: '客户因软件系统偶尔闪退强烈要求退全款并威胁在行业群投诉，如何快速安抚情绪、给出专业补偿方案并保住合作？',
    communicationType: '客户投诉安抚与危机公关沟通',
    targetPerson: '重要客户合作方',
    toneMode: '诚恳谦逊请教',
    usageCount: '35.1k'
  },
  {
    id: 'goutong-5',
    tag: '下属管理',
    title: '下属绩效低效批评与激励',
    prompt: '新入职员工连续两周交付质量不达标，如何采用 SBI 反馈模式（情境-行为-影响）进行绩效谈话，既指出问题又不打击积极性？',
    communicationType: '职场向上汇报与加薪资源申请',
    targetPerson: '下属员工',
    toneMode: '尊重体贴委婉',
    usageCount: '21.8k'
  },
  {
    id: 'goutong-6',
    tag: '人际边界',
    title: '拒绝亲戚借钱与风险担保',
    prompt: '远房亲戚想要借款10万元用于个人高风险投资并希望我做担保，如何不伤家族和气地优雅拒绝？',
    communicationType: '优雅拒绝不合理工作与借钱',
    targetPerson: '重要客户合作方',
    toneMode: '坚定明确原则',
    usageCount: '31.4k'
  }
]);

function applyTemplate(item: ShowcaseItem) {
  emit('apply-template', {
    prompt: item.prompt,
    communicationType: item.communicationType,
    targetPerson: item.targetPerson,
    toneMode: item.toneMode
  });
}
</script>

<style scoped>
.nomads-showcase-section {
  margin-top: 2rem;
  width: 100%;
}

.showcase-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 1.25rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid var(--card-border);
}

.showcase-title {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--text-primary);
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.showcase-subtitle {
  font-size: 0.825rem;
  color: var(--text-secondary);
  margin-top: 0.25rem;
}

.showcase-badge {
  font-size: 0.75rem;
  color: #a5b4fc;
  background: rgba(99, 102, 241, 0.12);
  border: 1px solid rgba(99, 102, 241, 0.25);
  padding: 4px 10px;
  border-radius: 20px;
}

.showcase-grid {
  display: grid;
  grid-template-columns: repeat(1, 1fr);
  gap: 1.25rem;
}

@media (min-width: 640px) {
  .showcase-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .showcase-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.showcase-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
  padding: 1.25rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid var(--card-border);
  border-radius: 14px;
  transition: all 0.25s ease;
}

.showcase-card:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(99, 102, 241, 0.4);
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.scenario-tag {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 3px 8px;
  border-radius: 6px;
  background: rgba(168, 85, 247, 0.15);
  color: #c084fc;
  border: 1px solid rgba(168, 85, 247, 0.3);
}

.usage-count {
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.card-content {
  margin-bottom: 1rem;
  flex: 1;
}

.item-title {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 0.4rem;
}

.item-prompt {
  font-size: 0.825rem;
  color: var(--text-secondary);
  line-height: 1.45;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  font-style: italic;
}

.card-action {
  padding-top: 0.75rem;
  border-top: 1px solid rgba(255, 255, 255, 0.04);
}

.apply-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 0.5rem 1rem;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 8px;
  color: #a5b4fc;
  font-size: 0.825rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.showcase-card:hover .apply-btn {
  background: var(--primary-gradient);
  border-color: transparent;
  color: white;
}

.arrow-icon {
  width: 14px;
  height: 14px;
  transition: transform 0.2s ease;
}

.apply-btn:hover .arrow-icon {
  transform: translateX(3px);
}
</style>
