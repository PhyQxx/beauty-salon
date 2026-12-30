<template>
  <div class="salon-dashboard">
    <section class="salon-welcome">
      <div><span class="salon-eyebrow">BEAUTY &amp; WELLNESS</span><h1>让每一次护理更从容</h1><p>{{ dayLabel }} · 今日运营工作台</p></div>
      <div class="welcome-actions"><SalonIcon class="welcome-flower" name="brand" :size="128"/><el-button type="primary" @click="$router.push('/appointment')"><SalonIcon name="plus" :size="18"/>新建预约</el-button></div>
    </section>
    <section class="salon-stats" v-loading="loading">
      <div v-for="item in metrics" :key="item.key" class="salon-stat"><div class="salon-stat-top"><span>{{ item.label }}</span><span class="salon-stat-icon" :class="item.tone"><SalonIcon :name="item.icon" :size="21"/></span></div><strong>{{ statsOK ? item.value : '—' }}<small>{{ item.unit }}</small></strong><small>{{ statsOK?'统计接口 · 今日数据':'统计数据暂不可用' }}</small></div>
    </section>
    <section class="salon-grid primary-grid">
      <el-card class="salon-appointment" shadow="never" v-loading="appointmentsLoading">
        <template #header><div class="salon-card-header"><div><h2>今日预约</h2><p>展示今日最近查询的预约，按时间排列</p></div><el-button text type="primary" @click="$router.push('/appointment')">查看全部 <SalonIcon name="arrow" :size="16"/></el-button></div></template>
        <el-table :data="todayAppointments" size="small" :empty-text="appointmentError?'暂时无法加载预约':'今日暂无预约'">
          <el-table-column prop="appointmentTime" label="时间" width="81"><template #default="{row}">{{ String(row.startTime||row.appointmentTime||'').slice(0,5) || '—' }}</template></el-table-column>
          <el-table-column prop="customerName" label="客户" min-width="95"><template #default="{row}"><span class="salon-customer"><span class="salon-customer-avatar">{{ (row.customerName||'客').slice(0,1) }}</span>{{ row.customerName || '—' }}</span></template></el-table-column>
          <el-table-column prop="serviceItemName" label="服务项目" min-width="125" show-overflow-tooltip><template #default="{row}">{{ row.serviceItemName || row.serviceName || '—' }}</template></el-table-column>
          <el-table-column prop="beauticianName" label="美容师" min-width="86" show-overflow-tooltip/>
          <el-table-column label="状态" width="94"><template #default="{row}"><el-tag :type="statusMap[row.status]?.type || 'info'" size="small">{{ statusMap[row.status]?.label || '未知状态' }}</el-tag></template></el-table-column>
        </el-table>
      </el-card>
      <el-card class="salon-quick" shadow="never">
        <template #header><div class="salon-card-header"><h2>快捷入口</h2><span class="subtle">常用工作</span></div></template>
        <div class="salon-quick-grid"><button v-for="item in quickEntries" :key="item.path" @click="$router.push(item.path)"><SalonIcon :name="item.icon" :size="24"/><span>{{ item.label }}</span></button></div>
      </el-card>
    </section>
    <section class="salon-grid secondary-grid">
      <el-card shadow="never" class="salon-notice">
        <template #header><div class="salon-card-header"><h2>通知公告</h2><span class="subtle">功能提示</span></div></template>
        <p class="salon-no-data">暂无已接入的实时公告。可从现有功能入口查看活动、排班及优惠券。</p>
        <div v-for="item in noticeEntries" :key="item.path" class="notice-link" @click="$router.push(item.path)" role="link" tabindex="0" @keyup.enter="$router.push(item.path)"><span><SalonIcon :name="item.icon" :size="19"/></span><div><b>{{ item.label }}</b><small>{{ item.detail }}</small></div><SalonIcon name="arrow" :size="16"/></div>
      </el-card>
      <el-card shadow="never" class="salon-trend">
        <template #header><div class="salon-card-header"><div><h2>营收趋势</h2><p>历史趋势接口尚未接入</p></div><el-tag type="info" effect="plain">待接入</el-tag></div></template>
        <div class="empty-trend"><SalonIcon name="trend" :size="38"/><strong>暂无历史经营趋势</strong><span>今日实际营收请查看顶部统计，历史图表待接口接入。</span><el-button text type="primary" @click="$router.push('/order')">查看订单 <SalonIcon name="arrow" :size="16"/></el-button></div>
      </el-card>
    </section>
  </div>
