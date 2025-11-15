<script>
export default {
    data(){
        return {
            message: 'Hello'
        }   
    },

    watch:{
        message(newvalue, oldvalue){
            console.log("message changed from "+ oldvalue + " to "+ newvalue)
        }
    },

    computed: {
        stradded(){
            return this.message + " World"
        }
    }
}
</script>

<template>
    <h1>监听器</h1>
    <input type="text" id="input1" placeholder="输入要改变的内容" v-model.lazy="message"></input>
    <p>{{ message }}</p>
    <p>{{ stradded }}</p>
</template>