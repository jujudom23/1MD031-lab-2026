<template>

  <div>
    <h1> {{burger.name}} </h1>
    <img 
      v-bind:src="burger.img"
      v-bind:alt="burger.name"
      v-bind:title="burger.name"
      style="width: 100%"
    >
    <dl>
      <dt class="subtitle"> Calories </dt>
      <dd> {{burger.kCal }} kCal </dd>

      <dt class="subtitle" v-if="burger.gluten || burger.lactose">Allergens</dt>
      <dd v-if="burger.gluten"><span class="allergen">Gluten</span></dd>
      <dd v-if="burger.lactose"><span class="allergen">Lactose</span></dd>

      <dt class="subtitle"> Ingredients</dt>
      <dd> {{ burger.ingredients }}</dd>
    </dl>

    <div class="order-controls">
    <p>Amount: {{amountOrdered}} </p>
    <button type="button" v-on:click="decreaseOrder">-</button>
    <button type="button" v-on:click="increaseOrder">+</button>
    </div>
    </div>
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  data: function() {
    return{
      amountOrdered:0,
    }
  },
  methods: {
    increaseOrder: function () {
      this.amountOrdered += 1;
      this.$emit('orderedBurger', {
        name: this.burger.name,
        amount: this.amountOrdered});
    },
    decreaseOrder: function () {
      if (this.amountOrdered > 0) {
        this.amountOrdered -= 1;
        this.$emit('orderedBurger', {
          name: this.burger.name,
          amount: this.amountOrdered
        });
      }
    }
  }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>

div {
    padding: 15px;
    margin: 10px;
}

</style>