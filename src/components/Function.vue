<template>
    <div>
        <h1>Function Example</h1>
        <button v-on:click="showMsg('Welcome')">Click Here</button>
    </div>
</template>
<script>
export default {
    name:'FunctionComponent',
    methods:{
        showMsg(msg){
            alert(msg)
        }
    }
}
</script>