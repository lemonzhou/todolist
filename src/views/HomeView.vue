<template>
  <div class="home">
    <nav-header @add="add"></nav-header>
    <nav-main :list="list" @del="del"></nav-main>
    <nav-footer :list="list" @clear="clear"></nav-footer>
    <!-- <div>{{list}}</div>
    {{ name }}{{num}} {{ obj }} -->
  </div>
</template>
<script>
import { computed, defineComponent, ref, onMounted} from 'vue';
import NavHeader from '@/components/navHeader/NavHeader';
import NavMain from '@/components/navMain/NavMain';
import NavFooter from '@/components/navFooter/NavFooter';
import { useStore } from 'vuex';
import { useRouter, useRoute } from 'vue-router';
export default defineComponent({
  name: 'home', //组建名称
  // 接受父组件信息
  props: {

  },
  // 定义子组件
  components: {
    NavHeader,
    NavMain,
    NavFooter
  },
  setup(props, context) {
    let router = useRouter()
    let route = useRoute()
    let store = useStore()
    let list = computed(()=> {
      return store.state.list;
    })
    // let name = ref('')
    // let num = ref(null)
    // let obj = ref({})
    // onMounted(() => {
    //   // 组件挂在的过程
    //   // 数据 dom
    //   // 发请求
    //   // 数据初始化操作 接收传参
    //   name.value = route.query.name
    //   num.value = route.query.num
    //   obj.value = JSON.parse(route.query.obj)
    // })
    let value = ref('')
    let add = (val) => {
      value.value = val
      // 先判断有没有存在的任务 如果任务存在 则不重复添加
      let flag = true
      list.value.map(item => {
        if (item.title == value.value) {
          flag = false
          alert('不能重复添加')
        }
      })
      if (flag) {
        // 调用mutation
        store.commit('addTodo', {
          title: value.value,
          complete: false
        })
      }
    }
    // 删除任务
    let del = (index) => {
      store.commit('delTodo', index)
    }
    // 清除已完成
    let clear = (val) => {
      store.commit('clear', val)
    }
    return {
      list,
      add,
      value,
      del,
      clear
    }
  }
})

</script>
<style lang="scss" scoped>
.home {
  margin: 40px auto;
}
</style>