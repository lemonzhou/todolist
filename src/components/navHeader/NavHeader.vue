<template>
  <div class="header">
    <input type="text" placeholder="请输入任务名称" v-model="value" @keydown.enter="enter"/>
  </div>
</template>
<script>
import { defineComponent, ref } from "vue";
export default defineComponent({
  name: "navHeader",
  setup(props, context) {
    let value = ref('')
    let enter = () => {
      console.log(value.value)
      // 把输入框组件传递给父组件
      context.emit('add', value.value)
      value.value = ''
    }
    return {
      value,
      enter
    }
  },
});
</script>
<style lang="scss" scoped>
  .header {
    margin: 0 auto;
    width: 200px;
  }
  input {
    margin-bottom: 10px;
  }
</style>
