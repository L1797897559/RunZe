<script setup>
import { ref } from 'vue'
import Son from './son/son.vue';
const userinfo={name:'li',age:'19'}
const message='父组件'
const btd=(va1,va2)=>{
    console.log(va1)
    console.log(va2)
}
</script>

<template>
    <Son :msg="message" :user="userinfo" @send-data="btd"></Son>
<p>我是father</p>

</template>
