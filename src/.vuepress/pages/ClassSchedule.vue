<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue'
import { useRouter } from 'vue-router'
import { CourseData, customTime } from '../utils/interface.js'
import { isSameCourse } from '../utils/functions.js'

interface ScheduleConfig {
  schedules: { id: number; time: string }[]
  firstWeekBeginTime: string
  totalWeek: number
}

const scheduleConfig = ref<ScheduleConfig | null>(null)
const courseData = ref<CourseData[]>([])
const loadFailed = ref(false)
const router = useRouter()
const viewportWidth = ref(0)
const updateViewportWidth = () => {
  viewportWidth.value = window.innerWidth
}
onMounted(() => {
  updateViewportWidth()
  window.addEventListener('resize', updateViewportWidth)
})
onUnmounted(() => window.removeEventListener('resize', updateViewportWidth))

// Parse date-only configuration as a local calendar date, not UTC midnight.
const parseLocalDate = (value: string): Date => {
  const [year, month, day] = value.split('-').map(Number)
  return new Date(year, month - 1, day)
}
const calendarDay = (date: Date): number => Date.UTC(date.getFullYear(), date.getMonth(), date.getDate()) / 86400000

// 返回首页
const goHome = () => {
  router.push('/')
}

const fetchScheduleJson = async (url: string) => {
  const response = await fetch(url)
  if (!response.ok) throw new Error(`${url}: HTTP ${response.status}`)
  return response.json()
}

const loadSchedule = async () => {
  loadFailed.value = false
  try {
    const [config, courses]: [ScheduleConfig, CourseData[]] = await Promise.all([
      fetchScheduleJson('/assets/data/schedule-config.json'),
      fetchScheduleJson('/assets/data/schedule-data.json'),
    ])
    if (
      !Array.isArray(config?.schedules) ||
      typeof config.firstWeekBeginTime !== 'string' ||
      !Number.isInteger(config.totalWeek) ||
      config.totalWeek < 1 ||
      !Array.isArray(courses) ||
      !courses.every((course) => Array.isArray(course?.weekTime) && Array.isArray(course.dayTime))
    ) {
      throw new Error('课表数据格式错误')
    }

    // 两份数据都就绪后再显示课表，避免加载失败时误显示为空课表。
    courseData.value = courses
    scheduleConfig.value = config
  } catch (error) {
    console.error('课表加载失败', error)
    loadFailed.value = true
  }
}
onMounted(loadSchedule)

// 显示模式: 'current' 仅本周, 'all' 全部
const displayMode = ref<'current' | 'all'>((localStorage.getItem('schedule-display-mode') as 'current' | 'all') || 'current')
const showDropdown = ref(false)

// 当前查看的周数（用于滑动切换）
const viewWeek = ref(0) // 0 表示当前周

// 持久化显示模式
const saveDisplayMode = (mode: 'current' | 'all') => {
  localStorage.setItem('schedule-display-mode', mode)
}

// 星期名称
const weekDays = ['周一', '周二', '周三', '周四', '周五', '周六', '周日']

// 计算总节数
const totalCourses = computed(() => {
  if (!scheduleConfig.value) return 0
  return scheduleConfig.value.schedules.length
})

// 计算每节课的开始和结束时间
const courseTimes = computed(() => {
  const times: { start: string; end: string }[] = []
  if (!scheduleConfig.value) return times
  scheduleConfig.value.schedules.forEach((schedule) => {
    let start: string
    let end: string
    ;[start, end] = schedule.time.split('-')
    times.push({ start, end })
  })

  return times
})

// 计算当前周数
const currentWeek = computed(() => {
  if (!scheduleConfig.value) return 1
  const firstDay = parseLocalDate(scheduleConfig.value.firstWeekBeginTime)
  const today = new Date()
  const diffDays = calendarDay(today) - calendarDay(firstDay)
  const week = Math.floor(diffDays / 7) + 1
  return Math.max(1, Math.min(week, scheduleConfig.value.totalWeek))
})

// 实际显示的周数
const displayWeek = computed(() => {
  if (!scheduleConfig.value) return 1
  if (viewWeek.value === 0) return currentWeek.value
  return Math.max(1, Math.min(currentWeek.value + viewWeek.value, scheduleConfig.value.totalWeek))
})

// 当前查看周的日期范围
const weekDateRange = computed(() => {
  if (!scheduleConfig.value) return ''
  const firstDay = parseLocalDate(scheduleConfig.value.firstWeekBeginTime)
  const monday = new Date(firstDay)
  monday.setDate(monday.getDate() + (displayWeek.value - 1) * 7)
  const sunday = new Date(monday)
  sunday.setDate(sunday.getDate() + 6)
  const formatDate = (d: Date) => `${d.getMonth() + 1}/${d.getDate()}`
  return `${formatDate(monday)} - ${formatDate(sunday)}`
})

// 当前月份（根据显示周的周一所在月份）
const currentMonth = computed(() => {
  if (!scheduleConfig.value) return ''
  const firstDay = parseLocalDate(scheduleConfig.value.firstWeekBeginTime)
  const monday = new Date(firstDay)
  monday.setDate(monday.getDate() + (displayWeek.value - 1) * 7)
  return `${monday.getMonth() + 1}月`
})

// 过滤后的课程
const filteredCourses = computed(() => {
  if (displayMode.value === 'all') return courseData.value
  return courseData.value.filter((course) => course.weekTime.includes(displayWeek.value))
})

// 课程块信息接口
interface CourseBlock {
  course: CourseData
  startPeriod: number
  span: number
  day: number
  isActiveWeek: boolean // 当前周是否上这门课
  customTime?: customTime // 自定义时间（可选）
  customTop?: number // 自定义时间课程的像素级 top 位置
  customHeight?: number // 自定义时间课程的像素级高度
  columnIndex?: number // 重叠时所在的列索引
  columnTotal?: number // 重叠时总列数
}

