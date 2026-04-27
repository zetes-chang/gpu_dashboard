<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, reactive, ref, watch } from 'vue'
import * as echarts from 'echarts'
import {
  Activity,
  Bell,
  Boxes,
  ChevronDown,
  CircleDollarSign,
  ClipboardList,
  Cpu,
  Expand,
  Focus,
  Gauge,
  Home,
  Image as ImageIcon,
  Network,
  Play,
  RefreshCw,
  Settings,
  ShieldAlert,
  UserRound,
  Zap
} from 'lucide-vue-next'

const backgroundMode = ref('image')
const activeNav = ref('总览')
const activeCluster = ref('Shanghai-A')
const selectedStatus = ref('all')
const activeMetric = ref('realtime')
const trendRange = ref('24小时')
const trendMetric = ref('算力使用率')
const selectedTask = ref(0)
const selectedResourceType = ref('NVIDIA A100 40GB')
const alertCount = ref(12)
const focusMode = ref(true)
const immersiveMode = ref(false)
const viewMode3d = ref(false)
const isRefreshing = ref(false)
const currentTime = ref('')
const historyTaskTotal = ref(12600)

const chartRefs = {
  resource: ref(null),
  cardUsage: ref(null),
  coreTrend: ref(null),
  realtimeGauge: ref(null),
  historyGauge: ref(null),
  usageTrend: ref(null),
  taskStatus: ref(null)
}

const charts = new Map()
let timer = 0
let rowTimer = 0
let clockTimer = 0
let refreshTimeout = 0
let resizeObserver

const navItems = [
  { label: '总览', icon: Home },
  { label: '集群管理', icon: Network },
  { label: '任务管理', icon: ClipboardList },
  { label: '监控告警', icon: ShieldAlert },
  { label: '账单中心', icon: CircleDollarSign },
  { label: '系统设置', icon: Settings }
]

const clusterData = reactive({
  'Shanghai-A': { realtime: 85.52, allocated: 58.35, idle: 27.17, running: 132, queue: 32, load: 72 },
  'Beijing-B': { realtime: 78.46, allocated: 54.2, idle: 24.26, running: 104, queue: 18, load: 63 },
  'Shenzhen-C': { realtime: 91.18, allocated: 64.03, idle: 27.15, running: 158, queue: 41, load: 81 },
  'Hangzhou-D': { realtime: 69.34, allocated: 46.9, idle: 22.44, running: 86, queue: 21, load: 55 }
})

const clusters = [
  { id: 'Shanghai-A', label: 'Shanghai-A', top: '22%', left: '60%' },
  { id: 'Beijing-B', label: 'Beijing-B', top: '54%', left: '10%' },
  { id: 'Shenzhen-C', label: 'Shenzhen-C', top: '55%', right: '2%' },
  { id: 'Hangzhou-D', label: 'Hangzhou-D', bottom: '15%', left: '38%' }
]

const trendMetricOptions = ['算力使用率', 'GPU 使用率', '排队压力']

const sceneViewClass = computed(() => `view-${activeCluster.value.toLowerCase().replace(/[^a-z0-9]+/g, '-')}`)

const coreCurrent = computed(() => {
  const load = Math.round(clusterData[activeCluster.value].load)
  return [
    { label: 'GPU', value: load, color: 'green' },
    { label: 'CPU', value: Math.round(load * 0.62), color: 'blue' },
    { label: '显存', value: Math.round(load * 0.4), color: 'purple' }
  ]
})

