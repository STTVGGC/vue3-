<!-- components/MyButton.vue -->
<template>

    <p class="p1">{{ username }}</p>
    <!-- 属性绑定 -->
    <div v-bind:class="div1">一号盒子</div>
    <div v-html="ht"></div>

    <!-- 条件渲染 -->
    <p v-if="true">111</p>
    <p v-else>222</p>
    <p v-show="true">333</p>

    

    <!-- 列表渲染 -->
    <ul>
        <li v-for="name in names">{{ name }}</li>
    </ul>

    <!-- key -->
     <ul>
        <li v-for="(name, index) in names" :key="index">{{ name }}</li>
     </ul>

    <!-- 事件绑定 -->
    <button @click="clicked" @dblclick="doubleClicked">点击了 {{ count }} 次</button>
    <div v-on:click="clicked">请点击我</div>
    <div @click="clicked">请点击我</div>
    <div @mouseenter="mouseEntered" :class="div1"></div>

</template>

<script>
export default{
    data(){
        return {
            count: 0,
            username: 'VueUser',
            div1: 'divblack',
            ht: '<a href="https://www.baidu.com">前往百度</a>',
            names: ['张三','李四','王五']
        }   
    },

    methods: {
        clicked(){
            this.count++;
            console.log(this.count)
        },   
        doubleClicked(e){
            console.log("double clicked")
            console.log(e)
            e.target.innerHTML="Add"+this.count
        },
        mouseEntered(){
            console.log("mouse entered")
        }
    }
}
</script>

<style scoped>
.p1 {
    color: blue;
    font-weight: bold;
}

.divblack {
    width: 100px;
    height: 100px;
    background-color: black;
    color: white;
    text-align: center;
    line-height: 100px;
}
</style>