// 计算课程块 (合并连续节次, 处理重叠)
const courseBlocks = computed(() => {
  const blocks: CourseBlock[] = []

  filteredCourses.value.forEach((course) => {
    const isActiveWeek = course.weekTime.includes(displayWeek.value)
    course.dayTime.forEach((dt) => {
      // 判断是自定义时间还是节次数组
      const isCustomTime = typeof dt.time === 'object' && !Array.isArray(dt.time)

      if (isCustomTime) {
        // 自定义时间课程，根据时间计算对应的节次范围
        const customTimeData = dt.time as customTime
        const { startPeriod, span, top, height } = calculateCustomTimeRange(customTimeData)
        blocks.push({
          course,
          startPeriod,
          span,
          day: dt.day,
          isActiveWeek,
          customTime: customTimeData,
          customTop: top,
          customHeight: height,
        })
      } else {
        const times = [...(dt.time as number[])].sort((a: number, b: number) => a - b)
        // 找出连续段
        let start = times[0]
        let prev = times[0]

        for (let i = 1; i < times.length; i++) {
          if (times[i] === prev + 1) {
            prev = times[i]
          } else {
            blocks.push({
              course,
              startPeriod: start,
              span: prev - start + 1,
              day: dt.day,
              isActiveWeek,
            })
            start = times[i]
            prev = times[i]
          }
        }
        blocks.push({
          course,
          startPeriod: start,
          span: prev - start + 1,
          day: dt.day,
          isActiveWeek,
        })
      }
    })
  })

  // 处理重叠：检测同一天同一节次重叠的课程，并排显示
  return resolveOverlaps(blocks)
})

// 检测并解决课程重叠，将重叠的课程并排显示
const resolveOverlaps = (blocks: CourseBlock[]): CourseBlock[] => {
  // 按天分组
  const dayGroups: Map<number, CourseBlock[]> = new Map()
  blocks.forEach((block) => {
    const day = block.day
    // Only collapse identical records at the same occurrence, not all same-name courses.
    if (
      dayGroups
        .get(day)
        ?.some(
          (existing) =>
            existing.startPeriod === block.startPeriod &&
            existing.span === block.span &&
            existing.customTime?.classBeginTime === block.customTime?.classBeginTime &&
            existing.customTime?.classEndTime === block.customTime?.classEndTime &&
            isSameCourse(existing.course, block.course)
        )
    )
      return
    if (!dayGroups.has(day)) {
      dayGroups.set(day, [])
    }
    dayGroups.get(day)!.push(block)
  })

  const result: CourseBlock[] = []

  dayGroups.forEach((dayBlocks) => {
    // 找出所有重叠的簇（互相重叠的课程组）
    const clusters: CourseBlock[][] = []
    const used = new Set<CourseBlock>()

    for (let i = 0; i < dayBlocks.length; i++) {
      if (used.has(dayBlocks[i])) continue
      const cluster: CourseBlock[] = [dayBlocks[i]]
      used.add(dayBlocks[i])

      // 找出所有与当前簇中任一课程重叠的课程
      let changed = true
      while (changed) {
        changed = false
        for (let j = 0; j < dayBlocks.length; j++) {
          if (used.has(dayBlocks[j])) continue
          const overlaps = cluster.some((b) => blocksOverlap(b, dayBlocks[j]))
          if (overlaps) {
            cluster.push(dayBlocks[j])
            used.add(dayBlocks[j])
            changed = true
          }
        }
      }

      clusters.push(cluster)
    }

    // 处理每个簇
    clusters.forEach((cluster) => {
      // Sort by start time and reuse a column once its previous course has ended.
      const sorted = [...cluster].sort((a, b) => a.startPeriod - b.startPeriod || b.span - a.span)
      const columnEnds: number[] = []
      const assigned = sorted.map((block) => {
        let columnIndex = columnEnds.findIndex((end) => end <= block.startPeriod)
        if (columnIndex === -1) columnIndex = columnEnds.length
        columnEnds[columnIndex] = block.startPeriod + block.span
        return { ...block, columnIndex }
      })
      assigned.forEach((block) => result.push({ ...block, columnTotal: columnEnds.length }))
    })
  })

  return result
}

// 判断两个课程块是否重叠
const blocksOverlap = (a: CourseBlock, b: CourseBlock): boolean => {
  if (a.day !== b.day) return false
  const aStart = a.startPeriod
  const aEnd = a.startPeriod + a.span
  const bStart = b.startPeriod
  const bEnd = b.startPeriod + b.span
  return aStart < bEnd && bStart < aEnd
}

// 根据自定义时间计算对应的节次范围
const calculateCustomTimeRange = (customTime: customTime): { startPeriod: number; span: number; top: number; height: number } => {
  if (!scheduleConfig.value || !courseTimes.value.length) {
    return { startPeriod: 1, span: 1, top: 0, height: 80 }
  }

  const parseTimeStr = (time: string) => {
    const [h, m] = time.split(':').map(Number)
    return h * 60 + m
  }

  const classBeginMinutes = parseTimeStr(customTime.classBeginTime)
  const classEndMinutes = parseTimeStr(customTime.classEndTime)

  // 计算每个节次的起始和结束分钟数
  const periodStarts = courseTimes.value.map((t) => parseTimeStr(t.start))
  const periodEnds = courseTimes.value.map((t) => parseTimeStr(t.end))

  // 获取当前行高（响应式）
  const getRowHeight = (): number => {
    const width = viewportWidth.value
    if (width <= 480) return 50
    if (width <= 768) return 60
    return 80
  }
  const getRowGap = (): number => {
    const width = viewportWidth.value
    if (width <= 480) return 1
    return 2
  }

  const ROW_HEIGHT = getRowHeight()
  const ROW_GAP = getRowGap()
  const ROW_TOTAL = ROW_HEIGHT + ROW_GAP

  // 计算 top：基于每节的起始位置 + 节内偏移
  let top = 0
  for (let i = 0; i < periodStarts.length; i++) {
    if (classBeginMinutes <= periodStarts[i]) {
      // 在当前节开始之前或正好开始
      if (i === 0) {
        top = Math.max(0, ((classBeginMinutes - periodStarts[0]) / (periodEnds[0] - periodStarts[0])) * ROW_HEIGHT)
      } else {
        // 在上一节结束和当前节开始之间（课间），吸附到当前节开始
        top = i * ROW_TOTAL
      }
      break
    }
    if (classBeginMinutes < periodEnds[i]) {
      // 在节内
      const fraction = (classBeginMinutes - periodStarts[i]) / (periodEnds[i] - periodStarts[i])
      top = i * ROW_TOTAL + fraction * ROW_HEIGHT
      break
    }
    if (i === periodStarts.length - 1) {
      // 在最后一节之后
      const fraction = (classBeginMinutes - periodStarts[i]) / (periodEnds[i] - periodStarts[i])
      top = i * ROW_TOTAL + fraction * ROW_HEIGHT
    }
  }

  // 计算 height：从 top 到结束时间的像素高度
  let bottom = 0
  for (let i = 0; i < periodStarts.length; i++) {
    if (classEndMinutes <= periodStarts[i]) {
      bottom = i * ROW_TOTAL
      break
    }
    if (classEndMinutes <= periodEnds[i]) {
      const fraction = (classEndMinutes - periodStarts[i]) / (periodEnds[i] - periodStarts[i])
      bottom = i * ROW_TOTAL + fraction * ROW_HEIGHT
      break
    }
    if (i === periodStarts.length - 1) {
      const fraction = (classEndMinutes - periodStarts[i]) / (periodEnds[i] - periodStarts[i])
      bottom = i * ROW_TOTAL + fraction * ROW_HEIGHT
    }
  }

  const height = Math.max(20, bottom - top)

  let startPeriod = 1
  let endPeriod = courseTimes.value.length

  // 找到开始节次：课程开始时间 <= 某节次结束时间
  for (let i = 0; i < courseTimes.value.length; i++) {
    const periodEndMinutes = periodEnds[i]
    if (classBeginMinutes <= periodEndMinutes) {
      startPeriod = i + 1
      break
    }
  }

  // 找到结束节次：课程结束时间 >= 某节次开始时间
  for (let i = courseTimes.value.length - 1; i >= 0; i--) {
    const periodStartMinutes = periodStarts[i]
    if (classEndMinutes >= periodStartMinutes) {
      endPeriod = i + 1
      break
    }
  }

  const span = Math.max(1, endPeriod - startPeriod + 1)
  return { startPeriod, span, top, height }
}

