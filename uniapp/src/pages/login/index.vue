<template>
  <view class="page">
    <view class="header">
      <SalonIcon name="brand" :size="100"/><text class="logo">美悦沙龙</text>
      <text class="slogan">让您遇见更美的自己</text>
    </view>
    
    <view class="form"><view class="auth-notice">会员认证服务尚未接入，当前不能完成真实登录或注册。</view>
      <!-- Tab -->
      <view class="form-tabs">
        <view 
          :class="['form-tab', { active: isLogin }]"
          @click="isLogin = true"
        >登录</view>
        <view 
          :class="['form-tab', { active: !isLogin }]"
          @click="isLogin = false"
        >注册</view>
      </view>
      
      <!-- Phone -->
      <view class="input-group">
        <text class="input-label">手机号</text>
        <input 
          v-model="form.phone" 
          class="input-field" 
          type="number"
          maxlength="11"
          placeholder="请输入手机号"
        />
      </view>
      
      <!-- Password (Login only) -->
      <view v-if="isLogin" class="input-group">
        <text class="input-label">密码</text>
        <input 
          v-model="form.password" 
          class="input-field" 
          :password="!showPassword"
          placeholder="请输入密码"
        />
        <view class="input-suffix" @click="showPassword = !showPassword">
          {{ showPassword ? '隐藏' : '显示' }}
        </view>
      </view>
      
      <!-- Password (Register) -->
      <view v-if="!isLogin" class="input-group">
        <text class="input-label">设置密码</text>
        <input 
          v-model="form.password" 
          class="input-field" 
          :password="!showPassword"
          placeholder="请设置6位以上密码"
        />
      </view>
      
      <!-- Confirm Password (Register) -->
      <view v-if="!isLogin" class="input-group">
        <text class="input-label">确认密码</text>
        <input 
          v-model="form.confirmPassword" 
          class="input-field" 
          :password="!showPassword"
          placeholder="请再次输入密码"
        />
      </view>
      
      <!-- SMS Code (Register) -->
      <view v-if="!isLogin" class="input-group">
        <text class="input-label">验证码</text>
        <input 
          v-model="form.code" 
          class="input-field" 
          type="number"
          maxlength="6"
          placeholder="请输入验证码"
        />
        <view 
          :class="['input-suffix', 'code-btn', { disabled: counting }]"
          @click="sendCode"
        >
          {{ counting ? `${countdown}s` : '获取验证码' }}
        </view>
      </view>
      
      <!-- Name (Register) -->
      <view v-if="!isLogin" class="input-group">
        <text class="input-label">姓名</text>
        <input 
          v-model="form.name" 
          class="input-field" 
          placeholder="请输入您的姓名"
        />
      </view>
      
      <!-- Submit -->
      <button 
        class="submit-btn" 
        :disabled="submitting"
        @click="handleSubmit"
      >
        {{ submitting ? '处理中...' : (isLogin ? '登录' : '注册') }}
      </button>
      
      <!-- Agreement -->
      <view v-if="!isLogin" class="agreement">
        <view 
          :class="['checkbox', { checked: agreed }]"
          @click="agreed = !agreed"
        >
          <text v-if="agreed">✓</text>
        </view>
        <text class="agreement-text">
          勾选即表示同意<text class="link" @click.stop="showAgreement">《用户协议》</text>
        </text>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref, reactive } from 'vue'
import SalonIcon from '@/components/salon-icon.vue'

const isLogin = ref(true)
const showPassword = ref(false)
const agreed = ref(false)
const submitting = ref(false)
const countdown = ref(0)
const counting = ref(false)

const form = reactive({
  phone: '',
  password: '',
  confirmPassword: '',
  name: '',
  code: ''
})

let countdownTimer = null

function sendCode() {
  uni.showToast({ title: '短信验证服务尚未接入', icon: 'none' })
}