</template>
<script setup>
import { computed, ref, onMounted } from 'vue'
import SalonIcon from '@/components/SalonIcon.vue'
import { getDashboardStats } from '@/api/dashboard'
import { getAppointmentList } from '@/api/appointment'
import dayjs from 'dayjs'
import 'dayjs/locale/zh-cn'
const date=dayjs()
const dayLabel=date.locale('zh-cn').format('YYYY年MM月DD日 · dddd')
const loading=ref(false),statsOK=ref(false),appointmentsLoading=ref(false),appointmentError=ref(false)
const stats=ref({ todayAppointments:0,todayOrders:0,totalCustomers:0,todayRevenue:0 })
const todayAppointments=ref([])
const formatNumber=n=>Number(n||0).toLocaleString('zh-CN',{maximumFractionDigits:2})
const metrics=computed(()=>[
 {key:'todayAppointments',label:'今日预约',value:formatNumber(stats.value.todayAppointments),unit:'笔',icon:'calendar',tone:'rose'},
 {key:'todayOrders',label:'今日订单',value:formatNumber(stats.value.todayOrders),unit:'笔',icon:'order',tone:'lavender'},
 {key:'totalCustomers',label:'客户总数',value:formatNumber(stats.value.totalCustomers),unit:'位',icon:'customer',tone:'sage'},
 {key:'todayRevenue',label:'今日营收',value:'¥'+formatNumber(stats.value.todayRevenue),unit:'',icon:'wallet',tone:'gold'}])