// 生成课程块样式
const getBlockStyle = (block: CourseBlock): Record<string, string> => {
  const baseStyle: Record<string, string> = {
    backgroundColor: block.course.displayColor,
    opacity: block.isActiveWeek ? '1' : '0.3',
    outline: block.isActiveWeek ? '2px solid rgba(255, 255, 255, 0.5)' : '3px solid rgba(39, 38, 38, 0.8)',
  }

  // 获取当前响应式 gap
  const getGap = (): number => {
    const width = viewportWidth.value
    if (width <= 480) return 1
    return 2
  }
  const gap = getGap()

  // 自定义时间课程：使用绝对定位，精确计算 top 和 height
  if (block.customTime) {
    const totalCols = block.columnTotal || 1
    const colIndex = block.columnIndex || 0
    // 列宽度 = (100% - gap * 6) / 7
    const colWidth = `(100% - ${gap * 6}px) / 7`
    // 列总偏移（含gap）= colWidth * (day-1) + gap * (day-1)
    const colOffset = `calc(${colWidth} * ${block.day - 1} + ${gap}px * ${block.day - 1})`
    // 列内块宽度 = (colWidth - gap * (totalCols-1)) / totalCols
    const blockWidth = `calc((${colWidth} - ${gap}px * ${totalCols - 1}) / ${totalCols})`
    // 列内偏移 = blockWidth * colIndex + gap * colIndex
    const innerOffset = `calc(${blockWidth} * ${colIndex} + ${gap}px * ${colIndex})`

    return {
      ...baseStyle,
      position: 'absolute',
      left: `calc(${colOffset} + ${innerOffset})`,
      width: blockWidth,
      top: `${block.customTop || 0}px`,
      height: `${block.customHeight || 80}px`,
      zIndex: block.columnTotal && block.columnTotal > 1 ? `${5 + (block.columnIndex ?? 0)}` : '1',
    }
  }

  // 普通课程：使用 grid 布局
  return {
    ...baseStyle,
    gridColumn: `${block.day}`,
    gridRow: `${block.startPeriod} / span ${block.span}`,
    ...(block.columnTotal && block.columnTotal > 1
      ? {
          width: `calc((100% - ${gap}px * ${block.columnTotal - 1}) / ${block.columnTotal})`,
          marginLeft: `calc((100% - ${gap}px * ${block.columnTotal - 1}) / ${block.columnTotal} * ${block.columnIndex} + ${gap}px * ${block.columnIndex})`,
          zIndex: `${5 + (block.columnIndex ?? 0)}`,
        }
      : {}),
  }
}

// 切换显示模式
const toggleDisplayMode = (mode: 'current' | 'all') => {
  displayMode.value = mode
  saveDisplayMode(mode)
  showDropdown.value = false
}

// 点击外部关闭下拉菜单
const handleClickOutside = () => {
  showDropdown.value = false
}

// Week changes use two one-way slides, with an unanimated reposition between them.
const touchStartX = ref(0)
const touchStartY = ref(0)
const isSwiping = ref(false)
const swipeOffset = ref(0)
const isAnimating = ref(false)
const transitionDisabled = ref(false)
const SLIDE_DURATION = 300
let slideTimer: ReturnType<typeof setTimeout> | undefined
let slideFrame: number | undefined
let slideDisposed = false

onUnmounted(() => {
  slideDisposed = true
  clearTimeout(slideTimer)
  if (slideFrame !== undefined) cancelAnimationFrame(slideFrame)
})

const resetSwipe = () => {
  if (isAnimating.value) return
  // An incomplete or unavailable gesture resets immediately, without a rebound.
  transitionDisabled.value = true
  swipeOffset.value = 0
  isSwiping.value = false
}

const changeWeek = (direction: -1 | 1) => {
  if (isAnimating.value) return
  const targetWeek = displayWeek.value + direction
  if (!scheduleConfig.value || targetWeek < 1 || targetWeek > scheduleConfig.value.totalWeek) {
    resetSwipe()
    return
  }

  isAnimating.value = true
  isSwiping.value = false
  transitionDisabled.value = false
  const distance = window.innerWidth
  swipeOffset.value = -direction * distance

  slideTimer = setTimeout(async () => {
    // Teleport the new week offscreen without animating across the viewport.
    transitionDisabled.value = true
    viewWeek.value += direction
    swipeOffset.value = direction * distance
    await nextTick()
    if (slideDisposed) return

    // Give the browser a painted frame at the entry position before enabling motion.
    slideFrame = requestAnimationFrame(() => {
      slideFrame = requestAnimationFrame(() => {
        transitionDisabled.value = false
        swipeOffset.value = 0
        slideTimer = setTimeout(() => {
          isAnimating.value = false
        }, SLIDE_DURATION)
      })
    })
  }, SLIDE_DURATION)
}

