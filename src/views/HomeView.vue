<template>

 <header>           
    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTiRz7JZJAo2J14VE8fl3hSAa4klNfSZriNtC1-V2T4PGA4uMEl_-fYdA8&s=10" alt="Garden" title="Garden" >
    <h1> Burgers Online </h1>
  </header>
  <main> 
    <section id="burgers">
      <h1> Select Burger </h1>
      <p> Here you can select your meal</p>
      <div class="wrapper"> 
        <Burger
          v-for="burger in burgers"
          v-bind:burger="burger"
          v-bind:key="burger.name"
          v-on:orderedBurger="addToOrder($event)"/>
      </div>
    </section>
    <section id="contact">
       <h2> Your information </h2>
        <p> Fill out your information </p>
        <form>
          <p>
            <label for="fullname">Full name</label><br>
            <input type="text" id="fullname" v-model="fullName" required placeholder="First-and Last name">
          </p>
          <p>
            <label for="email">E-mail</label><br>
            <input type="email" id="email" v-model="email" required placeholder="E-mail address">
          </p>
          <p>
            <label for="paymentoption">Payment</label><br>
            <select id="paymentoption" v-model="payment">
              <option>Swish</option>
              <option>Klarna</option>
              <option>Apple Pay</option>
              <option>Samsung Pay</option>
              <option>Card</option>
            </select>
          </p>
          <p>
            <label> Gender</label><br>
              <input type="radio" id="female" v-model="gender" value="female" required>
              <label for="female">Female</label><br>
              <input type="radio" id="male" v-model="gender" value="male">
              <label for="male">Male</label><br>
              <input type="radio" id="other" v-model="gender" value="other">
              <label for="other">Do not wish to specify</label>
          </p>
        </form>
        </section>
          <button type="button" v-on:click="placeOrder">
            <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTV8RbC5UPYzRlv791WNFybWp-ZXoljXLr1PQztMcPbcg&s=10" alt="Submit Order icon" style="width: 20px;">
            Submit Order
          </button>
  </main>
  <hr>


<div id="map-container">
    <div id="map" v-on:click="setLocation">
      <div 
        id="target-dot"
        v-bind:style="{ left: location.x + 'px', top: location.y + 'px'}"
        >
          T
          </div>
    </div>
</div>
    <footer>
        &copy; 2026 Burgers Online
    </footer>
</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json'

const socket = io("localhost:3000");

function MenuItem(name, kCal, url, lactose, gluten, ingredients) {
  this.name = name;
  this.kCal = kCal;
  this.url = url;
  this.lactose = lactose;
  this.gluten = gluten;
  this.ingredients = ingredients;
};

export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers: menu,
      fullName: "",
      email: "",
      payment: "Card",
      gender: "other",
      orderedBurgers: {},
      location: {x: 0, y: 0}
    }
  },
  methods: {
    addToOrder: function (event) {
      this.orderedBurgers[event.name] = event.amount;
    },
    placeOrder: function (){ 
      console.log(
        this.fullName,
        this.email,
        this.payment,
        this.gender,
        this.orderedBurgers
      );

    socket.emit("addOrder", {
      orderId: this.getOrderNumber(),
      details: {
        x: this.location.x,
        y: this.location.y,
        fullName: this.fullName, 
        email: this.email,
        payment: this.payment,
        gender: this.gender,
      },
      orderItems: this.orderedBurgers
    });
    },
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    
    setLocation: function (event) {
        var offset = {
          x: event.currentTarget.getBoundingClientRect().left,
          y: event.currentTarget.getBoundingClientRect().top
        };
        this.location.x = event.clientX - 10 - offset.x;
        this.location.y = event.clientY - 10 - offset.y;
      }
    }
  }

</script>

<style>

@import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');
@import 'https://fonts.googleapis.com/css?family=Pacifico|Dosis';
body {
    background-color: #faf7f2;
    color: #2b2b2b;
    font-family: arial;
    font-size: 12pt;
}
.allergen {
    font-weight: bold;
    color: #20536E;
}

.subtitle {
    font-weight: bold;
    font-size: 1.1em;
    margin-top: 10px;

}

#burgers {
    background-color: black;
    color: white;

}
#burgers h1 {
    font-size: 20pt;
    font-weight: bold;
    margin-bottom: 10px;
}


#contact h2 {
    font-size: 20pt;
    font-weight: bold;
    margin-bottom: 10px;
}

button {
    background-color: #536e20;
    color: white;
    cursor: pointer;
    margin: 20px;
}

button:hover {
    background-color: #3b206e;
}

section {
    margin: 20px;
    padding: 20px;
    border: 5px dotted #3b206e;
    
}

header {
    position: relative;
    margin-left: 20px;
    margin-right: 20px;
    height: 200px;
    overflow: hidden;
}
header img {
    opacity: 0.5;
    width: 100%;
    height: auto;
}
header h1 {
    position: absolute;
    top: 50px;
    left: 40px;
    font-size: 36pt;
    font-weight: bold;
    color: #3b206e;
    margin: 0;
}

.wrapper {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.wrapper h1{
    font-size: 14pt;
    font-weight: bold;
    margin-bottom: 10px;
}

.wrapper img {
    width: 100%;
    height: 200px;
    object-fit: cover; /* crops images so that they dont stretch */
}

  #map-container {
    width: 100%;
    height: 500px;
    overflow: scroll;
  }

  #map {
    width: 1920px;
    height: 1078px;
    background: url("/img/polacks.jpg");
    position: relative;
    cursor: crosshair;
  }

  #target-dot {
    position: absolute;
    background: black;
    color: white;
    border-radius: 10px;
    width: 20px;
    height: 20px;
    text-align: center;
    line-height: 20px;
  }
</style>