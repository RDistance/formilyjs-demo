<template>
  <FormProvider :form="form">
    <SchemaField :schema="schema" />
  </FormProvider>
</template>

<script lang="ts" setup>
import { createForm } from '@formily/core'
import { FormProvider, createSchemaField } from '@formily/vue'
import { FormItem, Input, Select } from '@formily/element-plus'

const { SchemaField } = createSchemaField({
  components: {
    FormItem,
    Input,
    Select
  },
})

const form = createForm()
const schema = {
  type: 'object',
  properties: {
    optionSelect: {
      type: 'string',
      title: '请选择',
      default: 'A',
      'x-decorator': 'FormItem',
      'x-component': 'Select',
      'x-component-props': {
        placeholder: '请选择选项',
        options: [
          { label: 'A', value: 'A' },
          { label: 'B', value: 'B' }
        ]
      }
    },
    resultInput: {
      type: 'string',
      title: '显示结果',
      default: '123',
      'x-decorator': 'FormItem',
      'x-component': 'Input',
      'x-component-props': {
        placeholder: '根据选择自动显示',
        disabled: true
      },
      'x-reactions': [
        {
          dependencies: ['optionSelect'],
          when: "{{$deps[0] === 'A'}}",
          fulfill: {
            state: {
              value: '123'
            }
          }
        },
        {
          dependencies: ['optionSelect'],
          when: "{{$deps[0] === 'B'}}",
          fulfill: {
            state: {
              value: '456'
            }
          }
        }
      ]
    }
  }
}

</script>

<style lang="scss" scoped></style>