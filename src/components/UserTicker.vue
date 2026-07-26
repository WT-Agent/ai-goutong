<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[生成成功]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  { text: '用户 138****9281 成功生成了 [向领导申请加薪与职级晋升] 沟通方案' },
  { text: '用户 159****4021 成功生成了 [跨部门推诿责任巧妙破局] 话术' },
  { text: '用户 186****3105 成功生成了 [优雅拒绝同事借钱与顶班] 委婉范本' },
  { text: '用户 137****6812 成功生成了 [安抚愤怒客户与危机公关] 沟通提纲' },
  { text: '用户 173****5594 成功生成了 [下属绩效谈话与激励反馈] 对话脚本' },
]);
</script>
