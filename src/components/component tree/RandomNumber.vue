<template>
    <div class="random-number">
        <h1>Random Number</h1>
        <h1>{{ rand }}</h1>
    </div>
</template>
<script>
    export default{
        name:'RandomNumberComponent',
        data(){
            return {rand:Math.floor(Math.random()*1000)}
        }
    }
</script>
<style>
    .random-number{
        background: white;
        width: 500px;
        margin: 10px;
        padding: 10px;
    }
</style>