const handleTouchStart = (e: TouchEvent) => {
  if (isAnimating.value) return
  touchStartX.value = e.touches[0].clientX
  touchStartY.value = e.touches[0].clientY
  isSwiping.value = true
  transitionDisabled.value = false
  swipeOffset.value = 0
}

const handleTouchMove = (e: TouchEvent) => {
  if (!isSwiping.value || isAnimating.value) return
  const diffX = e.touches[0].clientX - touchStartX.value
  const diffY = e.touches[0].clientY - touchStartY.value
  if (Math.abs(diffY) > Math.abs(diffX)) {
    resetSwipe()
    return
  }
  const direction = diffX < 0 ? 1 : -1
  const targetWeek = displayWeek.value + direction
  if (!scheduleConfig.value || targetWeek < 1 || targetWeek > scheduleConfig.value.totalWeek) return
  swipeOffset.value = diffX * 0.4
}

const handleTouchEnd = (e: TouchEvent) => {
  if (!isSwiping.value || isAnimating.value) return
  const diffX = e.changedTouches[0].clientX - touchStartX.value
  const diffY = e.changedTouches[0].clientY - touchStartY.value
  if (Math.abs(diffX) > 50 && Math.abs(diffX) > Math.abs(diffY)) {
    changeWeek(diffX < 0 ? 1 : -1)
  } else {
    resetSwipe()
  }
}

// Keep existing button bindings: the right arrow advances, the left goes back.
const prevWeek = () => changeWeek(1)
const nextWeek = () => changeWeek(-1)

const goToCurrentWeek = () => {
  if (isAnimating.value) return
  resetSwipe()
  viewWeek.value = 0
}

// 课程详情弹窗
const selectedCourse = ref<CourseData | null>(null)
const showCopyMenu = ref(false)
const copySuccess = ref(false)
const manualCopyText = ref('')
const copyField = ref<HTMLTextAreaElement | null>(null)
let copyTimer: ReturnType<typeof setTimeout> | undefined
let copyRequest = 0

const resetCopy = () => {
  // 切换课程或再次复制时，忽略上一次尚未完成的请求。
  copyRequest++
  clearTimeout(copyTimer)
  showCopyMenu.value = false
  copySuccess.value = false
  manualCopyText.value = ''
}
onUnmounted(resetCopy)

// 格式化周数显示
const formatWeeks = (weeks: number[]): string => {
  if (!weeks.length) return ''
  const sorted = [...weeks].sort((a, b) => a - b)
  const result: string[] = []
  let start = sorted[0]
  let prev = sorted[0]

  for (let i = 1; i <= sorted.length; i++) {
    if (i < sorted.length && sorted[i] === prev + 1) {
      prev = sorted[i]
    } else {
      // 检查是否为单双周
      if (start === prev) {
        result.push(`第${start}周`)
      } else {
        // 检查是否全为奇数或全为偶数
        const range = Array.from({ length: prev - start + 1 }, (_, idx) => start + idx)
        const allOdd = range.every((w) => w % 2 === 1)
        const allEven = range.every((w) => w % 2 === 0)
        if (allOdd && prev - start >= 1) {
          result.push(`第${start}-${prev}周, 单周`)
        } else if (allEven && prev - start >= 1) {
          result.push(`第${start}-${prev}周, 双周`)
        } else {
          result.push(`第${start}-${prev}周`)
        }
      }
      if (i < sorted.length) {
        start = sorted[i]
        prev = sorted[i]
      }
    }
  }
  return result.join(', ')
}

// 格式化时间显示
const formatTimeRange = (periods: number[]): string => {
  if (!periods.length || !courseTimes.value.length) return ''
  const sorted = [...periods].sort((a, b) => a - b)
  const startPeriod = sorted[0]
  const endPeriod = sorted[sorted.length - 1]
  const startTime = courseTimes.value[startPeriod - 1]?.start || ''
  const endTime = courseTimes.value[endPeriod - 1]?.end || ''
  return `第${startPeriod}-${endPeriod}节    ${startTime}-${endTime}`
}

// 格式化自定义时间显示
const formatCustomTimeRange = (time: customTime): string => {
  return `${time.classBeginTime}-${time.classEndTime}`
}

// 打开课程详情
const openCourseDetail = (course: CourseData) => {
  resetCopy()
  selectedCourse.value = course
}

// 关闭课程详情
const closeCourseDetail = () => {
  resetCopy()
  selectedCourse.value = null
}

// 复制课程信息
const copyCourseInfo = async (type: 'name' | 'full') => {
  if (!selectedCourse.value) return
  resetCopy()
  const request = copyRequest
  const course = selectedCourse.value
  let text = ''
  if (type === 'name') {
    text = course.name
  } else {
    const lines = [
      course.name,
      `周次: ${formatWeeks(course.weekTime)}`,
      course.dayTime
        .map((dt) => {
          const dayName = weekDays[dt.day - 1] || ''
          if (typeof dt.time === 'object' && !Array.isArray(dt.time)) {
            const customTimeData = dt.time as customTime
            return `${dayName} ${formatCustomTimeRange(customTimeData)}`
          }
          return `${dayName} ${formatTimeRange(dt.time as number[])}`
        })
        .join('\n'),
      `地点: @${course.location}`,
      course.teachers?.length ? `教师: ${course.teachers.join(', ')}` : '',
      course.credit ? `学分: ${course.credit}` : '',
      course.remarks ? `备注: ${course.remarks}` : '',
    ].filter(Boolean)
    text = lines.join('\n')
  }
  try {
    await navigator.clipboard.writeText(text)
  } catch {
    if (request !== copyRequest) return
    // 部分浏览器和嵌入页面不支持剪贴板 API，保留选中的文本供手动复制。
    manualCopyText.value = text
    await nextTick()
    if (request !== copyRequest || !copyField.value) return
    copyField.value.focus()
    copyField.value.select()
    try {
      if (!document.execCommand('copy')) return
    } catch {
      return
    }
    manualCopyText.value = ''
  }

  if (request !== copyRequest) return
  copySuccess.value = true
  copyTimer = setTimeout(() => {
    copySuccess.value = false
  }, 2000)
}
</script>

