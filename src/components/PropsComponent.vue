<template>
  <div>
    <h1>Props Component</h1>
    <h1>Single string pass name: {{ name }}</h1>
    <h1>Single string pass age: {{ age }}</h1>
    <h1>Single value return by data(): {{ address }}</h1>
    <h1>Products List return by data() as array</h1>
    <table class="product-table">
      <tr>
        <th>Name</th>
        <th>Qty</th>
      </tr>
      <tr v-for="p in products" :key="p.name">
        <td>{{ p.name }}</td>
        <td>{{ p.qty }}</td>
      </tr>
    </table>
  </div>
</template>
<script>
export default {
  name: "PropsComponent",
  props: {
    name: String,
    age: [String, Number],
    address: [String],
    products: [],
  },
};
</script>
<style>
.product-table {
  border: 1px solid black;
  font-size: 30px;
  width: auot; /* Or any specific width less than 100% */
  margin-left: auto;
  margin-right: auto;
  /* Shorthand: */
  margin: 0 auto;
}
table, th, td {
  border: 1px solid black; /* Sets the border width, style, and color for all elements */
}

table {
  border-collapse: collapse; /* Collapses the double borders into a single border */
}
</style>