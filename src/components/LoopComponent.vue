<template>
    <table border="1px">
        <tr><td>id</td><td>name</td><td>email</td></tr>
        <tr v-for="user in users" :key="user.id">
            <td>{{ user.id }}</td><td>{{ user.name }}</td><td>{{ user.email }}</td>
        </tr>
    </table>
</template>

<script>
    export default{
        name:'LoopComponent',
        data(){
            return {
                users:[
                    {id:1,name:'Mian',email:'mian@gmail.com'},
                    {id:2,name:'Amir',email:'amir@gmail.com'},
                    {id:3,name:'Ammar',email:'ammar@gmail.com'},
                    {id:4,name:'Salar',email:'salar@gmail.com'},
                ]
            }
        }
    }
</script>