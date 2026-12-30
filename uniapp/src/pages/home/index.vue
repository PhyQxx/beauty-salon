<template>
  <view class="salon-home">
    <view class="mobile-brand"><view class="brand-icon"><SalonIcon name="brand" :size="58"/></view><view><text class="brand-title">美悦沙龙</text><text class="brand-sub">BEAUTY SALON</text></view></view>
    <view class="mobile-hero" @click="goTo('/pages/booking/index')">
      <text class="hero-chip">专属护理</text><text class="hero-title">把美好留给自己</text><text class="hero-subtitle">温柔护理 · 专业美容体验</text><view class="hero-button"><text>立即预约</text><text>›</text></view><image class="hero-flower" src="/static/ui/brand.png" mode="aspectFit" />
    </view>
    <view class="quick-actions">
      <view v-for="item in actions" :key="item.path" class="quick-action" @click="goTo(item.path)">
        <view class="quick-action-icon"><SalonIcon :name="item.icon" :size="44"/></view><text>{{ item.label }}</text>
      </view>
    </view>
    <view class="section">
      <view class="section-header"><text>热门服务</text><view class="section-more" @click="goTo('/pages/booking/index')">更多 ›</view></view>
      <view v-if="loading" class="mobile-empty">正在加载服务…</view>
      <view v-else-if="!hotServices.length" class="mobile-empty">{{ serviceError?'暂时无法加载服务，请稍后重试':'暂无可预约的服务' }}</view>
      <scroll-view v-else scroll-x class="service-scroll" :show-scrollbar="false">
        <view class="service-row">
          <view v-for="service in hotServices" :key="service.id" class="service-card" @click="goTo('/pages/booking/index')">
            <view class="service-art"><SalonIcon :name="service.category==='facial'?'face':service.category==='body'?'leaf':'service'" :size="90"/></view>
            <view class="service-info"><text class="service-name">{{ service.name }}</text><view class="service-meta"><text class="service-price">¥{{ service.price }}</text><text class="service-duration">{{ service.duration }}分钟</text></view></view>
          </view>
        </view>
      </scroll-view>
    </view>
    <view class="section">
      <view class="section-header"><text>推荐美容师</text><view class="section-more" @click="goTo('/pages/booking/index')">更多 ›</view></view>
      <view v-if="loading" class="mobile-empty">正在加载美容师…</view>
      <view v-else-if="!topBeauticians.length" class="mobile-empty">{{ staffError?'暂时无法加载美容师':'暂无美容师' }}</view>
      <scroll-view v-else scroll-x :show-scrollbar="false"><view class="beautician-row">
        <view v-for="staff in topBeauticians" :key="staff.id" class="beautician-card" @click="goTo('/pages/booking/index')"><view class="beautician-avatar"><SalonIcon name="person" :size="46"/></view><view><text class="beautician-name">{{ staff.name }}</text><text class="beautician-level">{{ getLevelText(staff.level) }}</text></view></view>
      </view></scroll-view>
    </view>
    <view v-if="serviceError||staffError" class="retry" @click="loadData">重新加载</view>
  </view>
