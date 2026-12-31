<template>
  <view class="u-number-box">
    <!-- 减号 -->
    <slot name="minus">
      <view
        v-if="showMinus"
        class="u-number-box__btn"
        :class="{ 'is-disabled': isMinusDisabled }"
        :style="[btnStyle]"
        @tap="changeStep(-1)"
        @touchstart="onTouchStart('minus')"
        @touchend="onTouchEnd"
        @touchmove="onTouchEnd"
      >
        <view class="u-number-box__icon" :style="iconStyle">−</view>
      </view>
    </slot>

    <!-- 输入框：聚焦期间 currentValue 不被 format 污染 -->
    <slot name="input" :value="currentValue">
      <input
        class="u-number-box__input"
        :key="inputKey"
        :style="[inputStyle]"
        :value="currentValue"
        :type="inputType"
        :disabled="disabled || disabledInput"
        :cursor-spacing="cursorSpacing"
        placeholder-class="u-number-box__ph"
        @input="onInput"
        @focus="onFocus"
        @blur="onBlur"
        @confirm="onConfirm"
      />
    </slot>

    <!-- 加号 -->
    <slot name="plus">
      <view
        v-if="showPlus"
        class="u-number-box__btn"
        :class="{ 'is-disabled': isPlusDisabled }"
        :style="[btnStyle]"
        @tap="changeStep(1)"
        @touchstart="onTouchStart('plus')"
        @touchend="onTouchEnd"
        @touchmove="onTouchEnd"
      >
        <view class="u-number-box__icon" :style="iconStyle">+</view>
      </view>
    </slot>
  </view>
</template>