const metricCards = computed(() => {
  const item = clusterData[activeCluster.value]
  return [
    { id: 'realtime', icon: Zap, label: '实时算力 (FP16)', value: item.realtime.toFixed(2), unit: 'PFLOPS', delta: '3.2%', trend: 'up' },
    { id: 'allocated', icon: Cpu, label: '分配算力', value: item.allocated.toFixed(2), unit: 'PFLOPS', delta: '2.1%', trend: 'up' },
    { id: 'idle', icon: Activity, label: '空闲算力', value: item.idle.toFixed(2), unit: 'PFLOPS', delta: '5.4%', trend: 'up', accent: true },
    { id: 'running', icon: Play, label: '任务运行中', value: item.running, unit: '', delta: '8', trend: 'up', compact: true },
    { id: 'queue', icon: ClipboardList, label: '排队任务', value: item.queue, unit: '', delta: '2', trend: 'down', compact: true },
    { id: 'load', icon: Gauge, label: '集群负载', value: `${Math.round(item.load)}%`, unit: '', delta: '1.6%', trend: 'up', compact: true }
  ]
})

const activeMetricCard = computed(() => metricCards.value.find((card) => card.id === activeMetric.value) || metricCards.value[0])

const taskRows = [
  { name: '大模型训练任务-0821', user: 'zhangwei', cards: 64, time: '02:35:42', status: '运行中' },
  { name: '图像生成任务-0519', user: 'liyuan', cards: 32, time: '01:42:18', status: '运行中' },
  { name: '科学计算任务-0730', user: 'wangqi', cards: 48, time: '03:12:56', status: '运行中' },
  { name: '推荐算法训练-0412', user: 'chenxin', cards: 16, time: '00:58:33', status: '运行中' },
  { name: '语音识别任务-0520', user: 'liuyang', cards: 24, time: '01:15:09', status: '排队中' },
  { name: '自动驾驶训练-0601', user: 'sunlei', cards: 64, time: '02:22:47', status: '运行中' },
  { name: '视频生成任务-0602', user: 'huangjie', cards: 32, time: '01:33:21', status: '排队中' },
  { name: '蛋白质结构预测-0525', user: 'zhoumin', cards: 16, time: '00:45:32', status: '运行中' },
  { name: '金融风控建模-0511', user: 'tianyu', cards: 8, time: '00:20:11', status: '排队中' },
  { name: '自然语言处理-0603', user: 'xuhao', cards: 32, time: '01:08:55', status: '运行中' }
]

const filteredTasks = computed(() => {
  if (selectedStatus.value === 'all') return taskRows
  return taskRows.filter((row) => row.status === selectedStatus.value)
})

const resourceRows = reactive([
  { type: 'NVIDIA A100 40GB', cards: 256, usage: 72, avg: 65 },
  { type: 'NVIDIA H100 80GB', cards: 128, usage: 64, avg: 53 },
  { type: 'NVIDIA A800 80GB', cards: 64, usage: 60, avg: 48 },
  { type: 'NVIDIA L40S 46GB', cards: 64, usage: 55, avg: 42 },
  { type: '国产加速卡 64GB', cards: 180, usage: 47, avg: 37 }
])

const taskStatusLegend = computed(() => {
  const active = clusterData[activeCluster.value]
  const completed = Math.max(18, Math.round(active.running * 0.16))
  const failed = Math.max(4, Math.round(active.queue * 0.12))
  const items = [
    { label: '运行中', value: active.running, color: '#2563ff' },
    { label: '排队中', value: active.queue, color: '#f6a928' },
    { label: '已完成', value: completed, color: '#43c66b' },
    { label: '失败', value: failed, color: '#ef453e' }
  ]
  const total = items.reduce((sum, item) => sum + item.value, 0)
  return items.map((item) => ({
    ...item,
    percent: `${Math.round((item.value / total) * 100)}%`
  }))
})

function clamp(value, min, max) {
  return Math.max(min, Math.min(max, value))
}

function timeLabels(length, startHour = 0, totalHours = 24) {
  return Array.from({ length }, (_, index) => {
    if (startHour === 0 && totalHours === 24 && index === length - 1) return '24:00'
    const minutes = Math.round(startHour * 60 + (totalHours * 60 * index) / Math.max(1, length - 1))
    const hour = Math.floor(minutes / 60) % 24
    const minute = minutes % 60
    return `${String(hour).padStart(2, '0')}:${String(minute).padStart(2, '0')}`
  })
}

