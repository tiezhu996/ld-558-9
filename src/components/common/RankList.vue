<template>
  <div class="rank-list-wrapper">
    <ol class="rank-list">
      <li v-for="(item, index) in visibleItems" :key="item.name">
        <span class="index">{{ String(index + 1).padStart(2, '0') }}</span>
        <span class="name">{{ item.name }}</span>
        <strong>{{ item.value.toLocaleString('zh-CN') }}</strong>
        <em v-if="item.extra">{{ item.extra }}</em>
      </li>
    </ol>
    <button v-if="items.length > 10" class="toggle-btn" @click="collapsed = !collapsed">
      {{ collapsed ? '查看全部' : '收起' }}
    </button>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue';

const props = defineProps<{
  items: Array<{ name: string; value: number; extra?: string }>;
}>();

const collapsed = ref(true);

const visibleItems = computed(() =>
  collapsed.value ? props.items.slice(0, 10) : props.items
);
</script>

<style scoped lang="scss">
.rank-list-wrapper {
  display: grid;
  gap: 0;
}

.rank-list {
  display: grid;
  gap: 0.52rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

li {
  display: grid;
  grid-template-columns: 2.4rem 1fr auto auto;
  gap: 0.7rem;
  align-items: center;
  min-height: 2.5rem;
  padding: 0.5rem 0.75rem;
  background: rgba(218, 246, 213, 0.055);
  border-left: 3px solid rgba(125, 216, 125, 0.72);
}

.index {
  color: var(--gold);
  font-weight: 700;
}

.name {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

strong {
  color: var(--accent);
}

em {
  color: var(--muted);
  font-style: normal;
  font-size: 0.78rem;
}

.toggle-btn {
  width: 100%;
  margin-top: 0.52rem;
  padding: 0.5rem 0;
  background: rgba(218, 246, 213, 0.055);
  border: 1px dashed rgba(125, 216, 125, 0.3);
  border-radius: 4px;
  color: var(--accent);
  font-size: 0.82rem;
  cursor: pointer;
  transition: background 0.2s, border-color 0.2s;

  &:hover {
    background: rgba(218, 246, 213, 0.1);
    border-color: rgba(125, 216, 125, 0.5);
  }
}
</style>
