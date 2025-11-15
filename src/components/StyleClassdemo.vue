<script>
export default{
    data(){
        return {
            isactive: true,
            dangererror:true,
            object:{
                'active':true,
                'dangerlevel':false
            },
            classArray:['fontsize','fontcolor'],
            classfontsize: 'fontsize',
            classfontcolor: 'fontcolor',
            styleobject:{
                color:'red',
                fontSize:'30px'
            },
            stylefontsize:'fontsize',
            stylefontcolor:'fontcolor'
        }   
    }
}
</script>

<template>
    #对象类型
    <p :class="{'active':isactive,'dangerlevel':dangererror}">class绑定1</p>

    <p :class="object">class绑定3</p>
    #数组类型
    <p :class="[classfontsize,classfontcolor]">class绑定2</p>
    <p :class="classArray">class绑定4</p>
    
    #只能是数组嵌套对象类型
    <p :class="[{'active':isactive}, {'dangerlevel':dangererror}]">class绑定5</p>


    <p :style="{color:'red',fontSize:'30px'}">Style绑定1</p>
    <p :style="styleobject">Style绑定2</p>

</template>

<style scoped>
.active {
    color: red;
    font-size: 30px;
}

.dangerlevel {
    background-color: yellow;
}

.fontsize {
    font-size: 40px;
}

.fontcolor {
    color: green;
}

</style>