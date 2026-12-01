<!-- src/views/RickMortyAxios.vue -->
<!-- Ejemplo independiente (apuntes 4.3.5): personajes de Rick and Morty con Axios -->

<template>
  <div class="rick">
    <h1>Personajes de Rick and Morty</h1>

    <!-- Buscador: al enviar el formulario (Enter o botón) se hace la petición con params -->
    <form @submit.prevent="cargarPersonajes" class="buscador">
      <input
        v-model="busqueda"
        type="text"
        placeholder="Buscar por nombre (ej: rick)"
      />
      <button type="submit" :disabled="cargando">Buscar</button>
    </form>

    <!-- Estado de la petición: cargando, error o resultados -->
    <p v-if="cargando">Cargando personajes...</p>
    <p v-else-if="error" class="error">{{ error }}</p>

    <ul v-else class="personajes">
      <li v-for="personaje in personajes" :key="personaje.id" class="tarjeta">
        <img :src="personaje.image" :alt="personaje.name" />
        <h3>{{ personaje.name }}</h3>
        <p>{{ personaje.status }} · {{ personaje.species }}</p>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue"
import axios from "axios"

// Estado de los datos
const personajes = ref([])
const busqueda = ref("")

// Estado de la petición
const cargando = ref(false)
const error = ref("")

async function cargarPersonajes() {
  cargando.value = true
  error.value = ""

  try {
    // params construye la URL: .../character?name=rick
    // Si el buscador está vacío, no se filtra y devuelve la primera página.
    const respuesta = await axios.get("https://rickandmortyapi.com/api/character", {
      params: { name: busqueda.value }
    })
    // La respuesta es { info, results }: los personajes están en results
    personajes.value = respuesta.data.results
  } catch (err) {
    // Se informa del fallo sin dejar datos desactualizados
    personajes.value = []

    if (err.response && err.response.status === 404) {
      // Esta API responde 404 cuando la búsqueda no encuentra ningún personaje
      error.value = "No se encontraron personajes con ese nombre."
    } else {
      error.value = "No se pudieron cargar los personajes."
    }
    console.error(err)
  } finally {
    cargando.value = false
  }
}

// Primera carga cuando el componente se monta
onMounted(cargarPersonajes)
</script>

<style scoped>
.rick {
  max-width: 900px;
  margin: 0 auto;
  padding: 2rem 1rem;
  font-family: system-ui, sans-serif;
}

.buscador {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.buscador input {
  padding: 0.5rem 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.buscador button {
  padding: 0.5rem 1rem;
  border: none;
  background: #3a6;
  color: white;
  border-radius: 4px;
  cursor: pointer;
}

.buscador button:disabled {
  background: #999;
  cursor: not-allowed;
}

.error {
  color: #b00;
}

.personajes {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 1rem;
  list-style: none;
  padding: 0;
}

.tarjeta {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 0.75rem;
  text-align: center;
}

.tarjeta img {
  width: 100%;
  border-radius: 6px;
}

.tarjeta h3 {
  margin: 0.5rem 0 0.25rem;
  font-size: 1rem;
}

.tarjeta p {
  margin: 0;
  font-size: 0.85rem;
  color: #555;
}
</style>