function labelInterval(labels) {
  const step = Math.max(1, Math.ceil(labels.length / 6))
  return (index) => index === 0 || index === labels.length - 1 || index % step === 0
}

function initChart(name, option) {
  const el = chartRefs[name].value
  if (!el) return
  const chart = charts.get(name) || echarts.init(el, null, { renderer: 'canvas' })
  chart.setOption(option, true)
  charts.set(name, chart)
}

function updateCharts() {
  const active = clusterData[activeCluster.value]
  const realtimeTasks = active.running + active.queue
  const historyValue = Math.round(historyTaskTotal.value / 100) / 10
  initChart('resource', resourceOption())
  initChart('cardUsage', usagePieOption())
  initChart('coreTrend', coreTrendOption(active.load))
  initChart('realtimeGauge', gaugeOption(realtimeTasks, 1000, '#7ef2ff', `占比 ${((realtimeTasks / 1000) * 100).toFixed(1)}%`))
  initChart('historyGauge', gaugeOption(historyTaskTotal.value, 20000, '#246dff', `占比 ${((historyTaskTotal.value / 20000) * 100).toFixed(1)}%`, `${historyValue}K`))
  initChart('usageTrend', usageTrendOption(active))
  initChart('taskStatus', taskStatusOption())
}

function resourceOption() {
  return {
    color: ['#2563ff', '#18c7c5', '#f0aa27'],
    series: [{
      type: 'pie',
      radius: ['62%', '78%'],
      center: ['44%', '52%'],
      avoidLabelOverlap: true,
      label: { show: false },
      labelLine: { show: false },
      data: [
        { value: 680, name: 'NVIDIA A100' },
        { value: 420, name: 'NVIDIA H800' },
        { value: 180, name: '国产卡' }
      ]
    }]
  }
}

function usagePieOption() {
  return {
    color: ['#54d36a', '#617887'],
    series: [{
      type: 'pie',
      radius: ['0%', '70%'],
      center: ['46%', '52%'],
      startAngle: 90,
      label: { show: false },
      data: [{ value: 872 }, { value: 408 }]
    }]
  }
}

function coreTrendOption(load) {
  const gpu = [64, 72, 78, 75, 86, 73, 84, 77, 90, 79, 70, 82, 71, 76, 68, 79, 73, 82, 88, 76, 92, 84, 78, 95, Math.round(load)]
  const cpu = [36, 42, 46, 40, 54, 49, 56, 47, 59, 48, 44, 52, 43, 36, 45, 40, 51, 47, 62, 50, 54, 49, 55, 58, Math.round(load * 0.62)]
  const mem = [18, 24, 29, 23, 34, 30, 33, 28, 31, 29, 22, 17, 21, 24, 17, 16, 26, 24, 39, 25, 30, 28, 34, 31, Math.round(load * 0.4)]
  const labels = timeLabels(gpu.length, 14, 24)
  return lineOption(labels, [
    { name: 'GPU', data: gpu, color: '#42db78' },
    { name: 'CPU', data: cpu, color: '#2c7dff' },
    { name: '显存', data: mem, color: '#8a5bff' }
  ], { top: 12, right: 8, bottom: 18, left: 6, containLabel: true })
}

