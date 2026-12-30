<template>
  <view class="page">
    <!-- Date Selection -->
    <view class="section">
      <view class="section-title">选择日期</view>
      <scroll-view scroll-x class="date-scroll">
        <view class="date-grid">
          <view 
            v-for="date in dateList" 
            :key="date.value"
            :class="['date-item', { selected: bookingStore.selectedDate === date.value }]"
            @click="selectDate(date.value)"
          >
            <view class="date-week">{{ date.week }}</view>
            <view class="date-day">{{ date.day }}</view>
          </view>
        </view>
      </scroll-view>
    </view>
    
    <!-- Time Selection -->
    <view class="section">
      <view class="section-title">选择时间</view>
      <view v-if="!bookingStore.selectedDate" class="time-hint">
        <text>请先选择日期</text>
      </view>
      <view v-else-if="slotError" class="time-hint" @click="fetchAvailableSlots(bookingStore.selectedDate)"><text>暂无法查询可预约时间，点击重试</text></view>
      <view v-else-if="!loadingSlots && !timeSlots.length" class="time-hint"><text>当天暂无可预约时间</text></view>
      <view v-else class="time-grid">
        <view 
          v-for="time in timeSlots" 
          :key="time.time"
          :class="['time-item', { 
            selected: bookingStore.selectedTime === time.time,
            disabled: !time.available
          }]"
          @click="time.available && selectTime(time.time)"
        >
          <text>{{ time.time }}</text>
          <text v-if="!time.available" class="time-unavailable">已约</text>
        </view>
      </view>
    </view>
    
    <!-- Loading -->
    <view v-if="loadingSlots" class="loading-overlay">
      <text>加载可用时间...</text>
    </view>
    
    <view class="bottom-action">
      <view class="action-info">
        <text v-if="bookingStore.selectedDate && bookingStore.selectedTime">
          {{ bookingStore.selectedDate }} {{ bookingStore.selectedTime }}
        </text>
        <text v-else>请选择日期和时间</text>
      </view>
      <button 
        class="action-btn" 
        :disabled="!bookingStore.selectedDate || !bookingStore.selectedTime"
        @click="goNext"
      >
        下一步：确认预约
      </button>
    </view>
  </view>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { useBookingStore } from '@/store'
import { getAvailableSlots } from '@/api/appointment'
import { getFutureDays } from '@/utils/datetime'

const bookingStore = useBookingStore()

const loadingSlots = ref(false)
const availableSlots = ref([])
const slotError = ref(false)
let requestGeneration = 0

// 生成日期列表（未来14天）
const dateList = getFutureDays(14)

// 后端返回的是可用时间段，不是已预约列表；仅展示真实可选项。
const timeSlots = computed(() => availableSlots.value.map(time => ({ time, available: !loadingSlots.value })))

function selectDate(date) {
  bookingStore.selectDate(date)
  bookingStore.selectTime('') // 清空已选时间
}

function selectTime(time) {
  bookingStore.selectTime(time)
}

// 日期变化时使旧响应失效，避免异步响应覆盖新日期。
watch(() => bookingStore.selectedDate, (newDate) => {
  if (newDate && bookingStore.selectedBeautician) fetchAvailableSlots(newDate)
}, { immediate: true })

async function fetchAvailableSlots(date) {
  if (!bookingStore.selectedBeautician?.id) return
  const generation = ++requestGeneration
  loadingSlots.value = true
  slotError.value = false
  availableSlots.value = []
  bookingStore.selectTime('')
  try {
    const res = await getAvailableSlots({
      beauticianId: bookingStore.selectedBeautician.id,
      date,
      serviceDuration: bookingStore.totalDuration || 60
    })
    if (generation !== requestGeneration) return
    if (!Array.isArray(res.data)) throw new Error('时间段数据不可用')
    availableSlots.value = [...new Set(res.data.filter(slot => slot.available === true || slot.available === 'true').map(slot => String(slot.startTime || '').slice(0, 5)).filter(time => /^\d{2}:\d{2}$/.test(time)))]
  } catch {
    if (generation !== requestGeneration) return
    slotError.value = true
  } finally {
    if (generation === requestGeneration) loadingSlots.value = false
  }
}

function goNext() {
  if (!loadingSlots.value && availableSlots.value.includes(bookingStore.selectedTime)) {
    uni.navigateTo({ url: '/pages/booking/confirm/index' })
  }
}
</script>

<style lang="scss" scoped>
.page {
  min-height: calc(100vh - var(--window-top, 0px) - var(--window-bottom, 0px));
  background-color: var(--bg-light);
  padding-bottom: 200rpx;
}

.section {
  padding: 20rpx;
  
  .section-title {
    font-size: 30rpx;
    font-weight: 600;
    color: var(--text-dark);
    margin-bottom: 20rpx;
  }
}

.date-scroll {
  width: 100%;
  white-space: nowrap;
}

.date-grid {
  display: inline-flex;
  gap: 16rpx;
  padding: 0 10rpx;
}

.date-item {
  width: 120rpx;
  padding: 20rpx 0;
  background: #fff;
  border-radius: 12rpx;
  text-align: center;
  
  &.selected {
    background: var(--primary);
    color: #fff;
    
    .date-week {
      color: rgba(255, 255, 255, 0.8);
    }
  }
  
  .date-week {
    font-size: 22rpx;
    color: var(--text-gray);
    margin-bottom: 8rpx;
  }
  
  .date-day {
    font-size: 28rpx;
    font-weight: 600;
  }
}

.time-hint {
  text-align: center;
  padding: 60rpx 0;
  color: var(--text-gray);
  font-size: 26rpx;
}

.time-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16rpx;
}

.time-item {
  padding: 24rpx 0;
  background: #fff;
  border-radius: 8rpx;
  text-align: center;
  font-size: 26rpx;
  position: relative;
  
  &.selected {
    background: var(--primary);
    color: #fff;
    
    .time-unavailable {
      background: rgba(255, 255, 255, 0.3);
      color: #fff;
    }
  }
  
  &.disabled {
    background: #f8f3f0;
    color: #ccc;
    
    .time-unavailable {
      display: block;
    }
  }
  
  .time-unavailable {
    display: none;
    font-size: 20rpx;
    margin-top: 4rpx;
  }
}

.loading-overlay {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: rgba(0, 0, 0, 0.7);
  color: #fff;
  padding: 24rpx 48rpx;
  border-radius: 12rpx;
  font-size: 26rpx;
  z-index: 999;
}

.bottom-action {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 20rpx 32rpx;
  padding-bottom: calc(20rpx + env(safe-area-inset-bottom));
  background: #fff;
  border-top: 1rpx solid var(--border);
  
  .action-info {
    font-size: 24rpx;
    color: var(--text-gray);
    text-align: center;
    margin-bottom: 16rpx;
  }
  
  .action-btn {
    width: 100%;
    height: 88rpx;
    line-height: 88rpx;
    background: var(--primary);
    color: #fff;
    border-radius: 44rpx;
    font-size: 30rpx;
    
    &[disabled] {
      background: #ccc;
    }
  }
}
</style>
