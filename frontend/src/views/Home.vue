<template>
  <div class="home-container salon-shell">
    <aside class="bs-sidebar" :class="{ 'is-open': menuOpen }">
      <router-link to="/dashboard" class="bs-sidebar-logo" @click="menuOpen=false">
        <span class="logo-icon"><SalonIcon name="brand" :size="30"/></span><span class="logo-text">美容沙龙<small>BEAUTY SALON</small></span>
      </router-link>
      <div class="bs-sidebar-menu">
        <el-menu :default-active="route.path" class="el-menu-vertical" router :collapse="false" @select="menuOpen=false">
          <template v-for="group in groups" :key="group.name">
            <div class="bs-nav-label">{{ group.name }}</div>
            <el-menu-item v-for="item in group.items" :key="item.path" :index="item.path">
              <SalonIcon :name="item.icon" :size="18"/><span>{{ item.name }}</span>
            </el-menu-item>
          </template>
        </el-menu>
      </div>
      <div class="bs-sidebar-footer"><span class="footer-dot"></span> Beauty Salon · v1.0</div>
    </aside>
    <div v-if="menuOpen" class="bs-mobile-backdrop" @click="menuOpen=false"></div>
    <div class="bs-shell-main">
      <header class="bs-header">
        <div class="bs-header-breadcrumb"><button class="bs-mobile-menu bs-header-icon-btn" aria-label="打开菜单" @click="menuOpen=!menuOpen"><SalonIcon name="dashboard"/></button><span>工作台</span><span class="bs-crumb-divider">/</span><strong>{{ pageTitle }}</strong></div>
        <div class="bs-header-actions">
          <button class="bs-header-icon-btn" title="通知" aria-label="通知" @click="ElMessage.info('暂无通知入口')"><SalonIcon name="bell"/></button>
          <button class="bs-header-icon-btn" title="系统设置" aria-label="系统设置" @click="router.push('/system/store')"><SalonIcon name="gear"/></button>
          <el-dropdown>
            <div class="bs-header-user"><div class="user-avatar"><SalonIcon name="person" :size="17"/></div><span class="user-name">管理员</span><SalonIcon name="chevron" :size="15"/></div>
            <template #dropdown>
              <el-dropdown-menu>
                <el-dropdown-item @click="handleProfile"><SalonIcon name="person" :size="16"/>个人中心</el-dropdown-item>
                <el-dropdown-item @click="handleChangePassword"><SalonIcon name="shield" :size="16"/>修改密码</el-dropdown-item>
                <el-dropdown-item divided @click="handleLogout"><SalonIcon name="logout" :size="16"/>退出登录</el-dropdown-item>
              </el-dropdown-menu>
            </template>
          </el-dropdown>
        </div>
      </header>
      <main class="bs-main"><router-view/></main>
    </div>
  </div>
</template>
<script setup>
import { computed, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { ElMessage, ElMessageBox } from 'element-plus'
import Cookies from 'js-cookie'
import SalonIcon from '@/components/SalonIcon.vue'
const route=useRoute(),router=useRouter()
const menuOpen=ref(false)
// 保持既有 17 个路由，按工作流整理导航；权限仍由原后端检查。
const groups=[
 {name:'工作台',items:[{name:'首页概览',path:'/dashboard',icon:'dashboard'},{name:'预约管理',path:'/appointment',icon:'calendar'},{name:'预约看板',path:'/beautician-timeline',icon:'timeline'},{name:'客户管理',path:'/customer',icon:'customer'}]},
 {name:'门店经营',items:[{name:'服务项目',path:'/service',icon:'service'},{name:'会员卡管理',path:'/membership-card',icon:'card'},{name:'充值管理',path:'/recharge',icon:'wallet'},{name:'订单管理',path:'/order',icon:'order'},{name:'产品管理',path:'/product',icon:'product'},{name:'库存管理',path:'/inventory',icon:'stock'}]},
 {name:'人员与营销',items:[{name:'美容师管理',path:'/beautician',icon:'staff'},{name:'排班管理',path:'/schedule',icon:'clock'},{name:'活动管理',path:'/campaign',icon:'gift'},{name:'优惠券管理',path:'/coupon',icon:'ticket'}]},
 {name:'系统设置',items:[{name:'门店管理',path:'/system/store',icon:'store'},{name:'权限管理',path:'/system/permission',icon:'shield'},{name:'日志管理',path:'/system/log',icon:'log'}]}
]
const pageTitle=computed(()=>groups.flatMap(g=>g.items).find(i=>i.path===route.path)?.name || '美容沙龙管理系统')
const handleProfile=()=>ElMessage.info('个人中心功能开发中')
const handleChangePassword=()=>ElMessage.info('修改密码功能开发中')
const handleLogout=()=>ElMessageBox.confirm('确定要退出登录吗？','提示',{confirmButtonText:'确定',cancelButtonText:'取消',type:'warning'}).then(()=>{
 localStorage.removeItem('token'); Cookies.remove('beauty_salon_token',{path:'/'}); ElMessage.success('已退出登录');router.push('/login')
}).catch(()=>{})
</script>
