<script>
    export default{
        data(){
            return {
                names: ['张三','李四','王五']
            }
        },

        methods: {
            clicked(meg){
                console.log(meg);
            },

            clicked1(meg, e){
                console.log(meg);
                console.log(e);
            }
        }
    }
</script>

<template>
    <ul>
        <li v-for="(name, index) in names" :key="index" @click="clicked(name)">{{ name }}</li>
    </ul>
    --- IGNORE ---
    <ul>
        <li v-for="(name, index) in names" :key="index" @click="clicked1(name,$event)">{{ name }}</li>
    </ul>
</template>