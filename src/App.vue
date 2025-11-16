<template>
  <div>Markup Schema 方式</div>
  <FormProvider :form="form">
    <div class="form-container">
      <!-- select下拉框组件 -->
      <Field
        name="select"
        title="请选择"
        :initialValue="'A'"
        :decorator="[FormItem]"
        :component="[
          Select,
          {
            placeholder: '请选择选项',
            options: [
              { label: 'A', value: 'A' },
              { label: 'B', value: 'B' }
            ]
          },
        ]"
      />
      
      <!-- input输入框组件 -->
      <Field
        name="input"
        title="显示结果"
        :decorator="[FormItem]"
        :component="[
          Input,
          {
            placeholder: '根据选择自动显示',
            disabled: true
          },
        ]"
      />
    </div>
  </FormProvider>
  <div>JSON Schema 方式</div>
  <TheWelcome />
</template>

<script lang="ts" setup>
import { createForm, onFieldChange } from '@formily/core'
import { FormProvider, Field } from '@formily/vue'
import { Input, Select, FormItem } from '@formily/element-plus'
import TheWelcome from './components/TheWelcome.vue'

// 创建表单实例
const form = createForm({
  initialValues: {
    select: 'A',
    input: '123' 
  },
  effects: () => {
    onFieldChange('select', ['value'], (field, form) => {
      if (field.value === 'A') {
        form.setFieldState(field.query('.input'), (state) => {
          state.value = '123'
        })
      } else if (field.value === 'B') {
        form.setFieldState(field.query('.input'), (state) => {
          state.value = '456'
        })
      }
    })
  },
})
</script>

<style lang="scss" scoped></style>