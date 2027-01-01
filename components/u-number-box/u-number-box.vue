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
        <u-icon
          :name="minusIcon"
          :size="finalIconSize"
          :color="finalIconColor"
          :top="iconTop"
          :bold="iconBold"
        />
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
        <u-icon
          :name="plusIcon"
          :size="finalIconSize"
          :color="finalIconColor"
          :top="iconTop"
          :bold="iconBold"
        />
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
    forceRebuild: { type: Boolean, default: true },

    // ===== 尺寸 / 背景（按钮与输入框共用）=====
    buttonSize: { type: [String, Number], default: 28 },
    inputWidth: { type: [String, Number], default: 40 },
    bgColor: { type: String, default: '#f2f3f5' },

    // ===== 输入框文字（与图标完全独立）=====
    // 只作用于 input 的文字颜色和字号
    inputColor: { type: String, default: '#323233' },
    inputFontSize: { type: [String, Number], default: '28rpx' },

    // ===== 加减图标（与输入框文字互不影响）=====
    minusIcon: { type: String, default: 'minus' },   // 可选 plus-circle / minus-circle 等
    plusIcon: { type: String, default: 'plus' },
    iconSize: { type: [String, Number], default: '' },  // 空 = 跟随 buttonSize 自动推导
    iconColor: { type: String, default: '' },           // 空 = 跟随 inputColor
    iconTop: { type: [String, Number], default: 0 },    // 垂直居中微调
    iconBold: { type: Boolean, default: false }
  },
  data() {
    return {
      currentValue: '',
      longPressTimer: null,
      blurTimer: null,
      isFocused: false,
      inputKey: 0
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
    inputType() {
      if (this.integer) return 'number';
      return 'digit';
    },

    // 图标尺寸：显式传入优先，否则按 buttonSize 的 50% 推导
    finalIconSize() {
      if (this.iconSize !== '' && this.iconSize !== null && this.iconSize !== undefined) {
        return this.iconSize;
      }
      const n = Number(String(this.buttonSize).replace(/[^\d.]/g, ''));
      return isNaN(n) ? 16 : Math.round(n * 0.5);
    },
    // 图标颜色：显式传入优先，否则复用输入框文字色
    finalIconColor() {
      return this.iconColor || this.inputColor;
    },

    btnStyle() {
      const size = this.addUnit(this.buttonSize);
      return { width: size, height: size, 'background-color': this.bgColor };
    },
    inputStyle() {
      return {
        width: this.addUnit(this.inputWidth),
        height: this.addUnit(this.buttonSize),
        'background-color': this.bgColor,
        color: this.inputColor,
        'font-size': this.addUnit(this.inputFontSize)
      };
    }
  },
  watch: {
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

    onInput(e) {
      const raw = (e && e.detail && typeof e.detail.value !== 'undefined')
        ? e.detail.value
        : this.currentValue;
      const filtered = this.filter(raw);
      this.currentValue = filtered;
      if (this.immediateChange && !this.asyncChange) {
        this.$emit('change', { value: filtered, source: 'input' });
      }
      if (filtered !== raw) return filtered;
    },

    onBlur(e) {
      const raw = (e && e.detail && typeof e.detail.value !== 'undefined')
        ? String(e.detail.value)
        : String(this.currentValue);
      clearTimeout(this.blurTimer);
      this.blurTimer = setTimeout(() => {
        this.blurTimer = null;
        this.isFocused = false;
        const after = this.format(raw);
        this.setFinalValue(after);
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
        this.setFinalValue(after);
        if (!this.asyncChange) {
          this.$emit('input', after);
          this.$emit('update:modelValue', after);
          this.$emit('update:value', after);
        }
        this.$emit('change', { value: after, source: 'confirm' });
        this.$emit('blur', { value: after });
      }, 50);
    },

    changeStep(dir) {
      if (dir > 0 && this.isPlusDisabled) return;
      if (dir < 0 && this.isMinusDisabled) return;
      const raw = this.filter(this.currentValue);
      const base = raw === '' || raw === '.' ? Number(this.min) : Number(raw);
      const next = dir > 0 ? base + Number(this.step) : base - Number(this.step);
      const after = this.format(String(next));
      this.currentValue = after;
      this.setFinalValue(after, false);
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

  &__btn {
    display: flex;
    align-items: center;
    justify-content: center;
    box-sizing: border-box;
    flex-shrink: 0;
    user-select: none;

    &.is-disabled { opacity: 0.4; }
  }

  &__input {
    box-sizing: border-box;
    text-align: center;
    border: none;
    outline: none;
    padding: 0;
    line-height: normal;
    margin: 0 2rpx;
    flex-shrink: 0;
    -webkit-appearance: none;
    border-radius: 0;
  }
}
</style>