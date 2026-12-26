<template>
  <div class="container">
    <div>
      已完成{{isComplete}} 全部{{list.length}}
    </div>
    <div v-if="isComplete > 0" class="btn">
      <button @click="clear">清除已完成</button>
    </div>
  </div>
</template>
<script>
import { defineComponent, ref, computed } from "vue";
import { useStore } from 'vuex';
export default defineComponent({
  name: 'navFooter',
  props: {
    list: {
      type: Array,
      required: true
    }
  },
  setup(props, context) {
    let isComplete = computed(()=> {
      // 过滤已完成的
      let arr = props.list.filter(item => {
        return item.complete
      })
      return arr.length
    })
    //清除已完成
    let clear = () => {
      console.log('clear')
      // 过滤未完成的
      let arr = props.list.filter(item => {
        return item.complete == false
      })
      context.emit('clear', arr)
    }
    return {
      isComplete,
      clear
    }
  }
})
</script>
<style lang="scss" scoped>
.container {
  width: 200px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  .btn {
    margin-left: 10px;
  }
}
</style>