<script>
export default {
  name: 'u-number-box',
  props: {
    modelValue: { type: [String, Number], default: '' },
    value: { type: [String, Number], default: '' },
    step: { type: [String, Number], default: 1 },
    min: { type: [String, Number], default: 0 },
    max: { type: [String, Number], default: Number.MAX_SAFE_INTEGER },
    integer: { type: Boolean, default: false },
    decimalLength: { type: [String, Number], default: '' },
    disabled: { type: Boolean, default: false },
    disabledInput: { type: Boolean, default: false },
    disablePlus: { type: Boolean, default: false },
    disableMinus: { type: Boolean, default: false },
    longPress: { type: Boolean, default: true },
    cursorSpacing: { type: [String, Number], default: 100 },
    asyncChange: { type: Boolean, default: false },
    immediateChange: { type: Boolean, default: false },
    // 新增：是否用 key 重建兜底。若你的平台实测 key++ 无效，置 false 即可
    forceRebuild: { type: Boolean, default: true },

    // 样式
    buttonSize: { type: [String, Number], default: 28 },
    inputWidth: { type: [String, Number], default: 40 },
    bgColor: { type: String, default: '#f2f3f5' },
    color: { type: String, default: '#323233' },
    iconStyle: { type: String, default: '' }
  },
  data() {
    return {
      currentValue: '',
      longPressTimer: null,
      blurTimer: null,
      isFocused: false, // 关键：聚焦锁，杜绝输入期被格式化
      inputKey: 0       // 新增：仅在终态写入时递增
    };
  },
  computed: {
    showMinus() {
      return !(this.disableMinus || this.disabled);
    },
    showPlus() {
      return !(this.disablePlus || this.disabled);
    },
    isMinusDisabled() {
      return this.disabled || this.disableMinus || Number(this.currentValue) <= Number(this.min);
    },
    isPlusDisabled() {
      return this.disabled || this.disablePlus || Number(this.currentValue) >= Number(this.max);
    },
    hasDecimal() {
      return (
        !this.integer &&
        this.decimalLength !== '' &&
        this.decimalLength !== null &&
        this.decimalLength !== undefined &&
        !isNaN(Number(this.decimalLength))
      );
    },
    // 改动：不再用 type="number"。number 在移动端打不开小数点，且 iOS 有特殊处理逻辑
    inputType() {
      if (this.integer) return 'number';   // 纯整数场景保留数字键盘
      return 'digit';                        // 带小数点必须 digit，number 无法输入小数点
      // 若 iOS 仍有异常，可整体改为 'text'，靠 filter() 的正则做字符白名单
    },
    btnStyle() {
      const size = this.addUnit(this.buttonSize);
      return { width: size, height: size, 'background-color': this.bgColor, color: this.color };
    },
    inputStyle() {
      return {
        width: this.addUnit(this.inputWidth),
        height: this.addUnit(this.buttonSize),
        'background-color': this.bgColor,
        color: this.color
      };
    }
  },
  watch: {
    // 聚焦期间一律不覆盖内部值，否则父级回传的 4.00 会打断删除
    value(val) {
      if (this.isFocused) return;
      const formatted = this.format(val === '' || val === null || val === undefined ? this.min : val);
      if (formatted !== this.currentValue) this.setFinalValue(formatted, false);
    }
  },
  created() {
    const init = this.value === '' || this.value === null || this.value === undefined
      ? this.min
      : this.value;
    this.currentValue = this.format(init);
  },
  beforeDestroy() {
    this.clearTimer();
    if (this.blurTimer) clearTimeout(this.blurTimer);
  },
  methods: {
    addUnit(v) {
      if (v === '' || v === null || v === undefined) return '';
      return /^\d+(\.\d+)?$/.test(String(v)) ? `${v}px` : String(v);
    },

    // 仅过滤非法字符 + 截断到 decimalLength 位，绝不补零
    filter(val) {
      let s = String(val).replace(/[^\d.]/g, '');
      if (this.integer) return s.replace(/\./g, '');
      const firstDot = s.indexOf('.');
      if (firstDot !== -1) {
        s = s.slice(0, firstDot + 1) + s.slice(firstDot + 1).replace(/\./g, '');
      }
      if (this.hasDecimal) {
        const dot = s.indexOf('.');
        if (dot !== -1) s = s.substring(0, dot + 1 + Number(this.decimalLength));
      }
      return s;
    },

    // 终态格式化：过滤 + 钳制 + 补零
    format(val) {
      let s = this.filter(val);
      if (s === '' || s === '.') return this.padZero(String(this.min));
      let num = Number(s);
      if (isNaN(num)) return this.padZero(String(this.min));
      num = Math.min(Math.max(num, Number(this.min)), Number(this.max));
      return this.padZero(String(num));
    },

    padZero(s) {
      if (this.integer || !this.hasDecimal) return s;
      const len = Number(this.decimalLength);
      if (!s.includes('.')) return len > 0 ? `${s}.${'0'.repeat(len)}` : s;
      const [i, d] = s.split('.');
      return `${i}.${(d + '0'.repeat(len)).slice(0, len)}`;
    },

    /**
     * 核心修复：统一终态写入
     * 1) 同帧赋值易被虚拟 DOM diff 跳过，必须放进 $nextTick
     * 2) 值与当前相同时完全不会触发更新，先置空制造一次真实变更
     * 3) 原生 input 不回写时用 key 重建兜底（可用 forceRebuild 关闭）
     */
    setFinalValue(after, rebuild = true) {
      if (this.currentValue === after) {
        if (!rebuild) return;
        this.currentValue = '';
        this.$nextTick(() => {
          this.currentValue = after;
          if (this.forceRebuild) this.inputKey++;
        });
        return;
      }
      this.$nextTick(() => {
        this.currentValue = after;
        if (rebuild && this.forceRebuild) this.inputKey++;
      });
    },

    onFocus() {
      this.isFocused = true;
      if (this.blurTimer) { clearTimeout(this.blurTimer); this.blurTimer = null; }
      this.$emit('focus', { value: this.currentValue });
    },

    // 输入阶段只做 filter，不调用 format、不写回带零的值
    onInput(e) {
      const raw = (e && e.detail && typeof e.detail.value !== 'undefined')
        ? e.detail.value
        : this.currentValue;
      const filtered = this.filter(raw);
      // 允许清空与保留小数点中间态，不做 min 兜底
      this.currentValue = filtered;
      if (this.immediateChange && !this.asyncChange) {
        this.$emit('change', { value: filtered, source: 'input' });
      }
      // 新增：微信小程序支持 return 字符串直接替换输入框内容，
      // 用于处理 iOS 智能标点导致的连续 delete 等异常（其他平台忽略返回值）
      if (filtered !== raw) return filtered;
    },

    onBlur(e) {
      const raw = (e && e.detail && typeof e.detail.value !== 'undefined')
        ? String(e.detail.value)
        : String(this.currentValue);
      clearTimeout(this.blurTimer);
      this.blurTimer = setTimeout(() => {
        this.blurTimer = null;
        this.isFocused = false;           // 先解锁，避免后续父级回传被拦
        const after = this.format(raw);   // 此处才补零
        this.setFinalValue(after);        // ← 改动点
        if (!this.asyncChange) {
          this.$emit('input', after);
          this.$emit('update:modelValue', after);
          this.$emit('update:value', after);
        }
        this.$emit('change', { value: after, source: 'blur' });
        this.$emit('blur', { value: after });
      }, 50);
    },

    onConfirm(e) {
      const raw = (e && e.detail && typeof e.detail.value !== 'undefined')
        ? String(e.detail.value)
        : String(this.currentValue);
      clearTimeout(this.blurTimer);
      this.blurTimer = setTimeout(() => {
        this.blurTimer = null;
        this.isFocused = false;
        const after = this.format(raw);
        this.setFinalValue(after);        // ← 改动点（原为 0ms 裸赋值）
        if (!this.asyncChange) {
          this.$emit('input', after);
          this.$emit('update:modelValue', after);
          this.$emit('update:value', after);
        }
        this.$emit('change', { value: after, source: 'confirm' });
        this.$emit('blur', { value: after });
      }, 50);
    },

    // 步进按钮：非聚焦态，直接走 format
    changeStep(dir) {
      if (dir > 0 && this.isPlusDisabled) return;
      if (dir < 0 && this.isMinusDisabled) return;
      const base = Number(this.currentValue) || 0;
      const next = base + dir * Number(this.step);
      const after = this.format(String(next));
      this.setFinalValue(after);          // ← 改动点
      if (!this.asyncChange) {
        this.$emit('input', after);
        this.$emit('update:modelValue', after);
        this.$emit('update:value', after);
      }
      this.$emit('change', { value: after, source: 'step' });
    },

    onTouchStart(type) {
      if (!this.longPress) return;
      this.clearTimer();
      let count = 0;
      this.longPressTimer = setInterval(() => {
        this.changeStep(type === 'plus' ? 1 : -1);
        if (++count > 200) this.clearTimer();
      }, 200);
    },
    onTouchEnd() { this.clearTimer(); },
    clearTimer() {
      if (this.longPressTimer) {
        clearInterval(this.longPressTimer);
        this.longPressTimer = null;
      }
    }
  }
};
</script>

<style lang="scss" scoped>
.u-number-box {
  display: flex;
  align-items: center;
  line-height: 1;

  &__btn {
    display: flex;
    align-items: center;
    justify-content: center;
    box-sizing: border-box;
    flex-shrink: 0;
    user-select: none;
    margin-top: -4px;

    &.is-disabled { opacity: 0.4; }
  }

  &__icon { display: block; line-height: 1; }

  &__input {
    box-sizing: border-box;
    text-align: center;
    font-size: 28rpx;
    border: none;
    outline: none;
    padding: 0;
    line-height: normal;
    vertical-align: middle;
    margin: 0 2rpx;
    flex-shrink: 0;
    /* 新增：去除 iOS 默认样式干扰 */
    -webkit-appearance: none;
    border-radius: 0;
  }
}
</style>