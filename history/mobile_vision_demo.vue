<template>
  <div class="mobile-demo-page">
    <header class="page-header">
      <div>
        <p class="eyebrow">BlueDot Edge AI Demo</p>
        <h1>工业视觉识别演示</h1>
      </div>
      <span class="status-dot">演示版</span>
    </header>

    <section class="model-switch-card">
      <div class="section-title">选择识别模型</div>
      <div class="model-tabs">
        <button
          v-for="item in modelOptions"
          :key="item.value"
          class="model-tab"
          :class="{ active: currentModel === item.value }"
          @click="switchModel(item.value)"
        >
          <span class="model-icon">{{ item.icon }}</span>
          <span>{{ item.label }}</span>
        </button>
      </div>

      <div class="model-desc">
        <h3>{{ currentModelConfig.title }}</h3>
        <p>{{ currentModelConfig.desc }}</p>
      </div>
    </section>

    <section class="camera-card">
      <div class="section-title">拍照上传</div>

      <label class="upload-box" for="imageInput">
        <template v-if="previewUrl">
          <img :src="previewUrl" alt="preview" class="preview-image" />
          <div class="reupload-mask">点击重新拍照 / 选择图片</div>
        </template>
        <template v-else>
          <div class="upload-placeholder">
            <div class="camera-icon">📷</div>
            <p>点击拍照或选择图片</p>
            <span>建议使用手机后置摄像头，保持目标清晰完整</span>
          </div>
        </template>
      </label>

      <input
        id="imageInput"
        ref="fileInputRef"
        class="hidden-input"
        type="file"
        accept="image/*"
        capture="environment"
        @change="handleFileChange"
      />

      <button class="primary-button" :disabled="!selectedFile || loading" @click="submitRecognition">
        <span v-if="loading" class="loading-dot"></span>
        {{ loading ? '识别中...' : `开始${currentModelConfig.buttonText}` }}
      </button>
    </section>

    <section v-if="errorMessage" class="error-card">
      {{ errorMessage }}
    </section>

    <section v-if="result" class="result-card">
      <div class="result-header">
        <div>
          <p class="eyebrow">Recognition Result</p>
          <h2>识别结果</h2>
        </div>
        <span class="result-badge" :class="resultBadgeClass">{{ resultStatusText }}</span>
      </div>

      <div v-if="currentModel === 'rebar_straightness'" class="result-content">
        <div class="metric-grid">
          <div class="metric-item">
            <span>判定结果</span>
            <strong>{{ result.isStraight ? '钢筋基本直线' : '钢筋存在弯曲/偏移' }}</strong>
          </div>
          <div class="metric-item">
            <span>偏移量</span>
            <strong>{{ formatValue(result.offset, 'mm') }}</strong>
          </div>
          <div class="metric-item">
            <span>置信度</span>
            <strong>{{ formatPercent(result.confidence) }}</strong>
          </div>
          <div class="metric-item">
            <span>处理耗时</span>
            <strong>{{ formatValue(result.costTime, 'ms') }}</strong>
          </div>
        </div>
        <p class="result-summary">{{ result.summary || '系统已完成钢筋直线度识别，可用于现场快速判断是否存在明显弯曲、偏移或不合格风险。' }}</p>
      </div>

      <div v-else class="result-content">
        <div class="meter-value-box">
          <span>仪表读数</span>
          <strong>{{ result.reading || '--' }}</strong>
          <em>{{ result.unit || '' }}</em>
        </div>
        <div class="metric-grid">
          <div class="metric-item">
            <span>仪表类型</span>
            <strong>{{ result.meterType || '未知' }}</strong>
          </div>
          <div class="metric-item">
            <span>置信度</span>
            <strong>{{ formatPercent(result.confidence) }}</strong>
          </div>
          <div class="metric-item">
            <span>识别状态</span>
            <strong>{{ result.success ? '识别成功' : '需人工复核' }}</strong>
          </div>
          <div class="metric-item">
            <span>处理耗时</span>
            <strong>{{ formatValue(result.costTime, 'ms') }}</strong>
          </div>
        </div>
        <p class="result-summary">{{ result.summary || '系统已完成仪表盘读数识别，可用于巡检、抄表、设备状态采集等工业场景。' }}</p>
      </div>

      <div v-if="result.imageUrl" class="annotated-image-box">
        <div class="section-title">标注结果图</div>
        <img :src="result.imageUrl" alt="annotated result" class="annotated-image" />
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'

type ModelType = 'rebar_straightness' | 'meter_ocr'

interface RecognitionResult {
  success?: boolean
  isStraight?: boolean
  offset?: number | string
  confidence?: number
  costTime?: number | string
  summary?: string
  imageUrl?: string
  reading?: string
  unit?: string
  meterType?: string
}

const API_URL = '/api/vision/recognize'
const ENABLE_MOCK = false

