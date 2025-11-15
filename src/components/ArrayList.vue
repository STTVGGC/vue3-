<script>
export default{
    data(){
        return {
            nums1: [1,2,3,4,5],
            nums2: [6,7,8,9,10]   
        }   
    },
    methods: {
        mergeArrays(){
            this.nums1 = this.nums1.concat(this.nums2);
        }
    }
}
</script>

<template>
    <h1>数组一</h1>
    <p v-for="(item,index) in nums1" :key="index">{{ item }}</p>
    <h2>数组二</h2>
    <p v-for="(item,index) in nums2" :key="index">{{ item }}</p>

    <button @click.once="mergeArrays">合并数组</button>

</template>