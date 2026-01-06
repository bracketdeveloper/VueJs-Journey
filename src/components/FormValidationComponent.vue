<template>
    <div>
        <div v-if="error.length">
            <h3>Errors</h3><br>
            <p v-for="e in error" v-bind:key="e.id">{{ e }}</p> 
        </div>
        <form @submit="formSubmit">
            <input type="text" id="name" placeholder="Enter Name" v-model="name"><br><br>
            <input type="password" id="password" placeholder="Enter Password" v-model="password"><br><br>
            <input type="submit" value="Submit">
        </form>
    </div>
</template>
<script>
export default {
    name: "FormValidationComponent",
    data() {
        return {
            name: null,
            password: null,
            error: []
        }
    },
    methods: {
        formSubmit(e) {
            console.log("Hello");
            e.preventDefault();
            this.error = [];
            if (this.name == null) {
                this.error.push("Enter Name")
            }
            if (this.password == null) {
                this.error.push("Enter Password")
            }
            console.log(this.error);


        }
    }
}
</script>