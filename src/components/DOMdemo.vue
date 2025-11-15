<script>
export default {
    methods:{
        getusername(){
            console.log(this.$refs.username.value);
        }
    }
}
</script>

<template>
    <div>模板渲染</div>
    <input type="text" placeholder="请输入内容" ref="username"></input>
    <button @click="getusername">获取姓名</button>
</template>