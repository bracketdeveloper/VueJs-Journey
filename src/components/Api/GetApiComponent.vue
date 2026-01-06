<template>
    <div>
        <h1>Get Api by Axios</h1>
        <table>
            <tr><th>Name</th><th>Email</th><th>Phone</th><th>Company</th></tr>
            <tr v-for="u in userData" :key="u.id">
                <td>{{u.name}}</td>
                <td>{{u.email}}</td>
                <td>{{u.phone}}</td>
                <td>{{u.company.name}}</td>
            </tr>
        </table>
    </div>

</template>

<script>
import  axios from 'axios';

export default {
    name:"GetApiComponent",
    data(){
        return {
            userData:[]
        }

    },
    mounted(){
        axios
            .get("https://jsonplaceholder.typicode.com/users")
            .then(res => {
                this.userData = res.data
                console.log(res.data);
            })
            .catch(err => {
                console.log(err);
            });
    }
}
</script>