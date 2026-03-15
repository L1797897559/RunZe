<script setup>
const props=defineProps({
  msg:String,
  user:Object,
})
const emit=defineEmits(['send-data'])
const btd=()=>{
 emit('send-data', '我是子组件的值', 666)
}
</script>

<template>
  <div>{{ msg }}</div>
  <div>{{ user.name }}</div>
  <button @click="btd">传值</button>
  <p>我是son</p>
</template>
 