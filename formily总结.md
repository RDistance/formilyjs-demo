1、版本
用ant-design 只能使用VUE2版本,不支持VUE3
用VUE3 可以用element-plus 版本
文档地址：https://element-plus.formilyjs.org/


2、简介
Formily解决复杂表单，如字段数据多，关联复杂，场景复杂等问题；
领域模型：通过数据实现联动；
路径系统：更方便查找字段；
协议驱动：JSON Schema 进行驱动；
可以集成VUE，REACT框架等，以及elment-ui,ant-design等组件库；

3、核心架构
FormProvider(统一上下文) =》SchemaField =》 Markup Schema =》 解析JSON Schema =》 传递RecursionFieldContext =》 递归渲染

4、使用类型
分为Markup Schema 和 JSON Schema 方式
