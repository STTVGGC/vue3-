<script>
export default {
    data(){
        return {
            username: '',
            password: '',
            checked: false
        }   
    }
}
</script>

<template>
    <form>
        <input type="text" id="input1" placeholder="Enter username here" v-model="username"></input><br/>
        <label for="input1">{{ username }}</label>

        <input type="password" id="input2" placeholder="Enter password here" v-model.number="password"></input><br/>
        <label for="input2">{{ password }}</label>

        <input type="checkbox" id="check1" v-model="checked"></input>
        <label for="check1">{{ checked }}</label>
    </form>

</template>