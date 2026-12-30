<script setup>
defineProps({ name: { type:String, required:true }, size:{type:[Number,String],default:44} })
</script>
<template>
  <image class="salon-mobile-icon" :src="'/static/ui/'+name+'.png'" :style="{width:size+'rpx',height:size+'rpx'}" mode="aspectFit" aria-hidden="true"/>
</template>
<style scoped>
.salon-mobile-icon{display:inline-block;vertical-align:middle;flex-shrink:0}
</style>
