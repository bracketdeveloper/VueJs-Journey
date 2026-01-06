<template>
    <h1 v-if="flag">Flag is ture</h1>
    <h1 v-else>Flag is flase</h1>
    <button v-on:click="toggle()">change flag</button>
    
</template>
<script>
    export default{
        name:'ConditionComponent',
        methods:{
            toggle(){
                this.flag = !this.flag
            }
        },
        data(){
            return {flag:true}
        }
    }
</script>