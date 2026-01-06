<template>
    <h1 class="internal-style">This is Internal style by class</h1>
    <h1 v-bind:style="{color:'blue',backgroundColor:'grey'}">This is inline style</h1>
    <h1 v-bind:class="{display:show}">This add class dynamicall but below button</h1>
    <button v-on:click="addClass()">Add Class</button>
    <h1 v-bind:style="{color:'blue',backgroundColor:'grey'}">This is inline style</h1>
    <h1 v-bind:class="[classArray]">This add array of classes dynamicall but below button</h1>
    <button v-on:click="addArrayClass()">Add Class Array</button>
</template>

<script>
export default {
    name:'StyleBindingComponent',
    data(){
        return{
            show:false,
            flag:false,
            classArray:[]
        }
    },
    methods:{
        addClass(){
            this.show = !this.show;
        },
        addArrayClass(){
            if(!this.flag){
                this.classArray = [
                'class1','class2','class3'
                ];
                this.flag = !this.flag
            }else{
                this.classArray = [];
                this.flag = !this.flag;
            }
        }
    }
}
</script>
<style>
    .internal-style{
        color: aqua;
        background: black;
    }
    .display{
        color: blueviolet;
        background: yellow;
    }
    .class1{
        color: wheat;
    }
    .class2{
        background: brown;
    }
    .class3{
        font-size: 20px;
    }

</style>