</template>
<script setup>
import {ref,computed,onMounted} from 'vue'
import {onShareAppMessage,onShareTimeline} from '@dcloudio/uni-app'
import SalonIcon from '@/components/salon-icon.vue'
import {getActiveServices} from '@/api/service'
import {getActiveBeauticians} from '@/api/beautician'
import {useMemberStore} from '@/store'
const memberStore=useMemberStore(),loading=ref(true),services=ref([]),beauticians=ref([]),serviceError=ref(false),staffError=ref(false)
const actions=[{label:'在线预约',path:'/pages/booking/index',icon:'calendar'},{label:'会员中心',path:'/pages/member/index',icon:'card'},{label:'优惠券',path:'/pages/coupons/index',icon:'ticket'},{label:'我的订单',path:'/pages/orders/index',icon:'order'}]
const tabPages=['/pages/home/index','/pages/booking/index','/pages/appointments/index','/pages/member/index']
const needLoginPages=['/pages/member/index','/pages/orders/index','/pages/appointments/index','/pages/coupons/index']
const hotServices=computed(()=>services.value.slice(0,6)),topBeauticians=computed(()=>beauticians.value.slice(0,4))
onShareAppMessage(()=>({title:'美悦沙龙 - 您的专业美容管家',path:'/pages/home/index'}))
onShareTimeline(()=>({title:'美悦沙龙 - 您的专业美容管家',query:'from=timeline'}))
function goTo(path){
 if(needLoginPages.includes(path)&&!memberStore.isLoggedIn){uni.navigateTo({url:'/pages/login/index'});return}
 // TabBar 页面只能通过 switchTab 导航，预约流程内页使用 navigateTo。
 if(tabPages.includes(path))uni.switchTab({url:path})
 else uni.navigateTo({url:path})
}
function getLevelText(level){return {1:'初级',2:'中级',3:'高级',4:'首席'}[level]||'技师'}
async function loadData(){
 loading.value=true;serviceError.value=false;staffError.value=false
 await Promise.all([getActiveServices().then(res=>{services.value=Array.isArray(res?.data)?res.data:[]}).catch(()=>{serviceError.value=true;services.value=[]}),getActiveBeauticians().then(res=>{beauticians.value=Array.isArray(res?.data)?res.data:[]}).catch(()=>{staffError.value=true;beauticians.value=[]})])
 loading.value=false
}
onMounted(loadData)
</script>
<style lang="scss" scoped>
.salon-home{padding:24rpx 32rpx 44rpx;background:var(--bg-light);min-height:100vh}.mobile-brand{display:flex;align-items:center;gap:15rpx;margin-bottom:23rpx}.brand-icon{height:68rpx;width:68rpx;border-radius:20rpx;background:#f4e4e8;display:flex;justify-content:center;align-items:center}.brand-title{font-size:36rpx;color:var(--text-dark);display:block;font-weight:720;line-height:1.2}.brand-sub{display:block;color:var(--text-gray);font-size:19rpx;letter-spacing:1rpx;margin-top:5rpx}.mobile-hero{min-height:320rpx;position:relative;overflow:hidden;background:linear-gradient(115deg,#f4e4e8,#f9eee7);border-radius:30rpx;padding:33rpx;display:flex;flex-direction:column;align-items:flex-start;gap:11rpx;box-sizing:border-box}.hero-chip{font-size:20rpx;color:var(--primary);background:#fffdfb;border-radius:24rpx;padding:5rpx 14rpx;font-weight:650}.hero-title{font-size:46rpx;line-height:1.25;font-weight:720;color:var(--primary);z-index:1}.hero-subtitle{font-size:23rpx;color:var(--text-regular);z-index:1}.hero-button{display:flex;align-items:center;gap:7rpx;background:var(--primary);color:white;border-radius:40rpx;padding:15rpx 24rpx;font-size:24rpx;font-weight:650;margin-top:7rpx;z-index:1}.hero-flower{width:230rpx;height:230rpx;position:absolute;right:9rpx;bottom:8rpx;opacity:.25;transform:rotate(-15deg)}
.quick-actions{display:grid;grid-template-columns:repeat(4,1fr);gap:10rpx;background:#fffdfb;border:1rpx solid var(--border);border-radius:24rpx;padding:22rpx 10rpx;margin-top:23rpx}.quick-action{display:flex;flex-direction:column;align-items:center;gap:9rpx;font-size:22rpx;font-weight:600;color:var(--text-dark)}.quick-action-icon{height:81rpx;width:81rpx;background:var(--primary-light);border-radius:23rpx;display:grid;place-items:center}.section{margin-top:28rpx}.section-header{display:flex;justify-content:space-between;align-items:center;font-size:30rpx;font-weight:680;color:var(--text-dark);margin-bottom:15rpx}.section-more{font-size:23rpx;font-weight:500;color:var(--primary)}.service-row,.beautician-row{display:flex;gap:16rpx}.service-card{flex-shrink:0;width:calc((100vw - 80rpx)/2);border:1rpx solid var(--border);border-radius:17rpx;overflow:hidden;background:#fffdfb}.service-art{height:194rpx;display:flex;align-items:center;justify-content:center;background:var(--primary-light)}.service-info{padding:19rpx}.service-name{font-size:25rpx;font-weight:650;display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.service-meta{display:flex;justify-content:space-between;align-items:center;gap:5rpx;margin-top:12rpx}.service-price{color:var(--primary);font-weight:700;font-size:30rpx}.service-duration{color:var(--text-gray);font-size:20rpx}.beautician-card{flex-shrink:0;width:calc((100vw - 80rpx)/2);display:flex;gap:12rpx;align-items:center;min-height:100rpx;background:#fffdfb;border:1rpx solid var(--border);border-radius:18rpx;padding:15rpx}.beautician-avatar{width:68rpx;height:68rpx;display:grid;place-items:center;flex-shrink:0;border-radius:50%;background:var(--primary-light)}.beautician-name{font-size:25rpx;font-weight:620;display:block}.beautician-level{font-size:20rpx;color:var(--text-gray);display:block;margin-top:5rpx}.mobile-empty,.retry{padding:26rpx;text-align:center;border:1rpx solid var(--border);border-radius:15rpx;background:#fffdfb;color:var(--text-gray);font-size:23rpx}.retry{margin-top:20rpx;color:var(--primary)}
</style>
