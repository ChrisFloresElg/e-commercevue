<template>

<div class="container">

<h1>E-Commerce</h1>

<div class="grid">

<div class="card" v-for="p in productos" :key="p.id">

<img :src="p.image">

<h3>{{ p.title }}</h3>

<p class="price">${{ p.price }}</p>

<button @click="agregarCarrito(p)">
Agregar al carrito
</button>

</div>

</div>

</div>

</template>

<script>

export default {

name:"HomeView",

props:["agregarCarrito"],

data(){
return{
productos:[]
}
},

mounted(){

fetch("https://fakestoreapi.com/products")
.then(res=>res.json())
.then(data=>{
this.productos=data
})

}

}

</script>

<style>

.container{
padding:40px;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:25px;
}

.card{
border:1px solid #eee;
padding:20px;
border-radius:10px;
text-align:center;
transition:0.2s;
background:white;
}

.card:hover{
transform:translateY(-5px);
box-shadow:0 5px 15px rgba(0,0,0,0.1);
}

.card img{
height:140px;
object-fit:contain;
margin-bottom:10px;
}

.price{
font-size:18px;
font-weight:bold;
margin:10px 0;
}

button{
background:#42b983;
border:none;
color:white;
padding:10px 15px;
border-radius:6px;
cursor:pointer;
}

button:hover{
background:#369870;
}

</style>