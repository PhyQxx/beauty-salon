<script setup>
import { computed } from 'vue'
const props = defineProps({ name: { type: String, required: true }, size: { type: [Number,String], default: 20 } })
// 图标仅来自编译时白名单资源，不接收外部 SVG 内容。
const icons = import.meta.glob('../assets/icons/*.svg', { eager: true, as: 'raw' })
const svg = computed(() => icons['../assets/icons/' + props.name + '.svg'] || '')
</script>
<template>
  <span class="salon-icon" aria-hidden="true" :style="{width: size+'px', height: size+'px'}" v-html="svg"></span>
</template>
<style scoped>
.salon-icon{display:inline-flex;align-items:center;justify-content:center;flex-shrink:0;vertical-align:middle}
.salon-icon :deep(svg){width:100%;height:100%;display:block}
</style>
