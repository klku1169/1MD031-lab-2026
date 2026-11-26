<template>
  <div class="burger-box">
    <h4 class="burger-name">{{ burger.name }}</h4>
            
    <figure>
      <img 
        v-bind:src="burger.img"
        :alt="burger.name">
    </figure>
        
    <ul class="kalorier">
          <li>{{ burger.kCal }} kCal</li>
    </ul>

    Innehåller:
    <ul class="ingredient">
          <li v-if="burger.gluten">Gluten</li>
          <li v-if="burger.lactose">Laktos</li>
    </ul>

    <div>
      <button type="button" @click="removeBurger">-</button>
      <span>{{ amountOrdered }}</span>
      <button type="button" @click="addBurger">+</button>
    </div>

  </div>
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  data: function () {
  return {
    amountOrdered: 0,
    }
},

methods: {
  addBurger: function () {
  this.amountOrdered += 1;
  this.$emit('orderedBurger', { 
    name: this.burger.name,
    amount: this.amountOrdered 
    });
},
removeBurger: function () {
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


/*Burgarsectionen*/
.burger-name {
    text-transform: uppercase;
    color: #ff5500;
}

.burger-box img {
  display: block;
  width: 100%;
  max-width: 100%;
  height: 150px;
  object-fit: cover;
  padding: 0.5em;
  box-sizing: border-box;
}

.burger-box {
    border: 2px solid #ffd500;
    padding: 0.1em;
    margin: 0.1em;
}

.kalorier {
  font-weight: bold;
    color: rgb(65, 65, 65);
}

.ingredient {
    font-weight: bold;
    color: rgb(65, 65, 65);
}


</style>