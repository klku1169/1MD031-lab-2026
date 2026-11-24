<template>
<div>
    <div>
    <h1>Burgers</h1>
    <Burger v-for="burger in burgers"
            v-bind:burger="burger" 
            v-bind:key="burger.name"/>
    </div>
    <div id="map" v-on:click="addOrder">
    click here
    </div>
</div>
</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'

const socket = io("localhost:3000");

function MenuItem(name, imgUrl, kCal, gluten, lactose) {
  this.name = name;
  this.imgUrl = imgUrl;
  this.kCal = kCal;
  this.gluten = gluten;
  this.lactose = lactose;
}

const burgers = [new MenuItem(
  "Slayig Burger",
"https://media-platform.cdn4dd.com/media/online_ordering_asset/processed/79f92152-971b-4d6b-a012-26e5a0a98ea4.jpg",
500,
true,
false
),
new MenuItem(
  "Gottig Burger",
  "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQnuPRB_5nWiaEDfT8PwiScYJdDFlN-3BPs83OM6xx8vA&s=10",
  1300,
  false,
  false
),
new MenuItem(
  "Crazy Burger",
  "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQR2d6I7rJzE6AwOmy-tDq5X_qjS-zmOT0QpE7hexJwXg&s=10",
  4,
  true,
  true
)
];

console.log(burgers);


export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers: burgers
    }
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    addOrder: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
      socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { x: event.clientX - 10 - offset.x,
                                           y: event.clientY - 10 - offset.y },
                                orderItems: ["Beans", "Curry"]
                              }
                 );
    }
  }
}
</script>

<style>
  #map {
    width: 300px;
    height: 300px;
    background-color: red;
  }
</style>