function usageTrendOption(active) {
  const load = Math.round(active.load)
  const basePoints = trendRange.value === '12小时'
    ? [60, 65, 62, 72, 69, 78, 85, 81, 76, 71, 72, 68, load]
    : [58, 63, 61, 70, 66, 75, 71, 86, 82, 80, 73, 68, 70, 63, 66, 78, 86, 74, 65, 59, 63, 72, 83, 78, load]
  const latest = trendMetric.value === '排队压力'
    ? Math.round((active.queue / Math.max(1, active.running + active.queue)) * 100)
    : trendMetric.value === 'GPU 使用率'
      ? Math.round(clamp(active.load + 7, 0, 100))
      : Math.round(active.load)
  const offset = trendMetric.value === '排队压力' ? -38 : trendMetric.value === 'GPU 使用率' ? 7 : 0
  const points = basePoints.map((point, index) => (
    index === basePoints.length - 1
      ? latest
      : Math.round(clamp(point + offset + Math.sin(index * 0.8) * 3, 0, 100))
  ))
  const labels = timeLabels(points.length, 0, trendRange.value === '12小时' ? 12 : 24)
  return {
    color: ['#4d82ff'],
    grid: { top: 18, right: 12, bottom: 18, left: 4, containLabel: true },
    tooltip: {
      trigger: 'axis',
      axisPointer: { type: 'line', lineStyle: { color: '#37b6ff', width: 1 } },
      backgroundColor: 'rgba(5, 16, 34, .92)',
      borderColor: '#1f72d6',
      textStyle: { color: '#dce9ff' },
      formatter: (params) => [
        params[0]?.axisValue || '',
        ...params.map((item) => `${item.marker}${item.seriesName || trendMetric.value}: ${item.value}%`)
      ].join('<br/>')
    },
    xAxis: {
      type: 'category',
      boundaryGap: false,
      data: labels,
      axisLine: { lineStyle: { color: '#24517a' } },
      axisTick: { show: false },
      axisLabel: { color: '#9fb0c8', interval: labelInterval(labels) }
    },
    yAxis: {
      type: 'value',
      min: 0,
      max: 100,
      axisLabel: { color: '#9fb0c8', formatter: '{value}%' },
      splitLine: { lineStyle: { color: 'rgba(73, 126, 173, .18)' } }
    },
    series: [{
      type: 'line',
      name: trendMetric.value,
      smooth: true,
      symbol: 'none',
      lineStyle: { width: 2 },
      areaStyle: {
        color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
          { offset: 0, color: 'rgba(37, 99, 255, .42)' },
          { offset: 1, color: 'rgba(37, 99, 255, .05)' }
        ])
      },
      data: points
    }]
  }
}

function lineOption(labels, series, grid) {
  return {
    grid,
    tooltip: {
      trigger: 'axis',
      axisPointer: { type: 'line', lineStyle: { color: '#37b6ff', width: 1 } },
      backgroundColor: 'rgba(4, 16, 33, .94)',
      borderColor: '#1f72d6',
      textStyle: { color: '#dce9ff' },
      formatter: (params) => [
        params[0]?.axisValue || '',
        ...params.map((item) => `${item.marker}${item.seriesName}: ${item.value}%`)
      ].join('<br/>')
    },
    xAxis: {
      type: 'category',
      boundaryGap: false,
      data: labels,
      axisLine: { lineStyle: { color: '#24517a' } },
      axisTick: { show: false },
      axisLabel: { color: '#9fb0c8', interval: labelInterval(labels) }
    },
    yAxis: {
      type: 'value',
      min: 0,
      max: 100,
      axisLabel: { color: '#9fb0c8', formatter: '{value}%' },
      splitLine: { lineStyle: { color: 'rgba(73, 126, 173, .2)' } }
    },
    series: series.map((item) => ({
      name: item.name,
      type: 'line',
      smooth: true,
      symbol: 'none',
      lineStyle: { width: 2, color: item.color },
      data: item.data
    }))
  }
}