const quickEntries=[{label:'新建预约',path:'/appointment',icon:'plus'},{label:'新增客户',path:'/customer',icon:'customer'},{label:'发放优惠券',path:'/coupon',icon:'ticket'},{label:'排班调整',path:'/schedule',icon:'clock'},{label:'发布活动',path:'/campaign',icon:'gift'},{label:'添加服务',path:'/service',icon:'service'}]
const noticeEntries=[{label:'活动管理',detail:'查看门店营销活动',path:'/campaign',icon:'gift'},{label:'排班管理',detail:'查看美容师日程',path:'/schedule',icon:'staff'},{label:'优惠券管理',detail:'查看现有优惠券',path:'/coupon',icon:'ticket'}]
const statusMap={0:{label:'待确认',type:'warning'},1:{label:'已确认',type:'info'},2:{label:'已到店',type:'info'},3:{label:'服务中',type:''},4:{label:'已完成',type:'success'},5:{label:'已取消',type:'danger'}}
async function fetchStats(){
 loading.value=true
 try{const res=await getDashboardStats();const data=res?.data||res||{};stats.value={todayAppointments:data.todayAppointments??0,todayOrders:data.todayOrders??0,totalCustomers:data.totalCustomers??0,todayRevenue:data.todayRevenue??0};statsOK.value=true}
 catch{statsOK.value=false}finally{loading.value=false}
}
// 使用与预约列表一致的现有只读接口和筛选参数；不制造经营数据。
async function fetchToday(){
 appointmentsLoading.value=true
 try{const res=await getAppointmentList({page:1,limit:10,startDate:date.format('YYYY-MM-DD'),endDate:date.format('YYYY-MM-DD')});todayAppointments.value=[...(res?.records||res?.list||[])].sort((a,b)=>String(a.startTime||a.appointmentTime||'').localeCompare(String(b.startTime||b.appointmentTime||''))).slice(0,5)}
 catch{appointmentError.value=true;todayAppointments.value=[]}finally{appointmentsLoading.value=false}
}
onMounted(()=>{fetchStats();fetchToday()})
</script>
<style scoped>
.salon-dashboard{display:flex;flex-direction:column;gap:16px;min-width:0}.salon-welcome{min-height:112px;background:linear-gradient(105deg,#f4e3e9,#f9eee7);border:1px solid #ead7db;border-radius:16px;display:flex;align-items:center;justify-content:space-between;padding:19px 26px;gap:12px;overflow:hidden}.salon-eyebrow{color:#975168;font-weight:650;font-size:11px;letter-spacing:1px}.salon-welcome h1{font-size:28px;line-height:1.3;font-weight:720;letter-spacing:.6px;margin:6px 0}.salon-welcome p{color:var(--bs-text-regular);font-size:13px}.welcome-actions{display:flex;align-items:center;gap:20px}.welcome-flower{color:#c28c91;opacity:.55;transform:rotate(10deg);margin:-16px 0}.salon-stats{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px}.salon-stat{background:var(--bs-bg-white);border:1px solid var(--bs-border-color);border-radius:13px;padding:15px 17px;display:flex;flex-direction:column;gap:8px;min-width:0}.salon-stat-top{display:flex;align-items:center;justify-content:space-between;gap:6px;color:var(--bs-text-regular);font-size:13px}.salon-stat-icon{height:37px;width:37px;border-radius:10px;display:grid;place-items:center;background:var(--bs-primary-light);color:var(--bs-primary)}.salon-stat-icon.lavender{background:#ede8f6;color:#775b9e}.salon-stat-icon.sage{background:#e4eee5;color:#397050}.salon-stat-icon.gold{background:#f3e9db;color:#8b6739}.salon-stat strong{font-size:27px;letter-spacing:-.6px;line-height:1.25;overflow-wrap:anywhere}.salon-stat strong small{font-weight:400;font-size:12px;color:var(--bs-text-secondary);margin-left:5px}.salon-stat>small,.subtle{font-size:11px;color:var(--bs-text-secondary)}.salon-grid{display:grid;gap:15px;min-width:0;align-items:stretch}.primary-grid{grid-template-columns:minmax(0,1.8fr) minmax(0,1fr)}.secondary-grid{grid-template-columns:minmax(0,1fr) minmax(0,1.8fr)}.salon-card-header{display:flex;align-items:center;justify-content:space-between;gap:9px}.salon-card-header h2{font-size:16px;font-weight:660}.salon-card-header p{font-size:11px;color:var(--bs-text-secondary);margin-top:5px}.salon-dashboard :deep(.el-card__header){padding:15px 17px}.salon-dashboard :deep(.el-card__body){padding:9px 17px 16px}.salon-quick-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}.salon-quick-grid button{min-height:72px;padding:11px 5px;border:1px solid transparent;border-radius:9px;background:var(--bs-primary-light);color:var(--bs-primary);display:flex;align-items:center;justify-content:center;flex-direction:column;gap:6px;cursor:pointer;font-family:inherit}.salon-quick-grid button:hover{border-color:var(--bs-primary);background:var(--el-color-primary-light-8)}.salon-quick-grid button span{font-size:13px;color:var(--bs-text-primary);font-weight:600}.salon-customer{display:flex;gap:7px;align-items:center}.salon-customer-avatar{flex:none;background:var(--bs-primary-light);color:var(--bs-primary);width:25px;height:25px;border-radius:50%;display:grid;place-items:center}.salon-no-data{font-size:12px;line-height:1.65;color:var(--bs-text-secondary);padding:5px 0 8px}.notice-link{display:flex;gap:10px;align-items:center;padding:10px 0;border-bottom:1px solid var(--bs-border-color);cursor:pointer}.notice-link:last-child{border:none}.notice-link>span{width:32px;height:32px;border-radius:9px;display:grid;place-items:center;color:var(--bs-primary);background:var(--bs-primary-light)}.notice-link>div{flex:1}.notice-link b{font-size:12px}.notice-link small{display:block;color:var(--bs-text-secondary);font-size:11px;margin-top:4px}.empty-trend{min-height:180px;display:flex;flex-direction:column;justify-content:center;align-items:center;gap:10px;text-align:center;color:var(--bs-text-secondary);font-size:12px}.empty-trend .salon-icon{color:#b17b88}.empty-trend strong{color:var(--bs-text-primary);font-size:14px}
@media(max-width:1050px){.salon-stats{grid-template-columns:repeat(2,minmax(0,1fr))}.primary-grid,.secondary-grid{grid-template-columns:1fr}.welcome-flower{display:none}}@media(max-width:600px){.salon-welcome{padding:16px;flex-wrap:wrap}.salon-welcome h1{font-size:22px}.salon-stat{padding:12px}.salon-stat strong{font-size:22px}}
</style>
