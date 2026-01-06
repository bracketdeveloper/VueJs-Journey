<template>
    <h1>This child component will send data to parent</h1>
    <button v-on:click="updateTitle()">Send data to parent</button>
</template>
<script>
export default{
    name:"PropsComponentFromChild",
    methods:{
        updateTitle(){
            this.$emit('changeTitle', "Updated Title")
        }
    }
}
</script>

