<template>
    <div>
        <h1>{{ msg }}</h1>
        <input v-model="msg" placeholder="Enter here to reflect text">
    </div>
</template>
<script>
    export default{
        name:'DataBindingComponent',
        data(){
            return{
                msg:''
            }
        }
    }
</script>