<template>
  <div class="schedule-container" @click="handleClickOutside">
    <div v-if="loadFailed" class="loading" role="alert">
      课表加载失败，请稍后重试。
      <button type="button" class="retry-btn" @click="loadSchedule">重新加载</button>
    </div>
    <div v-else-if="!scheduleConfig" class="loading" role="status">加载中...</div>
    <!-- 表头 -->
    <template v-else>
      <div class="schedule-header">
        <div class="header-left">
          <div class="week-nav">
            <button class="nav-btn" @click="nextWeek" :disabled="displayWeek <= 1">
              <svg viewBox="0 0 24 24" width="16" height="16">
                <path fill="currentColor" d="M15.41 7.41L14 6l-6 6 6 6 1.41-1.41L10.83 12z" />
              </svg>
            </button>
            <span class="week-text" @click="goToCurrentWeek"> 第{{ displayWeek }}周 </span>
            <button class="nav-btn" @click="prevWeek" :disabled="displayWeek >= (scheduleConfig?.totalWeek ?? 0)">
              <svg viewBox="0 0 24 24" width="16" height="16">
                <path fill="currentColor" d="M10 6L8.59 7.41 13.17 12l-4.58 4.59L10 18l6-6z" />
              </svg>
            </button>
          </div>
          <div class="header-info">
            <span v-if="viewWeek !== 0" class="not-current-week">(非当前周)</span>
            <span class="date-text">{{ weekDateRange }}</span>
          </div>
        </div>
        <div class="header-right">
          <button class="home-btn" @click="goHome" title="返回首页">
            <svg viewBox="0 0 24 24" width="18" height="18">
              <path fill="currentColor" d="M10 20v-6h4v6h5v-8h3L12 3 2 12h3v8z" />
            </svg>
          </button>
          <div class="dropdown-wrapper">
            <button class="dropdown-btn" @click.stop="showDropdown = !showDropdown">
              <span>设置</span>
              <svg class="dropdown-arrow" :class="{ open: showDropdown }" viewBox="0 0 24 24" width="16" height="16">
                <path fill="currentColor" d="M7 10l5 5 5-5z" />
              </svg>
            </button>
            <div v-show="showDropdown" class="dropdown-menu">
              <div class="dropdown-item" :class="{ active: displayMode === 'current' }" @click="toggleDisplayMode('current')">
                仅显示本周课程
              </div>
              <div class="dropdown-item" :class="{ active: displayMode === 'all' }" @click="toggleDisplayMode('all')">显示全部课程</div>
            </div>
          </div>
        </div>
      </div>

      <!-- 课程表主体 -->
      <div class="schedule-body">
        <div class="schedule-grid">
          <!-- 星期行 -->
          <div class="grid-header">
            <div class="corner-cell">
              <span class="month-text">{{ currentMonth }}</span>
            </div>
            <div v-for="(day, index) in weekDays" :key="index" class="day-cell">
              {{ day }}
            </div>
          </div>

          <!-- 课程行 -->
          <div
            class="grid-body"
            :class="{ swiping: isSwiping, repositioning: transitionDisabled }"
            @touchstart.passive="handleTouchStart"
            @touchmove="handleTouchMove"
            @touchend="handleTouchEnd"
            @touchcancel="resetSwipe"
          >
            <!-- 左侧节数和时间列 -->
            <div class="time-column">
              <div v-for="period in totalCourses" :key="period" class="time-cell">
                <div class="period-number">{{ period }}</div>
                <div class="period-time">
                  <span>{{ courseTimes[period - 1]?.start }}</span>
                  <span>{{ courseTimes[period - 1]?.end }}</span>
                </div>
              </div>
            </div>

            <!-- 课程网格 -->
            <div class="course-grid-wrapper">
              <div class="course-grid">
                <!-- 背景网格线 -->
                <div class="grid-background">
                  <div v-for="period in totalCourses" :key="period" class="grid-row"></div>
                </div>

                <!-- 课程块 -->
                <div
                  v-for="block in courseBlocks"
                  :key="`${block.course.name}-${block.day}-${block.startPeriod}`"
                  class="course-block"
                  :class="{ overlapping: block.columnTotal && block.columnTotal > 1 }"
                  :style="getBlockStyle(block)"
                  @click.stop="openCourseDetail(block.course)"
                >
                  <div class="course-type-badge">{{ block.course.type }}</div>
                  <div class="course-name">{{ block.course.name }}</div>
                  <div v-if="block.customTime" class="course-custom-time">{{ formatCustomTimeRange(block.customTime) }}</div>
                  <div class="course-teacher">{{ block.course.teachers?.join(', ') }}</div>
                  <div class="course-location">@{{ block.course.location }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </template>

    <!-- 课程详情弹窗 -->
    <Teleport to="body">
      <Transition name="modal">
        <div v-if="selectedCourse" class="modal-overlay" @click="closeCourseDetail">
          <div class="modal-card" @click.stop>
            <div class="modal-header">
              <div class="modal-color-indicator" :style="{ backgroundColor: selectedCourse.displayColor }"></div>
              <div class="modal-course-name">
                {{ selectedCourse.weekTime.includes(displayWeek) ? `${selectedCourse.name}` : `${selectedCourse.name}(非本周)` }}
              </div>
            </div>
            <div class="modal-divider"></div>
            <div class="modal-body">
              <div class="modal-item">
                <span class="modal-icon">
                  <svg viewBox="0 0 24 24" width="16" height="16">
                    <path
                      fill="currentColor"
                      d="M19 4h-1V2h-2v2H8V2H6v2H5c-1.11 0-1.99.9-1.99 2L3 20a2 2 0 002 2h14c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 16H5V10h14v10zM9 14H7v-2h2v2zm4 0h-2v-2h2v2zm4 0h-2v-2h2v2zm-8 4H7v-2h2v2zm4 0h-2v-2h2v2zm4 0h-2v-2h2v2z"
                    />
                  </svg>
                </span>
                <span class="modal-value">{{ formatWeeks(selectedCourse.weekTime) }}</span>
              </div>
              <div class="modal-item">
                <span class="modal-icon">
                  <svg viewBox="0 0 24 24" width="16" height="16">
                    <path
                      fill="currentColor"
                      d="M11.99 2C6.47 2 2 6.48 2 12s4.47 10 9.99 10C17.52 22 22 17.52 22 12S17.52 2 11.99 2zM12 20c-4.42 0-8-3.58-8-8s3.58-8 8-8 8 3.58 8 8-3.58 8-8 8zm.5-13H11v6l5.25 3.15.75-1.23-4.5-2.67z"
                    />
                  </svg>
                </span>
                <span class="modal-value">
                  <div v-for="(dt, idx) in selectedCourse.dayTime" :key="idx">
                    {{ weekDays[dt.day - 1] }}
                    <template v-if="typeof dt.time === 'object' && !Array.isArray(dt.time)">
                      {{ formatCustomTimeRange(dt.time as customTime) }}
                    </template>
                    <template v-else>
                      {{ formatTimeRange(dt.time as number[]) }}
                    </template>
                  </div>
                </span>
              </div>
              <div class="modal-item" v-if="selectedCourse.remarks">
                <span class="modal-icon">
                  <svg viewBox="0 0 24 24" width="16" height="16">
                    <path
                      fill="currentColor"
                      d="M14 2H6c-1.1 0-1.99.9-1.99 2L4 20c0 1.1.89 2 1.99 2H18c1.1 0 2-.9 2-2V8l-6-6zm2 16H8v-2h8v2zm0-4H8v-2h8v2zm-3-5V3.5L18.5 9H13z"
                    />
                  </svg>
                </span>
                <span class="modal-value">{{ selectedCourse.remarks }}</span>
              </div>
              <div class="modal-item">
                <span class="modal-icon">
                  <svg viewBox="0 0 24 24" width="16" height="16">
                    <path
                      fill="currentColor"
                      d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"
                    />
                  </svg>
                </span>
                <span class="modal-value">@{{ selectedCourse.location }}</span>
              </div>
              <div class="modal-item" v-if="selectedCourse.teachers?.length">
                <span class="modal-icon">
                  <svg viewBox="0 0 24 24" width="16" height="16">
                    <path
                      fill="currentColor"
                      d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"
                    />
                  </svg>
                </span>
                <span class="modal-value">{{ selectedCourse.teachers.join(', ') }}</span>
              </div>
              <div class="modal-item" v-if="selectedCourse.credit">
                <span class="modal-icon">
                  <svg viewBox="0 0 24 24" width="16" height="16">
                    <path
                      fill="currentColor"
                      d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"
                    />
                  </svg>
                </span>
                <span class="modal-value">{{ selectedCourse.credit }}</span>
              </div>
              <label v-if="manualCopyText" class="manual-copy">
                自动复制失败，请手动复制以下内容：
                <textarea ref="copyField" readonly :value="manualCopyText" :rows="manualCopyText.includes('\n') ? 5 : 1"></textarea>
              </label>
            </div>
            <div class="modal-footer">
              <div class="copy-wrapper">
                <button class="btn-copy" @click="showCopyMenu = !showCopyMenu">
                  <svg viewBox="0 0 24 24" width="14" height="14">
                    <path
                      fill="currentColor"
                      d="M16 1H4c-1.1 0-2 .9-2 2v14h2V3h12V1zm3 4H8c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h11c1.1 0 2-.9 2-2V7c0-1.1-.9-2-2-2zm0 16H8V7h11v14z"
                    />
                  </svg>
                  复制
                </button>
                <div v-show="showCopyMenu" class="copy-menu">
                  <div class="copy-item" @click="copyCourseInfo('name')">复制课程名称</div>
                  <div class="copy-item" @click="copyCourseInfo('full')">复制完整课程</div>
                </div>
              </div>
              <button class="btn-confirm" @click="closeCourseDetail">确定</button>
            </div>
            <!-- 复制成功提示 -->
            <transition name="fade">
              <div v-if="copySuccess" class="copy-toast">
                <svg viewBox="0 0 24 24" width="16" height="16">
                  <path fill="currentColor" d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
                </svg>
                复制成功
              </div>
            </transition>
          </div>
        </div>
      </Transition>
    </Teleport>
  </div>
</template>

<style lang="scss" scoped>
.schedule-container {
  width: 100%;
  margin: 0 auto;
  padding: 16px;
  font-family: 'Comic', 'HYTangMeiRen', sans-serif;
  box-sizing: border-box;
}

.loading {
  text-align: center;
  padding: 40px;
  color: var(--vp-c-text-mute, #666);

  .retry-btn {
    display: block;
    margin: 12px auto 0;
    padding: 8px 16px;
    border: 1px solid var(--vp-c-divider, #e0e0e0);
    border-radius: 8px;
    background: var(--vp-c-bg-soft, #f5f5f5);
    color: var(--vp-c-text, #2c3e50);
    cursor: pointer;
  }
}

// 表头
.schedule-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  background: var(--vp-c-bg-soft, #f5f5f5);
  border-radius: 12px 12px 0 0;
  border: 1px solid color-mix(in srgb, var(--vp-c-divider, #e0e0e0) 50%, transparent);
  border-bottom: none;

  .header-left {
    display: flex;
    flex-direction: column;
    gap: 4px;

    .week-nav {
      display: flex;
      align-items: center;
      gap: 8px;

      .nav-btn {
        display: flex;
        align-items: center;
        justify-content: center;
        width: 28px;
        height: 28px;
        padding: 0;
        background: transparent;
        border: 1px solid color-mix(in srgb, var(--vp-c-divider, #e0e0e0) 50%, transparent);
        border-radius: 6px;
        cursor: pointer;
        color: var(--vp-c-text, #2c3e50);
        transition: all 0.2s;

        &:hover:not(:disabled) {
          background: var(--vp-c-bg-soft, #f5f5f5);
        }

        &:disabled {
          opacity: 0.4;
          cursor: not-allowed;
        }
      }

      .week-text {
        font-size: 18px;
        font-weight: 600;
        color: var(--vp-c-text, #2c3e50);
        cursor: pointer;
        padding: 4px 8px;
        border-radius: 6px;
        transition: background 0.2s;

        &:hover {
          background: color-mix(in srgb, var(--vp-c-accent, #19ffd5) 10%, transparent);
        }
      }
    }

    .header-info {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .not-current-week {
      font-size: 12px;
      font-weight: 400;
      color: var(--vp-c-text-mute, #666);
      margin-left: 4px;
    }

    .date-text {
      font-size: 14px;
      color: var(--vp-c-text-mute, #666);
    }
  }

  .header-right {
    display: flex;
    align-items: flex-start;
    gap: 8px;
    position: relative;

    .home-btn {
      display: flex;
      align-items: center;
      justify-content: center;
      width: 36px;
      height: 36px;
      padding: 0;
      background: var(--vp-c-bg, #fff);
      border: 1px solid color-mix(in srgb, var(--vp-c-divider, #e0e0e0) 50%, transparent);
      border-radius: 8px;
      cursor: pointer;
      color: var(--vp-c-text, #2c3e50);
      transition: all 0.2s;
      margin-top: 2px;

      &:hover {
        background: var(--vp-c-bg-soft, #f5f5f5);
      }
    }
  }
}

// 下拉按钮
.dropdown-wrapper {
  position: relative;
}

.dropdown-btn {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 8px 16px;
  background: var(--vp-c-bg, #fff);
  border: 1px solid var(--vp-c-divider, #e0e0e0);
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  color: var(--vp-c-text, #2c3e50);
  transition: all 0.2s;

  &:hover {
    background: var(--vp-c-bg-soft, #f5f5f5);
  }

  .dropdown-arrow {
    transition: transform 0.2s;

    &.open {
      transform: rotate(180deg);
    }
  }
}

// 下拉菜单
.dropdown-menu {
  position: absolute;
  top: 100%;
  right: 0;
  margin-top: 4px;
  background: var(--vp-c-bg, #fff);
  border: 1px solid var(--vp-c-divider, #e0e0e0);
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  z-index: 100;
  min-width: 160px;
  overflow: hidden;
}

.dropdown-item {
  padding: 10px 16px;
  font-size: 14px;
  color: var(--vp-c-text, #2c3e50);
  cursor: pointer;
  transition: background 0.2s;

  &:hover {
    background: var(--vp-c-bg-soft, #f5f5f5);
  }

  &.active {
    color: var(--vp-c-accent, #19ffd5);
    background: color-mix(in srgb, var(--vp-c-accent, #19ffd5) 10%, transparent);
  }
}

// 课程表主体
.schedule-body {
  border: 1px solid color-mix(in srgb, var(--vp-c-divider, #e0e0e0) 50%, transparent);
  border-radius: 0 0 12px 12px;
  overflow: hidden;
}

.schedule-grid {
  display: flex;
  flex-direction: column;
}

// 星期行
.grid-header {
  display: flex;
  background: var(--vp-c-bg-soft, #f5f5f5);
  border-bottom: 1px solid color-mix(in srgb, var(--vp-c-divider, #e0e0e0) 50%, transparent);

  .corner-cell {
    width: 64px;
    min-width: 64px;
    padding: 12px 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-right: 1px solid color-mix(in srgb, var(--vp-c-divider, #e0e0e0) 50%, transparent);
    box-sizing: border-box;

    .month-text {
      font-family: HYLeMiao, HYTangMeiRen, Comic, Courier, monospace;
      font-size: 14px;
      font-weight: 500;
      color: var(--vp-c-text, #2c3e50);
    }
  }

  .day-cell {
    flex: 1;
    padding: 12px 8px;
    text-align: center;
    font-size: 14px;
    font-weight: 500;
    font-family: HYLeMiao, HYTangMeiRen, Comic, Courier, monospace;
    color: var(--vp-c-text, #2c3e50);
    border-right: 1px solid color-mix(in srgb, var(--vp-c-divider, #e0e0e0) 50%, transparent);

    &:last-child {
      border-right: none;
    }
  }
}

// 课程网格主体
.grid-body {
  display: flex;
  position: relative;

  .course-grid-wrapper,
  .time-column {
    transform: translateX(v-bind('swipeOffset + "px"'));
    transition: transform 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  }

  // 滑动过程中禁用过渡，实现实时跟随
  &.swiping,
  &.repositioning {
    .course-grid-wrapper,
    .time-column {
      transition: none;
    }
  }
}

// 时间列
.time-column {
  width: 64px;
  min-width: 64px;
  border-right: 1px solid color-mix(in srgb, var(--vp-c-divider, #e0e0e0) 50%, transparent);
  background: var(--vp-c-bg-soft, #f5f5f5);
  z-index: 1;

  .time-cell {
    height: 80px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    border-bottom: 1px solid color-mix(in srgb, var(--vp-c-divider, #e0e0e0) 50%, transparent);
    gap: 2px;

    &:last-child {
      border-bottom: none;
    }

    .period-number {
      font-size: 14px;
      font-weight: 600;
      color: var(--vp-c-text, #2c3e50);
    }

    .period-time {
      display: flex;
      flex-direction: column;
      align-items: center;
      font-size: 10px;
      color: var(--vp-c-text-mute, #666);
      line-height: 1.2;
    }
  }
}

// 课程网格
.course-grid-wrapper {
  flex: 1;
  position: relative;
  overflow: hidden;
}

.course-grid {
  position: relative;
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  grid-template-rows: repeat(v-bind(totalCourses), 80px);
  gap: 2px;
  padding: 0 2px 2px 0;
}

// 每天列的容器，用于自定义时间课程定位
.day-column {
  position: relative;
  grid-row: 1 / -1;
}

.grid-background {
  display: contents;
  pointer-events: none;

  .grid-row {
    display: none;
  }

  display: contents;
  pointer-events: none;

  .grid-row {
    display: none;
  }
}

// 课程块
.course-block {
  border-radius: 8px;
  padding: 8px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  overflow: hidden;
  color: #fff;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  transition:
    transform 0.2s,
    box-shadow 0.2s;
  outline-offset: -2px;
  cursor: pointer;
  box-sizing: border-box;

  &:hover {
    transform: scale(1.02);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
    z-index: 10;
  }

  &.overlapping {
    padding: 4px;
    border-radius: 6px;

    .course-type-badge {
      font-size: 8px;
      padding: 1px 4px;
    }

    .course-name {
      font-size: 11px;
    }

    .course-teacher,
    .course-location,
    .course-custom-time {
      font-size: 9px;
    }

    &:hover {
      transform: scale(1.05);
      z-index: 100;
    }
  }

  .course-type-badge {
    display: inline-block;
    align-self: flex-start;
    padding: 2px 6px;
    background: rgba(255, 255, 255, 0.25);
    border-radius: 4px;
    font-size: 10px;
    font-weight: 500;
    white-space: nowrap;
  }

  .course-name {
    font-size: 13px;
    font-weight: 600;
    line-height: 1.3;
    word-break: break-all;
  }

  .course-teacher {
    font-size: 11px;
    opacity: 0.9;
  }

  .course-location {
    font-size: 11px;
    opacity: 0.9;
    margin-top: auto;
  }

  .course-custom-time {
    font-size: 11px;
    font-weight: 500;
    opacity: 0.95;
    background: rgba(255, 255, 255, 0.2);
    padding: 2px 4px;
    border-radius: 3px;
  }
}

// 暗色模式适配
[data-theme='dark'] {
  .schedule-header {
    background: var(--vp-c-bg-soft, #1b1c24);
    border-color: color-mix(in srgb, var(--vp-c-divider, #333) 50%, transparent);

    .header-left {
      .week-nav {
        .nav-btn {
          border-color: color-mix(in srgb, var(--vp-c-divider, #333) 50%, transparent);
          color: var(--vp-c-text, #e0e0e0);

          &:hover:not(:disabled) {
            background: var(--vp-c-bg-soft, #2c2c34);
          }
        }

        .week-text {
          color: var(--vp-c-text, #e0e0e0);
        }
      }
    }

    .header-right {
      .home-btn {
        border-color: color-mix(in srgb, var(--vp-c-divider, #333) 50%, transparent);
        color: var(--vp-c-text, #e0e0e0);
        background: var(--vp-c-bg, #1b1b1f);
        margin-top: 2px;

        &:hover {
          background: var(--vp-c-bg-soft, #2c2c34);
        }
      }
    }
  }

  .dropdown-btn {
    background: var(--vp-c-bg, #1b1b1f);
    border-color: var(--vp-c-divider, #333);
    color: var(--vp-c-text, #e0e0e0);

    &:hover {
      background: var(--vp-c-bg-soft, #1b1c24);
    }
  }

  .dropdown-menu {
    background: var(--vp-c-bg, #1b1b1f);
    border-color: var(--vp-c-divider, #333);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  }

  .dropdown-item {
    color: var(--vp-c-text, #e0e0e0);

    &:hover {
      background: var(--vp-c-bg-soft, #1b1c24);
    }
  }

  .schedule-body {
    border-color: color-mix(in srgb, var(--vp-c-divider, #333) 50%, transparent);
  }

  .grid-header {
    background: var(--vp-c-bg-soft, #1b1c24);
    border-color: color-mix(in srgb, var(--vp-c-divider, #333) 50%, transparent);

    .corner-cell,
    .day-cell {
      border-color: color-mix(in srgb, var(--vp-c-divider, #333) 50%, transparent);
      color: var(--vp-c-text, #e0e0e0);
    }
  }

  .time-column {
    background: var(--vp-c-bg-soft, #1b1c24);
    border-color: color-mix(in srgb, var(--vp-c-divider, #333) 50%, transparent);

    .time-cell {
      border-color: color-mix(in srgb, var(--vp-c-divider, #333) 50%, transparent);

      .period-number {
        color: var(--vp-c-text, #e0e0e0);
      }
    }
  }

  .grid-background .grid-row {
    border-color: color-mix(in srgb, var(--vp-c-divider, #333) 50%, transparent);
  }
}

// 响应式
@media (max-width: 768px) {
  .schedule-container {
    padding: 8px;
  }

  .schedule-header {
    padding: 10px 12px;

    .header-left {
      .week-nav .week-text {
        font-size: 16px;
      }
    }

    .header-right {
      .home-btn {
        width: 32px;
        height: 32px;
      }
    }
  }

  .time-column {
    width: 44px;
    min-width: 44px;

    .time-cell {
      height: 60px;

      .period-number {
        font-size: 11px;
      }

      .period-time {
        font-size: 8px;
      }
    }
  }

  .grid-header .corner-cell {
    width: 44px;
    min-width: 44px;

    .month-text {
      font-size: 12px;
      white-space: nowrap;
    }
  }

  .grid-header .day-cell {
    font-size: 12px;
    padding: 8px 2px;
  }

  .course-grid {
    grid-template-rows: repeat(v-bind(totalCourses), 60px);
    transition:
      transform 0.3s ease,
      opacity 0.3s ease;
  }

  .course-block {
    padding: 4px;
    border-radius: 6px;
    outline-width: 1px;

    &.overlapping {
      padding: 2px;
      border-radius: 4px;

      .course-type-badge {
        font-size: 7px;
        padding: 1px 2px;
      }

      .course-name {
        font-size: 9px;
      }

      .course-teacher,
      .course-location,
      .course-custom-time {
        font-size: 7px;
      }
    }

    .course-type-badge {
      font-size: 8px;
      padding: 1px 4px;
    }

    .course-name {
      font-size: 10px;
      line-height: 1.2;
    }

    .course-teacher {
      font-size: 9px;
    }

    .course-location {
      font-size: 9px;
    }

    .course-custom-time {
      font-size: 8px;
    }
  }
}

@media (max-width: 480px) {
  .schedule-container {
    padding: 4px;
  }

  .schedule-header {
    padding: 8px 10px;
    border-radius: 8px 8px 0 0;

    .header-left {
      gap: 2px;

      .week-nav .week-text {
        font-size: 14px;
      }

      .date-text {
        font-size: 12px;
      }
    }

    .header-right {
      .home-btn {
        width: 28px;
        height: 28px;
      }
    }
  }

  .dropdown-btn {
    padding: 6px 10px;
    font-size: 12px;
  }

  .time-column {
    width: 28px;
    min-width: 28px;

    .time-cell {
      height: 50px;

      .period-number {
        font-size: 10px;
      }

      .period-time {
        font-size: 7px;
      }
    }
  }

  .grid-header .corner-cell {
    width: 28px;
    min-width: 28px;

    .month-text {
      font-size: 10px;
    }
  }

  .grid-header .day-cell {
    font-size: 10px;
    padding: 6px 1px;
  }

  .course-grid {
    grid-template-rows: repeat(v-bind(totalCourses), 50px);
    gap: 1px;
    padding: 0 1px 1px 0;
    transition:
      transform 0.3s ease,
      opacity 0.3s ease;
  }

  .course-block {
    padding: 3px;
    border-radius: 4px;
    gap: 2px;

    &.overlapping {
      padding: 2px;
      border-radius: 3px;
      gap: 1px;

      .course-type-badge {
        font-size: 6px;
        padding: 0 2px;
      }

      .course-name {
        font-size: 8px;
      }

      .course-teacher,
      .course-location,
      .course-custom-time {
        font-size: 6px;
      }
    }

    .course-type-badge {
      font-size: 7px;
      padding: 1px 3px;
    }

    .course-name {
      font-size: 9px;
    }

    .course-teacher {
      font-size: 8px;
    }

    .course-location {
      font-size: 8px;
    }

    .course-custom-time {
      font-size: 7px;
    }
  }
}
</style>