function gaugeOption(value, max, color, detail, displayValue = value) {
  return {
    series: [{
      type: 'gauge',
      min: 0,
      max,
      startAngle: 210,
      endAngle: -30,
      radius: '95%',
      center: ['50%', '62%'],
      progress: { show: true, width: 11, roundCap: true, itemStyle: { color } },
      axisLine: { lineStyle: { width: 11, color: [[1, 'rgba(72, 109, 145, .25)']] } },
      axisTick: { distance: -16, length: 5, lineStyle: { color: '#315a85' } },
      splitLine: { distance: -18, length: 10, lineStyle: { color: '#47729b' } },
      axisLabel: { show: false },
      pointer: { show: false },
      anchor: { show: false },
      title: { show: false },
      detail: {
        valueAnimation: true,
        offsetCenter: [0, '-2%'],
        color: '#e7f0ff',
        fontSize: 28,
        fontWeight: 500,
        formatter: () => `{value|${displayValue}}\n{note|${detail}}`,
        rich: {
          value: { fontSize: 30, color: '#e7f0ff', lineHeight: 34 },
          note: { fontSize: 12, color, lineHeight: 20 }
        }
      },
      data: [{ value }]
    }]
  }
}

function taskStatusOption() {
  const items = taskStatusLegend.value
  const total = items.reduce((sum, item) => sum + item.value, 0)
  return {
    color: items.map((item) => item.color),
    graphic: {
      elements: [{
        type: 'text',
        left: '33%',
        top: '43%',
        style: {
          text: `${total}\n总任务`,
          fill: '#eaf4ff',
          fontSize: 20,
          lineHeight: 26,
          textAlign: 'center'
        }
      }]
    },
    series: [{
      type: 'pie',
      radius: ['54%', '72%'],
      center: ['41%', '53%'],
      label: { show: false },
      labelLine: { show: false },
      data: items.map((item) => ({ value: item.value, name: item.label }))
    }]
  }
}

function selectCluster(id) {
  activeCluster.value = id
}

function selectMetric(id) {
  activeMetric.value = id
}

function setStatus(status) {
  selectedStatus.value = selectedStatus.value === status ? 'all' : status
  selectedTask.value = 0
}

function cycleTrendMetric() {
  const currentIndex = trendMetricOptions.indexOf(trendMetric.value)
  trendMetric.value = trendMetricOptions[(currentIndex + 1) % trendMetricOptions.length]
}

function selectResource(row) {
  selectedResourceType.value = row.type
  activeMetric.value = 'load'
}

