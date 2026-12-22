<template>
  <div class="joint-slider">
    <div class="slider-main">
      <span class="slider-name" :title="joint.name">{{ joint.name }}</span>
      <el-slider :model-value="joint.currentValue" :min="joint.limits.lower" :max="joint.limits.upper" :step="sliderStep"
        :show-tooltip="false" @update:model-value="handleChange" />
      <span class="slider-value">{{ joint.currentValue.toFixed(3) }}</span>
    </div>
    <div class="slider-limits">
      <el-input-number :model-value="joint.limits.lower" size="small" :step="limitStep" :precision="3"
        controls-position="right" class="limit-input" @change="handleLowerChange" />
      <el-button size="small" text type="primary" class="limit-btn" @click="setLowerFromCurrent">设为下限</el-button>
      <el-input-number :model-value="joint.limits.upper" size="small" :step="limitStep" :precision="3"
        controls-position="right" class="limit-input" @change="handleUpperChange" />
      <el-button size="small" text type="primary" class="limit-btn" @click="setUpperFromCurrent">设为上限</el-button>
      <span class="limit-unit">{{ unitLabel }}</span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useURDFStore } from '../../stores/useURDFStore'
import type { URDFJoint } from '../../types'

const props = defineProps<{
  joint: URDFJoint
}>()

const urdfStore = useURDFStore()

const isPrismatic = computed(() => props.joint.type === 'prismatic')
const limitStep = computed(() => (isPrismatic.value ? 1 : 0.1))
const unitLabel = computed(() => (isPrismatic.value ? 'mm' : 'rad'))

const sliderStep = computed(() => {
  const range = props.joint.limits.upper - props.joint.limits.lower
  return range > 0 ? range / 200 : 0.01
})

function handleChange(val: number | number[]): void {
  const v = Array.isArray(val) ? val[0] : val
  urdfStore.setJointValue(props.joint.id, v)
}

function handleLowerChange(val: number | undefined): void {
  if (typeof val === 'number' && Number.isFinite(val)) {
    urdfStore.updateJointLimits(props.joint.id, { lower: val })
  }
}

function handleUpperChange(val: number | undefined): void {
  if (typeof val === 'number' && Number.isFinite(val)) {
    urdfStore.updateJointLimits(props.joint.id, { upper: val })
  }
}

function setLowerFromCurrent(): void {
  const rounded = Number(props.joint.currentValue.toFixed(3))
  urdfStore.updateJointLimits(props.joint.id, { lower: rounded })
}

function setUpperFromCurrent(): void {
  const rounded = Number(props.joint.currentValue.toFixed(3))
  urdfStore.updateJointLimits(props.joint.id, { upper: rounded })
}
</script>

<style lang="scss" scoped>
.joint-slider {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 5px 0;
  width: 100%;
  border-bottom: 1px solid #f0f2f5;

  &:last-child {
    border-bottom: none;
  }
}

.slider-main {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 100%;
}

.slider-name {
  flex-shrink: 0;
  font-size: 13px;
  color: #303133;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.slider-value {
  flex-shrink: 0;
  text-align: right;
  font-size: 13px;
  color: #606266;
  font-family: monospace;
  letter-spacing: -0.3px;
}

.slider-limits {
  display: flex;
  align-items: center;
  gap: 4px;
  width: 100%;
}

.limit-input {
  width: 84px;
  flex-shrink: 0;
}

.limit-btn {
  padding: 2px 4px;
  font-size: 11px;
  margin-left: 0;
}

.limit-unit {
  font-size: 11px;
  color: #909399;
  margin-left: auto;
  flex-shrink: 0;
}
</style>
