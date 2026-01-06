<template>
    <div>
        <h1>Form Components</h1>
        <input type="text" id="name" placeholder="Enter Name" v-model="form.name" /><br />
        <input type="password" id="password" placeholder="Enter Password" v-model="form.password" /><br />
        <input type="checkbox" id="cricket" value="Cricket" v-model="form.hobbies" />
        <label for="cricket">Cricket</label>
        <input type="checkbox" id="football" value="Football" v-model="form.hobbies" />
        <label for="football">Football</label><br /><br />
        <input type="radio" id="male" value="Male" v-model="form.hobbies" />
        <label for="male">Male</label>
        <input type="radio" id="female" value="Female" v-model="form.gender" />
        <label for="female">Female</label><br /><br />
        <button v-on:click="submitForm()">Submit</button>
    </div>
</template>
<script>
export default {
    name: "FormComponent",
    data() {
        return {
            form: {
                name: null,
                password: null,
                hobbies: [],
                gender: null,
            },
        };
    },
    methods: {
        submitForm() {
            console.log(this.form);
        },
    },
};
</script>
