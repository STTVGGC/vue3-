<script>
    export default{
        // data(){
        //     return {
                
        //     }
        // },

        methods: {
            clickhandler(){
                console.log("clicked baidu link")
            },
            clickdiv(){
                console.log("clicked div")
            },
            clickp(e){
                console.log("clicked p")
                // e.stopPropagation();    
            }
        }


    }
</script>

<template>
    <div>
        阻止默认事件
        <a @click.prevent="clickhandler" href="https://www.baidu.com">前往百度</a>
    </div>

    <div @click="clickdiv">
        <p @click.stop="clickp">
            测试冒泡
        </p>
    </div>
</template>