async function handleSubmit() {
  // 表单验证
  if (!form.phone || !/^1\d{10}$/.test(form.phone)) {
    uni.showToast({ title: '请输入正确的手机号', icon: 'none' })
    return
  }
  
  if (!form.password || form.password.length < 6) {
    uni.showToast({ title: '密码至少6位', icon: 'none' })
    return
  }
  
  if (!isLogin.value) {
    // 注册验证
    if (form.password !== form.confirmPassword) {
      uni.showToast({ title: '两次密码不一致', icon: 'none' })
      return
    }
    
    if (!agreed.value) {
      uni.showToast({ title: '请同意用户协议', icon: 'none' })
      return
    }
    
    if (!form.code) {
      uni.showToast({ title: '请输入验证码', icon: 'none' })
      return
    }
    
    if (!form.name) {
      uni.showToast({ title: '请输入姓名', icon: 'none' })
      return
    }
  }
  
  submitting.value = true
  
  try {
    if (isLogin.value) {
      await handleLogin()
    } else {
      await handleRegister()
    }
  } finally {
    submitting.value = false
  }
}

async function handleLogin() {
  uni.showToast({ title: '会员登录服务尚未接入', icon: 'none' })
}

async function handleRegister() {
  uni.showToast({ title: '会员注册服务尚未接入', icon: 'none' })
}

function showAgreement() {
  uni.showModal({
    title: '用户协议',
    content: '正式用户协议尚未发布，请联系门店。',
    showCancel: false
  })
}

// 清理倒计时
import { onUnmounted } from 'vue'
onUnmounted(() => {
  if (countdownTimer) {
    clearInterval(countdownTimer)
  }
})
</script>

<style lang="scss" scoped>
.page {
  min-height: calc(100vh - var(--window-top, 0px) - var(--window-bottom, 0px));
  background: linear-gradient(180deg, var(--primary-light) 0%, #fff 50%);
  padding: 60rpx 40rpx;
}

.header {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 80rpx;
  
  .logo {
    font-size: 56rpx;
    font-weight: 700;
    color: var(--primary);
    margin-bottom: 16rpx;
  }
  
  .slogan {
    font-size: 28rpx;
    color: var(--text-gray);
  }
}

.form {
  background: #fff;
  border-radius: 24rpx;
  padding: 40rpx 32rpx;
  box-shadow: 0 4rpx 24rpx rgba(0, 0, 0, 0.08);
  
  .form-tabs {
    display: flex;
    margin-bottom: 40rpx;
    
    .form-tab {
      flex: 1;
      text-align: center;
      padding: 16rpx 0;
      font-size: 32rpx;
      color: var(--text-gray);
      border-bottom: 4rpx solid transparent;
      
      &.active {
        color: var(--primary);
        border-bottom-color: var(--primary);
      }
    }
  }
}

.input-group {
  margin-bottom: 32rpx;
  position: relative;
  
  .input-label {
    display: block;
    font-size: 26rpx;
    color: var(--text-gray);
    margin-bottom: 12rpx;
  }
  
  .input-field {
    width: 100%;
    height: 88rpx;
    padding: 0 24rpx;
    border: 2rpx solid var(--border);
    border-radius: 12rpx;
    font-size: 28rpx;
    box-sizing: border-box;
  }
  
  .input-suffix {
    position: absolute;
    right: 24rpx;
    bottom: 24rpx;
    font-size: 32rpx;
    
    &.code-btn {
      font-size: 24rpx;
      color: var(--primary);
      padding: 8rpx 16rpx;
      border: 2rpx solid var(--primary);
      border-radius: 8rpx;
      
      &.disabled {
        color: var(--text-gray);
        border-color: var(--text-gray);
      }
    }
  }
}

.submit-btn {
  width: 100%;
  height: 96rpx;
  line-height: 96rpx;
  background: var(--primary);
  color: #fff;
  border-radius: 48rpx;
  font-size: 32rpx;
  margin-top: 20rpx;
  
  &[disabled] {
    background: #ccc;
  }
}

.agreement {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 32rpx;
  
  .checkbox {
    width: 36rpx;
    height: 36rpx;
    border: 2rpx solid var(--border);
    border-radius: 6rpx;
    margin-right: 12rpx;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 24rpx;
    color: #fff;
    
    &.checked {
      background: var(--primary);
      border-color: var(--primary);
    }
  }
  
  .agreement-text {
    font-size: 24rpx;
    color: var(--text-gray);
    
    .link {
      color: var(--primary);
    }
  }
}

.auth-notice{padding:20rpx;margin-bottom:18rpx;border-radius:14rpx;background:var(--primary-light);color:var(--text-regular);font-size:23rpx;line-height:1.65}
</style>
