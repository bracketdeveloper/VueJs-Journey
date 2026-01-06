<template>
    <div class="main">
        <h1>Component Tree Example</h1>
        <UsersComponent></UsersComponent>
        <RandomNumberComponent></RandomNumberComponent>
    </div>
    
</template>

<script>
    import UsersComponent from './Users.vue'
    import RandomNumberComponent from './RandomNumber.vue';
    export default{
        name:'MainComponent',
        components:{
            UsersComponent,
            RandomNumberComponent,
        }
    }
</script>
<style>
    .main{
        background: red;
        font-size: 40px;
        height: 1500px;
        margin: 10px;
        padding: 20px;
    }
</style>