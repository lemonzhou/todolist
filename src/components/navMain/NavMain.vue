<template>
  <div class="main">
    <div v-if="list.length">
      <div v-for="(item, index) in list" :key="index">
        <div class="item">
          <input type="checkbox" v-model="item.complete" />
          {{item.title}}
          <button class="del" @click="del(item, index)">删除</button>
        </div>
      </div>
    </div>
    <div v-else>
      暂无任务
    </div>
  </div>
</template>
<script>
import { defineComponent, ref} from "vue";
export default defineComponent({
    name: 'navMain',
    props: {
      list: {
        type: Array,
        required: true
      }
    },
    setup(props, context) {
      let del = (item, index) => {
        console.log(item)
        context.emit('del', index)
      }
      return {
        del
      }
    }
});
</script>
<style lang="scss" scoped>
.main {
  margin: 0 auto;
  width: 200px;
}
.item {
  width: 160px;
  height: 35px;
  line-height: 35px;
  position: relative;
  cursor: pointer;
  button {
    position: absolute;
    right: 20px;
    top: 6px;
    display: none;
  }
  &:hover {
    background: #ddd;
    button {
      display: block;
    }
  }
}
</style>
