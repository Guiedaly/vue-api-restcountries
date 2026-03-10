<script setup>
import { ref, onMounted, computed } from "vue"

const paises = ref([])
const cargando = ref(true)
const busqueda = ref("")
const continenteSeleccionado = ref("")
const paisSeleccionado = ref(null)

onMounted(async () => {
  try{
    const respuesta = await fetch(
      "https://restcountries.com/v3.1/all?fields=name,flags,capital,region,subregion,population,languages"
    )

    const datos = await respuesta.json()

    paises.value = datos
  }catch(error){
    console.log(error)
  }finally{
    cargando.value = false
  }
})

const continentes = computed(() => {
  const regiones = paises.value.map(p => p.region)
  return [...new Set(regiones)]
})

const paisesFiltrados = computed(() => {
  return paises.value.filter(pais => {

    const coincideBusqueda =
      pais.name.common.toLowerCase().includes(busqueda.value.toLowerCase())

    const coincideRegion =
      continenteSeleccionado.value === "" ||
      pais.region === continenteSeleccionado.value

    return coincideBusqueda && coincideRegion
  })
})

function seleccionarPais(pais){
  paisSeleccionado.value = pais
}

function regresar(){
  paisSeleccionado.value = null
}
</script>

<template>

<div class="container">

<h1>🌍 Explorador de Países</h1>

<!-- DETALLE DEL PAÍS -->

<div v-if="paisSeleccionado">

<button class="btn" @click="regresar">⬅ Regresar</button>

<img :src="paisSeleccionado.flags.png" class="banderaGrande">

<h2>{{ paisSeleccionado.name.common }}</h2>

<p><b>Capital:</b> {{ paisSeleccionado.capital?.[0] }}</p>
<p><b>Región:</b> {{ paisSeleccionado.region }}</p>
<p><b>Subregión:</b> {{ paisSeleccionado.subregion }}</p>
<p><b>Población:</b> {{ paisSeleccionado.population.toLocaleString() }}</p>

</div>

<!-- LISTA DE PAÍSES -->

<div v-else>

<div class="filtros">

<input
v-model="busqueda"
placeholder="Buscar país..."
class="input"
/>

<select v-model="continenteSeleccionado" class="input">

<option value="">Todos los continentes</option>

<option
v-for="c in continentes"
:key="c"
:value="c"
>
{{ c }}
</option>

</select>

</div>

<p v-if="cargando">Cargando países...</p>

<div v-else class="grid">

<div
class="card"
v-for="pais in paisesFiltrados"
:key="pais.name.common"
@click="seleccionarPais(pais)"
>

<img :src="pais.flags.png">

<h3>{{ pais.name.common }}</h3>

<p>{{ pais.region }}</p>

</div>

</div>

</div>

</div>

</template>

<style>

body{
font-family: Arial;
background:#f4f6f9;
}

.container{
width:90%;
margin:auto;
text-align:center;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fill,minmax(200px,1fr));
gap:20px;
}

.card{
background:white;
padding:15px;
border-radius:10px;
box-shadow:0 2px 8px rgba(0,0,0,0.2);
cursor:pointer;
transition:0.3s;
}

.card:hover{
transform:scale(1.05);
}

.card img{
width:100%;
height:120px;
object-fit:cover;
}

.banderaGrande{
width:300px;
margin:20px;
}

.input{
padding:10px;
margin:10px;
}

.btn{
padding:10px 20px;
background:#3498db;
color:white;
border:none;
border-radius:5px;
cursor:pointer;
}

</style>