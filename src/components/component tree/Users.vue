<template>
    <div class="users">
        <h1>Users</h1>
        <table class="user-table">
            <tr><th>ID</th><th>Name</th></tr>
            <tr v-for="user in users" :key="user.id"><td>{{user.id}}</td><td>{{user.name}}</td></tr>
        </table>
    </div>
</template>

<script>
export default {
    name:'UsersComponent',
    data(){
        return {
            users:[
                {id:1, name:'mian'},
                {id:2, name:'amir'},
                {id:3, name:'salar'},
                {id:4, name:'ammar'},
            ]
        }
    }
}
</script>
<style>
    .users{
        background: yellow;
        height: auto;
        padding: 10px;
        margin: 10px;
        width: 500px;
    }
    .user-table{
        border: 1px;
    }
</style>