const modelOptions = [
  {
    value: 'rebar_straightness' as ModelType,
    label: '钢筋直线识别',
    icon: '📏',
    title: '中广核 · 钢筋是否直线识别',
    desc: '拍摄钢筋图像，识别钢筋是否存在弯曲、偏移、不直等异常，并返回直线度判断结果。',
    buttonText: '钢筋识别'
  },
  {
    value: 'meter_ocr' as ModelType,
    label: '仪表盘读数',
    icon: '🔢',
    title: 'OCR · 工业仪表盘读数识别',
    desc: '拍摄数字仪表、指针仪表或设备面板，自动识别读数、单位、置信度与复核状态。',
    buttonText: '仪表识别'
  }
]

const currentModel = ref<ModelType>('rebar_straightness')
const selectedFile = ref<File | null>(null)
const previewUrl = ref('')
const loading = ref(false)
const errorMessage = ref('')
const result = ref<RecognitionResult | null>(null)
const fileInputRef = ref<HTMLInputElement | null>(null)

const currentModelConfig = computed(() => {
  return modelOptions.find(item => item.value === currentModel.value) || modelOptions[0]
})

const resultStatusText = computed(() => {
  if (!result.value) return ''
  if (currentModel.value === 'rebar_straightness') {
    return result.value.isStraight ? '合格' : '需复核'
  }
  return result.value.success ? '识别成功' : '需复核'
})

const resultBadgeClass = computed(() => {
  if (!result.value) return ''
  if (currentModel.value === 'rebar_straightness') {
    return result.value.isStraight ? 'success' : 'warning'
  }
  return result.value.success ? 'success' : 'warning'
})

function switchModel(model: ModelType) {
  currentModel.value = model
  result.value = null
  errorMessage.value = ''
}

function handleFileChange(event: Event) {
  const input = event.target as HTMLInputElement
  const file = input.files?.[0]
  if (!file) return

  if (!file.type.startsWith('image/')) {
    errorMessage.value = '请上传图片文件'
    return
  }

  selectedFile.value = file
  result.value = null
  errorMessage.value = ''

  if (previewUrl.value) {
    URL.revokeObjectURL(previewUrl.value)
  }
  previewUrl.value = URL.createObjectURL(file)
}

async function submitRecognition() {
  if (!selectedFile.value) return

  loading.value = true
  errorMessage.value = ''
  result.value = null

  try {
    if (ENABLE_MOCK) {
      result.value = await mockRecognize(currentModel.value)
      return
    }

    const formData = new FormData()
    formData.append('file', selectedFile.value)
    formData.append('modelType', currentModel.value)
    formData.append('sceneName', currentModelConfig.value.label)

    const response = await fetch(API_URL, {
      method: 'POST',
      body: formData
    })

    const data = await response.json()

    if (!response.ok) {
      throw new Error(data?.message || data?.msg || '识别接口请求失败')
    }

    // 兼容两类返回结构：
    // 1. { status: 200, data: {...} }
    // 2. { success: true, reading: '12.5', ... }
    result.value = data?.data || data?.result || data?.content || data
  } catch (error: any) {
    errorMessage.value = error?.message || '识别失败，请检查接口或图片质量'
  } finally {
    loading.value = false
  }
}

function formatPercent(value?: number) {
  if (value === undefined || value === null || Number.isNaN(Number(value))) return '--'
  const numberValue = Number(value)
  return numberValue <= 1 ? `${Math.round(numberValue * 100)}%` : `${Math.round(numberValue)}%`
}

function formatValue(value?: number | string, unit = '') {
  if (value === undefined || value === null || value === '') return '--'
  return `${value}${unit}`
}

function mockRecognize(model: ModelType): Promise<RecognitionResult> {
  return new Promise(resolve => {
    window.setTimeout(() => {
      if (model === 'rebar_straightness') {
        resolve({
          success: true,
          isStraight: true,
          offset: 2.3,
          confidence: 0.94,
          costTime: 860,
          summary: '钢筋边缘轮廓连续，主方向偏移较小，当前样本判断为基本直线。'
        })
      } else {
        resolve({
          success: true,
          reading: '36.8',
          unit: 'MPa',
          meterType: '数字仪表',
          confidence: 0.91,
          costTime: 740,
          summary: '仪表区域检测成功，读数清晰，识别结果可直接用于巡检记录。'
        })
      }
    }, 900)
  })
}
</script>

<style scoped>
.mobile-demo-page {
  min-height: 100vh;
  padding: 18px 16px 32px;
  background:
    radial-gradient(circle at top left, rgba(32, 98, 255, 0.15), transparent 36%),
    linear-gradient(180deg, #f5f7fb 0%, #eef2f8 100%);
  color: #162033;
  box-sizing: border-box;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif;
}

.page-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: 16px;
}

.eyebrow {
  margin: 0 0 4px;
  color: #667085;
  font-size: 12px;
  letter-spacing: 0.04em;
}

.page-header h1 {
  margin: 0;
  font-size: 24px;
  line-height: 1.25;
  font-weight: 800;
}

.status-dot {
  padding: 5px 10px;
  border-radius: 999px;
  background: #e9f0ff;
  color: #2458d3;
  font-size: 12px;
  font-weight: 700;
  white-space: nowrap;
}

