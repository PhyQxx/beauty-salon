<script>
export default {
  onLaunch() {
    console.log('Beauty Salon App Launch')
    this.checkLoginStatus()
  },
  onShow() {
    console.log('App Show')
  },
  onHide() {
    console.log('App Hide')
  },
  methods: {
    checkLoginStatus() {
      const token = uni.getStorageSync('token')
      if (token) {
        console.log('User is logged in')
      }
    }
  }
}
</script>

<style lang="scss">
/* 全局样式 */
page {
  background-color: #f8f3f0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  font-size: 28rpx;
  color: #352b30;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

.container {
  padding: 24rpx;
}

/* 颜色变量 */
:root, page {
  --primary: #a95d74;
  --primary-light: #f4e4e8;
  --primary-gradient: linear-gradient(135deg, #a95d74, #ca8f9f);
  --primary-gradient-soft: linear-gradient(135deg, #c58d9f, #a95d74);
  --success: #397050;
  --warning: #996320;
  --danger: #b24a57;
  --info: #4a90e2;
  --text-dark: #352b30;
  --text-regular: #62545b;
  --text-gray: #796a70;
  --text-light: #d8c5ca;
  --bg-light: #f8f3f0;
  --bg-white: #ffffff;
  --border: #eadfe0;
  --shadow-sm: 0 2rpx 8rpx rgba(0, 0, 0, 0.04);
  --shadow-md: 0 4rpx 16rpx rgba(0, 0, 0, 0.06);
  --shadow-lg: 0 8rpx 32rpx rgba(0, 0, 0, 0.08);
  --shadow-pink: 0 4rpx 16rpx rgba(232, 93, 117, 0.2);
}

/* 安全区域 */
.safe-area-bottom {
  padding-bottom: env(safe-area-inset-bottom);
}

.safe-area-top {
  padding-top: env(safe-area-inset-top);
}

/* 通用卡片 */
.card {
  background: #fffdfb;
  border: 1rpx solid var(--border);
  border-radius: 20rpx;
  padding: 28rpx;
  margin-bottom: 20rpx;
  box-shadow: var(--shadow-sm);
  transition: all 0.25s ease;
}

/* 通用标题 */
.section-title {
  font-size: 32rpx;
  font-weight: 700;
  color: var(--text-dark);
  margin-bottom: 20rpx;
}

/* 通用按钮样式 */
.btn-primary {
  background: var(--primary-gradient);
  color: #fff;
  border: none;
  border-radius: 44rpx;
  font-weight: 600;
  box-shadow: var(--shadow-pink);
  transition: all 0.25s ease;

  &:active {
    transform: scale(0.98);
    opacity: 0.9;
  }
}

.btn-default {
  background: #f8f3f0;
  color: var(--text-dark);
  border: none;
}

/* 清除按钮默认样式 */
button::after {
  border: none;
}

/* 禁止选中 */
.no-select {
  user-select: none;
}

/* 骨架屏动画 */
@keyframes shimmer {
  0% {
    background-position: -200% 0;
  }
  100% {
    background-position: 200% 0;
  }
}

.skeleton {
  background: linear-gradient(90deg, #f0f0f0 25%, #e8e8e8 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 8rpx;
}
</style>

<style>
/* ScrollView 默认 100% 宽度，统一盒模型防止内边距造成横向溢出。 */
page, view, scroll-view, button, input, textarea, uni-page-body, uni-view, uni-scroll-view { box-sizing: border-box; }
/* H5 使用窗口底部高度；小程序则为零。 */
</style>