function updateLiveTime() {
  currentTime.value = new Intl.DateTimeFormat('zh-CN', {
    hour12: false,
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit'
  }).format(new Date()).replace(/\//g, '-')
}

function mutateCluster(item, intensity = 1) {
  item.realtime = clamp(item.realtime + (Math.random() - 0.46) * 1.8 * intensity, 62, 96)
  item.allocated = clamp(item.allocated + (Math.random() - 0.48) * 1.2 * intensity, 42, item.realtime - 7)
  item.idle = Math.max(5, item.realtime - item.allocated)
  item.running = Math.round(clamp(item.running + Math.round((Math.random() - 0.43) * 5 * intensity), 72, 180))
  item.queue = Math.round(clamp(item.queue + Math.round((Math.random() - 0.52) * 4 * intensity), 8, 56))
  item.load = clamp(item.load + (Math.random() - 0.5) * 4 * intensity, 48, 92)
}

function mutateResourceRows(intensity = 1) {
  resourceRows.forEach((row) => {
    row.usage = Math.round(clamp(row.usage + (Math.random() - 0.45) * 4 * intensity, 36, 88))
    row.avg = Math.round(clamp(row.avg * 0.82 + row.usage * 0.18 + (Math.random() - 0.5) * 2, 30, 82))
  })
}

function triggerRefresh() {
  window.clearTimeout(refreshTimeout)
  isRefreshing.value = true
  mutateCluster(clusterData[activeCluster.value], 1.5)
  mutateResourceRows(1.2)
  historyTaskTotal.value = Math.min(20000, historyTaskTotal.value + Math.round(6 + Math.random() * 18))
  alertCount.value = Math.min(18, alertCount.value + 1)
  updateLiveTime()
  updateCharts()
  refreshTimeout = window.setTimeout(() => {
    isRefreshing.value = false
  }, 720)
}

function acknowledgeAlert() {
  alertCount.value = Math.max(0, alertCount.value - 1)
}

function resizeCharts() {
  charts.forEach((chart) => chart.resize())
}

watch([activeCluster, trendRange, trendMetric], () => nextTick(updateCharts))

onMounted(() => {
  updateLiveTime()
  nextTick(() => {
    updateCharts()
    resizeObserver = new ResizeObserver(() => resizeCharts())
    Object.values(chartRefs).forEach((item) => {
      if (item.value) resizeObserver.observe(item.value)
    })
    requestAnimationFrame(resizeCharts)
  })
  window.addEventListener('resize', resizeCharts)
  timer = window.setInterval(() => {
    mutateCluster(clusterData[activeCluster.value])
    mutateResourceRows()
    historyTaskTotal.value = Math.min(20000, historyTaskTotal.value + Math.round(2 + Math.random() * 9))
    if (Math.random() > 0.62) alertCount.value = Math.min(18, alertCount.value + 1)
    updateCharts()
  }, 4200)
  rowTimer = window.setInterval(() => {
    const rows = filteredTasks.value.length || 1
    selectedTask.value = (selectedTask.value + 1) % rows
  }, 2600)
  clockTimer = window.setInterval(updateLiveTime, 1000)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', resizeCharts)
  window.clearInterval(timer)
  window.clearInterval(rowTimer)
  window.clearInterval(clockTimer)
  window.clearTimeout(refreshTimeout)
  resizeObserver?.disconnect()
  charts.forEach((chart) => chart.dispose())
})
</script>

<template>
  <main class="dashboard-shell">
    <div class="media-backdrop" aria-hidden="true">
      <img v-if="backgroundMode === 'image'" :class="sceneViewClass" src="/assets/dark-bg.png" alt="" />
      <video v-else :class="sceneViewClass" src="/assets/background-video.mp4" autoplay muted loop playsinline />
    </div>

    <header class="topbar">
      <div class="brand">
        <div class="brand-mark"><Boxes :size="28" /></div>
        <div>
          <div class="brand-title">GPU SCHEDULER</div>
          <div class="brand-sub">算力调度系统 <span>v2.6.0</span></div>
        </div>
      </div>

      <nav class="nav-tabs" aria-label="主导航">
        <button
          v-for="item in navItems"
          :key="item.label"
          :class="{ active: activeNav === item.label }"
          @click="activeNav = item.label"
        >
          <component :is="item.icon" :size="17" />
          <span>{{ item.label }}</span>
        </button>
      </nav>

      <div class="top-actions">
        <div class="mode-switch" aria-label="背景模式">
          <button :class="{ active: backgroundMode === 'image' }" @click="backgroundMode = 'image'">
            <ImageIcon :size="15" />
            图片
          </button>
          <button :class="{ active: backgroundMode === 'video' }" @click="backgroundMode = 'video'">
            <Play :size="15" />
            视频
          </button>
        </div>
        <button class="icon-button alert-btn" :class="{ active: alertCount > 9 }" aria-label="通知" @click="acknowledgeAlert">
          <Bell :size="20" />
          <b v-if="alertCount" :key="alertCount">{{ alertCount }}</b>
        </button>
        <button class="user-chip">
          <UserRound :size="17" />
          <span>admin</span>
          <ChevronDown :size="15" />
        </button>
      </div>
    </header>

    <section class="dashboard-grid">
      <aside class="left-column">
        <section class="panel resource-panel">
          <h2>资源总量</h2>
          <div class="split-chart">
            <div class="chart-box large" :ref="chartRefs.resource"></div>
            <div class="donut-center">
              <span>总卡数</span>
              <strong>1,280</strong>
              <em>↑ 2.5%<br />较昨日</em>
            </div>
            <div class="legend-list">
              <div><i class="blue"></i><span>NVIDIA A100</span><strong>680</strong><em>(53.1%)</em></div>
              <div><i class="cyan"></i><span>NVIDIA H800</span><strong>420</strong><em>(32.8%)</em></div>
              <div><i class="orange"></i><span>国产卡</span><strong>180</strong><em>(14.1%)</em></div>
            </div>
          </div>
        </section>

        <section class="panel small-panel">
          <h2>卡使用率</h2>
          <div class="split-chart usage-layout">
            <div class="chart-box pie" :ref="chartRefs.cardUsage"></div>
            <div class="legend-list slim">
              <div><i class="green"></i><span>已使用</span><strong>872</strong><em>(68.2%)</em></div>
              <div><i class="muted"></i><span>空闲</span><strong>408</strong><em>(31.8%)</em></div>
            </div>
          </div>
        </section>

        <section class="panel trend-panel">
          <div class="panel-head">
            <h2>核心资源平均使用率 <span>（近 24h）</span></h2>
          </div>
          <div class="mini-legend">
            <span><i class="green"></i>GPU</span>
            <span><i class="blue"></i>CPU</span>
            <span><i class="purple"></i>显存</span>
          </div>
          <div class="current-values" aria-label="当前资源使用率">
            <span v-for="item in coreCurrent" :key="item.label">
              <i :class="item.color"></i>{{ item.label }} <b>{{ item.value }}%</b>
            </span>
          </div>
          <div class="chart-box line" :ref="chartRefs.coreTrend"></div>
        </section>

        <section class="gauge-row">
          <div class="panel gauge-card">
            <h2>实时任务数量</h2>
            <div class="chart-box gauge" :ref="chartRefs.realtimeGauge"></div>
            <div class="gauge-scale"><span>0</span><span>1,000</span></div>
          </div>
          <div class="panel gauge-card">
            <h2>历史累计任务数量</h2>
            <div class="chart-box gauge" :ref="chartRefs.historyGauge"></div>
            <div class="gauge-scale"><span>0</span><span>20K</span></div>
          </div>
        </section>

        <section class="panel health-panel">
          <h2>集群健康度</h2>
          <div class="health-body">
            <div class="shield">✚</div>
            <div class="health-score">
              <strong>92</strong>
              <span>健康分</span>
            </div>
            <div class="health-lines">
              <span><i class="green"></i>运行中 <b>4</b></span>
              <span><i class="blue"></i>警告 <b>1</b></span>
              <span><i class="red"></i>故障 <b>0</b></span>
            </div>
          </div>
        </section>

        <section class="status-strip">
          <span>更新时间：{{ currentTime }}</span>
          <i></i>
          <span>自动刷新（60s）</span>
        </section>
      </aside>

      <section :class="['main-stage', { 'is-focus': focusMode, 'is-immersive': immersiveMode, 'is-3d': viewMode3d }]">
        <div class="stage-head">
          <div class="stage-title-row">
            <h1>集群算力可视化 <span>ⓘ</span></h1>
            <div class="live-focus">
              <Activity :size="15" />
              <span>{{ activeMetricCard.label }}</span>
            </div>
          </div>
          <div class="metric-cards">
            <button
              v-for="card in metricCards"
              :key="card.label"
              type="button"
              :class="['metric-card', { accent: card.accent, compact: card.compact, active: activeMetric === card.id }]"
              :aria-pressed="activeMetric === card.id"
              @click="selectMetric(card.id)"
            >
              <div class="metric-card-head">
                <component :is="card.icon" :size="16" />
                <span>{{ card.label }}</span>
              </div>
              <strong class="metric-value" :key="`${card.id}-${card.value}`">{{ card.value }} <em>{{ card.unit }}</em></strong>
              <small>较昨日 <b :class="card.trend"> {{ card.trend === 'up' ? '↑' : '↓' }} {{ card.delta }}</b></small>
            </button>
          </div>
        </div>

        <div class="stage-scene">
          <button
            v-for="item in clusters"
            :key="item.id"
            :class="['cluster-tag', { active: activeCluster === item.id }]"
            :style="{ top: item.top, left: item.left, right: item.right, bottom: item.bottom }"
            @click="selectCluster(item.id)"
          >
            {{ item.label }}
          </button>

          <div class="stage-toolbar">
            <button :class="{ active: isRefreshing }" title="刷新" @click="triggerRefresh">
              <RefreshCw :class="{ spinning: isRefreshing }" :size="18" />
            </button>
            <button :class="{ active: viewMode3d }" title="3D 视图" @click="viewMode3d = !viewMode3d">3D</button>
            <button :class="{ active: focusMode }" title="聚焦" @click="focusMode = !focusMode"><Focus :size="18" /></button>
            <button :class="{ active: immersiveMode }" title="全屏" @click="immersiveMode = !immersiveMode"><Expand :size="18" /></button>
          </div>
        </div>

        <div class="usage-band">
          <span>使用率</span>
          <b><i class="green"></i>0% - 25%</b>
          <b><i class="cyan"></i>25% - 50%</b>
          <b><i class="blue"></i>50% - 75%</b>
          <b><i class="orange"></i>75% - 100%</b>
        </div>
      </section>

      <aside class="right-column">
        <section class="panel usage-trend-panel">
          <div class="panel-head">
            <h2>资源使用趋势</h2>
            <div class="select-row">
              <button @click="cycleTrendMetric"><span>{{ trendMetric }}</span><ChevronDown :size="14" /></button>
              <button @click="trendRange = trendRange === '24小时' ? '12小时' : '24小时'">
                <span>{{ trendRange }}</span><ChevronDown :size="14" />
              </button>
            </div>
          </div>
          <div class="chart-box usage-trend" :ref="chartRefs.usageTrend"></div>
        </section>

        <section class="panel task-status-panel">
          <h2>任务状态</h2>
          <div class="task-flex">
            <div class="chart-box task-donut" :ref="chartRefs.taskStatus"></div>
            <div class="status-legend">
              <button
                v-for="item in taskStatusLegend"
                :key="item.label"
                :class="{ active: selectedStatus === item.label }"
                :style="{ '--legend-color': item.color }"
                @click="setStatus(item.label)"
              >
                <i :style="{ background: item.color }"></i>
                <span>{{ item.label }}</span>
                <strong>{{ item.value }}</strong>
                <em>({{ item.percent }})</em>
              </button>
            </div>
          </div>
        </section>

        <section class="panel resource-table">
          <h2>资源类型分布</h2>
          <table>
            <thead>
              <tr>
                <th>资源类型</th>
                <th>卡数</th>
                <th>使用率</th>
                <th>平均负载</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="row in resourceRows"
                :key="row.type"
                :class="{ selected: selectedResourceType === row.type }"
                @click="selectResource(row)"
              >
                <td>{{ row.type }}</td>
                <td>{{ row.cards }}</td>
                <td><span class="bar"><i :style="{ width: row.usage + '%' }"></i></span>{{ row.usage }}%</td>
                <td>{{ row.avg }}%</td>
              </tr>
            </tbody>
          </table>
        </section>

        <section class="panel task-table">
          <div class="panel-head inline">
            <h2>当前任务清单 <span>（Top 10）</span></h2>
            <button>更多 ></button>
          </div>
          <table>
            <thead>
              <tr>
                <th>任务名称</th>
                <th>用户</th>
                <th>占用卡数</th>
                <th>运行时长</th>
                <th>状态</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="(row, index) in filteredTasks"
                :key="row.name"
                :class="{ selected: selectedTask === index }"
                @click="selectedTask = index"
              >
                <td>{{ row.name }}</td>
                <td>{{ row.user }}</td>
                <td>{{ row.cards }}</td>
                <td>{{ row.time }}</td>
                <td :class="row.status === '运行中' ? 'running' : 'queue'">{{ row.status }}</td>
              </tr>
              <tr v-if="filteredTasks.length === 0" class="empty-row">
                <td colspan="5">当前筛选暂无任务</td>
              </tr>
            </tbody>
          </table>
        </section>
      </aside>
    </section>
  </main>
</template>