.model-switch-card,
.camera-card,
.result-card,
.error-card {
  background: rgba(255, 255, 255, 0.92);
  border: 1px solid rgba(255, 255, 255, 0.85);
  border-radius: 22px;
  box-shadow: 0 14px 35px rgba(16, 24, 40, 0.08);
  padding: 16px;
  margin-bottom: 14px;
  backdrop-filter: blur(10px);
}

.section-title {
  margin-bottom: 12px;
  font-size: 14px;
  font-weight: 800;
  color: #344054;
}

.model-tabs {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.model-tab {
  border: 1px solid #d9e2f2;
  border-radius: 16px;
  background: #f8fafc;
  padding: 12px 8px;
  color: #475467;
  font-size: 13px;
  font-weight: 700;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
  cursor: pointer;
}

.model-tab.active {
  border-color: #2f6bff;
  background: linear-gradient(180deg, #eef4ff 0%, #ffffff 100%);
  color: #1d4ed8;
  box-shadow: 0 8px 20px rgba(47, 107, 255, 0.16);
}

.model-icon {
  font-size: 22px;
}

.model-desc {
  margin-top: 14px;
  padding: 12px;
  border-radius: 16px;
  background: #f5f8ff;
}

.model-desc h3 {
  margin: 0 0 6px;
  font-size: 15px;
}

.model-desc p {
  margin: 0;
  color: #667085;
  font-size: 13px;
  line-height: 1.6;
}

.upload-box {
  position: relative;
  display: block;
  height: 240px;
  border-radius: 20px;
  border: 1.5px dashed #adc1e8;
  background: #f8fbff;
  overflow: hidden;
  cursor: pointer;
}

.upload-placeholder {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  text-align: center;
  padding: 20px;
  box-sizing: border-box;
}

.camera-icon {
  width: 58px;
  height: 58px;
  border-radius: 18px;
  background: #e9f0ff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
  margin-bottom: 10px;
}

.upload-placeholder p {
  margin: 0 0 5px;
  font-size: 15px;
  font-weight: 800;
}

.upload-placeholder span {
  color: #667085;
  font-size: 12px;
  line-height: 1.5;
}

.preview-image,
.annotated-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.reupload-mask {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  padding: 10px;
  text-align: center;
  color: #fff;
  font-size: 13px;
  font-weight: 700;
  background: linear-gradient(180deg, transparent, rgba(0, 0, 0, 0.62));
}

.hidden-input {
  display: none;
}

.primary-button {
  width: 100%;
  height: 48px;
  margin-top: 14px;
  border: none;
  border-radius: 16px;
  background: linear-gradient(135deg, #246bfe 0%, #174bdc 100%);
  color: #fff;
  font-size: 15px;
  font-weight: 800;
  box-shadow: 0 12px 24px rgba(36, 107, 254, 0.28);
  cursor: pointer;
}

.primary-button:disabled {
  opacity: 0.48;
  cursor: not-allowed;
  box-shadow: none;
}

.loading-dot {
  display: inline-block;
  width: 8px;
  height: 8px;
  margin-right: 6px;
  border-radius: 50%;
  background: currentColor;
  animation: pulse 1s infinite ease-in-out;
}

.error-card {
  color: #b42318;
  background: #fff4f2;
  border-color: #ffd5cf;
  font-size: 13px;
  font-weight: 700;
}

.result-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: 14px;
}

.result-header h2 {
  margin: 0;
  font-size: 20px;
}

.result-badge {
  padding: 6px 10px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 800;
}

.result-badge.success {
  background: #e7f8ef;
  color: #087443;
}

.result-badge.warning {
  background: #fff3d6;
  color: #b54708;
}

.metric-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.metric-item {
  padding: 12px;
  border-radius: 16px;
  background: #f7f9fc;
}

.metric-item span {
  display: block;
  color: #667085;
  font-size: 12px;
  margin-bottom: 6px;
}

.metric-item strong {
  color: #101828;
  font-size: 15px;
}

.meter-value-box {
  display: flex;
  align-items: baseline;
  gap: 8px;
  margin-bottom: 12px;
  padding: 16px;
  border-radius: 18px;
  background: linear-gradient(135deg, #eef4ff 0%, #f8fbff 100%);
}

.meter-value-box span {
  color: #667085;
  font-size: 13px;
}

.meter-value-box strong {
  color: #174bdc;
  font-size: 34px;
  line-height: 1;
}

.meter-value-box em {
  color: #475467;
  font-size: 14px;
  font-style: normal;
  font-weight: 700;
}

.result-summary {
  margin: 12px 0 0;
  padding: 12px;
  border-radius: 16px;
  background: #f8fafc;
  color: #475467;
  font-size: 13px;
  line-height: 1.65;
}

.annotated-image-box {
  margin-top: 14px;
}

.annotated-image {
  height: auto;
  max-height: 260px;
  border-radius: 16px;
  object-fit: contain;
  background: #f8fafc;
}

@keyframes pulse {
  0%, 100% {
    opacity: 0.35;
    transform: scale(0.9);
  }
  50% {
    opacity: 1;
    transform: scale(1.1);
  }
}

@media (min-width: 768px) {
  .mobile-demo-page {
    max-width: 430px;
    margin: 0 auto;
  }
}
</style>
