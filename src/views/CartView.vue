<template>

<div class="container">

<h1>Carrito</h1>

<div v-if="carrito.length===0">

<p>No hay productos en el carrito</p>

</div>

<div v-else>

<div class="item" v-for="p in carrito" :key="p.id">

<img :src="p.image">

<div>

<h3>{{ p.title }}</h3>

<p>${{ p.price }}</p>

</div>

<button @click="eliminarProducto(p.id)">
Eliminar
</button>

</div>

<h2 class="total">
Total: ${{ total }}
</h2>

</div>

</div>

</template>

<script>

export default{

name:"CartView",

props:[
"carrito",
"eliminarProducto"
],

computed:{

total(){

return this.carrito
.reduce((acc,p)=>acc+p.price,0)
.toFixed(2)

}

}

}

</script>

<style>

.container{
padding:40px;
}

.item{
display:flex;
align-items:center;
gap:20px;
border-bottom:1px solid #eee;
padding:15px 0;
}

.item img{
height:80px;
width:80px;
object-fit:contain;
}

button{
background:#e63946;
border:none;
color:white;
padding:8px 12px;
border-radius:6px;
cursor:pointer;
}

.total{
margin-top:20px;
}

</style>