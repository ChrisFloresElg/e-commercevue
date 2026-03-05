<template>

  <nav class="navbar">

    <h2 class="logo">E-commerce Básica</h2>

    <div class="links">
      <router-link to="/">Inicio</router-link>

      <router-link to="/cart">
        Carrito 🛒 ({{ carrito.length }})
      </router-link>
    </div>

  </nav>

  <router-view
    :carrito="carrito"
    :agregarCarrito="agregarCarrito"
    :eliminarProducto="eliminarProducto"
  />

</template>

<script>
export default {

  data(){
    return{
      carrito: JSON.parse(localStorage.getItem("carrito")) || []
    }
  },

  methods:{

    agregarCarrito(producto){

      this.carrito.push(producto)

      localStorage.setItem(
        "carrito",
        JSON.stringify(this.carrito)
      )

    },

    eliminarProducto(id){

      this.carrito = this.carrito.filter(
        p => p.id !== id
      )

      localStorage.setItem(
        "carrito",
        JSON.stringify(this.carrito)
      )

    }

  }

}
</script>

<style>

body{
  margin:0;
  font-family:Arial, Helvetica, sans-serif;
}

.navbar{
  background:#1f2937;
  color:white;
  padding:15px 40px;
  display:flex;
  justify-content:space-between;
  align-items:center;
}

.logo{
  margin:0;
}

.links a{
  color:white;
  margin-left:20px;
  text-decoration:none;
  font-weight:bold;
}

.links a.router-link-active{
  color:#42b983;
}

</style>