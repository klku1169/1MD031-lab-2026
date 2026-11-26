<template>

<section id="header">
  <header>
    <h1>Välkommen till BurgerOnline</h1>
  </header>

</section>
    
  <main>
  <section>
    <nav><h3>Select burger</h3></nav>
  </section>
  
<section id="burgers">
  <div>Välj vilken burgare du vill beställa nedan</div>

  <div class="allaburger">
    <Burger
      v-for="burger in menu"
      v-bind:burger="burger" 
      v-bind:key="burger.name"
      v-on:orderedBurger="addToOrder($event)"
    />
  </div>
</section>

  <div>Klicka på kartan för att välja leverandadress:</div>

<div class="mapWrapper">
  <div id="map" v-on:click="setLocation">
    <div
    v-bind:style="{left: location.x + 'px', top: location.y + 'px' }">
    T
    </div>
  </div>
</div>  



            <section id="leveransinfo">
                <nav><h3>Leveransinformation</h3></nav>
                    <p>
                        <label for="name">Full namn</label><br>
                        <input type="text" id="name" v-model="name" required="required" placeholder="Name">
                    </p>
                    <p>
                        <label for="email">E-mail</label><br>
                        <input type="email" id="email" v-model="email" required="required" placeholder="E-mail address">
                    </p>
                    <p>
                        <label for="Betalmetod">Betalmetod</label><br>
                            <select id="Betalmetod" v-model="Betalmetod">
                                <option>Kort</option>
                                <option>Swish</option>
                                <option>Kontant</option>
                            </select>
                    </p>
                    <p>
                        Gender:<br>
                        <label><input type="radio" v-model="gender" value="female" checked> Female</label><br>
                        <label><input type="radio" v-model="gender" value="male"> Male</label><br>
                        <label><input type="radio" v-model="gender" value="unisex"> Unisex </label>
                    </p>
            </section>

            <button type="button" v-on:click="printOrderInfo">
                <img src="https://thumbs.dreamstime.com/b/plan-symbol-f%C3%B6r-hamburgare-rund-f%C3%A4rgrik-knapp-n%C3%B6tk%C3%B6tthamburgarecirkul%C3%A4r-94805345.jpg" alt="Skicka beställning" style="width: 20px;">
                Slutför beställning
            </button>
        </main>

        <hr>
            <footer>Tack för din beställning!</footer>
      

</template>

<script>
import menu from '../assets/menu.json'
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
      menu: menu,
      name:'',
      email:'',
      Betalmetod:'',
      gender:'',
      orderedBurgers: {},
      location: {x: 0, y: 0}
    }
  },

  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    setLocation: function (event) {
      var offset = {
        x: event.currentTarget.getBoundingClientRect().left,
        y: event.currentTarget.getBoundingClientRect().top
      };

      this.location = {
        x: event.clientX - 10 - offset.x,
        y: event.clientY - 10 - offset.y
      };

      console.log(this.location);
    },

    addToOrder: function (event) {
      this.orderedBurgers[event.name] = event.amount;
    },

    printOrderInfo: function () {
      console.log(this.orderedBurgers)
      console.log(this.name, this.email, this.payment, this.gender);

      socket.emit("addOrder", {
        orderId: this.getOrderNumber(),
        details: {
          x: this.location.x,
          y: this.location.y
        },
        orderItems: this.orderedBurgers,
        customerInfo: {
          name: this.name,
          email: this.email,
          gender: this.gender,
          paymentMethod: this.Betalmetod
        }
      });
    },
  }
}

</script>

<style>
  #map {
    position: relative;
    width: 1920px;
    height: 1078px;
    background: url("/img/polacks.jpg");
  }
#map div {
    position: absolute;
    background: black;
    color: white;
    border-radius: 10px;
    width: 20px;
    height: 20px;
    text-align: center;
    line-height: 20px;
  }
.mapWrapper {
  width: 100%;
  height: 400px;
  overflow: scroll;
}

  body {
    font-size: 12pt;
    font-family: "Dosis", "Arial", "serif"; /*första, andra tredjehandsval om inte finns*/
}

section {
    margin: 1em;
    padding: 1em;
}

/*Burgarsectionen*/
.allaburger {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0.75em;
}

#burgers {
    background-color: rgb(183, 236, 183);
    margin: 1em;
    border: 10px Dotted #ff0000;
}

/*Leveranssectionen*/
#leveransinfo {
    background-color: black;
    color: white;
    border: 10px Dotted #fffefe;
}
p {
    color: white;
}

/*Slutför beställning*/
button {
    margin: 1em;
    margin-left: 1em;
}

button:hover {
    background-color: #ff5500; /* valfri färg, t.ex. orange */
    cursor: pointer;
}


h1 {
    font-family: 'Agbalumo';
    font-size: 36pt;
}
main, header, footer, nav ul {
    max-width: 40rem;
    margin: auto;
}
main {
    background-color: bisque;
}

/* nav ul li {
    display: inline-block;
    background-color: grey;
    padding: 1em;
    margin: 1em;
} */

#header {
    box-sizing: border-box;
    background-image: url("https://img.magnific.com/free-photo/delicious-burger-beach_23-2150902288.jpg?semt=ais_hybrid&w=740&q=80");
    background-size: cover;
    overflow: hidden;
    width: 100%;
    height: auto;
    padding: 100px 50px;
    background-position: center;
    opacity: 0.8;

    border: 10px Dotted #121111;
}

header h1 {
    width:40rem;
    margin: 0 auto;
    text-align: center;
}

nav ul {
    display: grid;
    grid-template-columns: repeat(auto-fill, 9.25em);
    gap: 1em;
    padding: 0;
}

nav li {
    display: block;
    background-color: grey;
    padding: 1em;
}

.Very-good {
    color: green;
}

.Master {
    color: green;
    font-weight: bold;
}
</style>