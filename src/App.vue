<!--setup 开关：容许在script书写组合式API-->
<!--
<script setup>
//测试案例
// //setup的执行时机在beforeCreate之前
// //1，导入use打头的方法
// import { onMounted } from "vue";
// import { useCounterStore } from "./stores/counter";
// import {storeToRefs} from 'pinia'
// //2，执行方法得到store实例对象
// const counterStore = useCounterStore();
// console.log(counterStore);
// //直接结构赋值 不能 对响应式数据进行操作，因为会响应式丢失
// //const {count,doubleCount}=counterStore
// //正确办法  storeToRefs包裹  保持响应式更新
// const {count,doubleCount}=storeToRefs(counterStore)
// //方法直接从原来的counterStore中结构赋值
// const {increment}=counterStore
// onMounted(() => {
//   counterStore.getList();
// });
</script>-->

<script setup>
</script>


<template>
  <!--测试案例-->
  <!-- <button @click="increment">{{ count }}</button>
  {{ doubleCount }}
  <ul>
    <li v-for="item in counterStore.list" :key="item.id">{{ item.name }}</li>
  </ul> -->
  <el-button type="primary">Primary</el-button>

</template>

<style scoped></style>
