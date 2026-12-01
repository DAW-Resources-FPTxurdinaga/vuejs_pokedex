# 📡 06. Peticiones con Axios

En el apartado anterior hicimos las peticiones con `fetch`. Ahora hacemos lo mismo con **Axios**, una librería externa que también hace peticiones HTTP y devuelve promesas. **No sustituye a `async/await`**: seguimos usándolos igual.

📄 **Archivos de este apartado:**

* `src/views/PokedexBloque5Axios.vue` → la pokédex cargada con Axios.
* `src/views/RickMortyAxios.vue` → ejemplo independiente con otra API (Rick and Morty).

🌐 **Ruta en la app:** `/axios` (la del ejemplo de Rick and Morty la añades tú, ver el apartado 4)

---

## 🎯 Objetivos del apartado

* Instalar y usar Axios (`npm install axios`, ya hecho en el apartado 00).
* Entender las diferencias entre `fetch` y Axios.
* Leer los datos desde `respuesta.data`.
* Enviar parámetros de consulta con `params`.
* Gestionar errores con `error.response`.

---

# 📌 1. ¿Qué aporta Axios frente a Fetch?

Ambas opciones son válidas. Axios simplifica algunas tareas habituales:

| Fetch | Axios |
|---|---|
| `fetch(url)` | `axios.get(url)` |
| `await respuesta.json()` | Los datos JSON ya están en `respuesta.data` |
| Hay que comprobar `respuesta.ok` para detectar errores HTTP | Rechaza la promesa por defecto ante códigos fuera de 2xx |
| Se construye la URL con `URLSearchParams` | Admite un objeto `params` para los parámetros de consulta |

**Ideas clave:**

* Con Axios no hace falta el `if (!respuesta.ok)`: si el servidor responde con error, entra en el `catch`.
* Es un error muy habitual escribir `respuesta.json()` con Axios. Los datos están en `respuesta.data`.
* Axios **no es una característica de Vue**: se usa en cualquier proyecto JavaScript. Y `fetch` sigue siendo una alternativa válida.

---

# 📌 2. La pokédex con Axios

La vista `PokedexBloque5Axios.vue` es la misma que la del apartado 05. Solo cambia la función que hace las peticiones:

```vue
<script setup>
import { ref, computed } from 'vue'
import axios from 'axios'
import PokemonCard from './PokemonCard.vue'

const pokemons = ref([])
const loading = ref(false)
const error = ref(null)

async function cargarPokemons() {
  loading.value = true
  error.value = null
  pokemons.value = []

  try {
    // 1) Lista de pokémon: solo trae nombre y url de cada uno
    const respuesta = await axios.get('https://pokeapi.co/api/v2/pokemon', {
      params: { limit: 20 }
    })
    const lista = respuesta.data.results

    // 2) Detalle de cada pokémon (tipos e imagen), uno tras otro
    const detalles = []
    for (const p of lista) {
      const detalle = await axios.get(p.url)
      detalles.push(detalle.data)
    }

    // 3) Nos quedamos solo con los datos que necesitamos
    pokemons.value = detalles.map(data => ({
      id: data.id,
      nombre: data.name,
      tipos: data.types.map(t => t.type.name),
      imagen: data.sprites.other['official-artwork'].front_default,
      favorito: false
    }))
  } catch (err) {
    console.error('Error al cargar con Axios:', err.message)
    error.value = 'No se pudieron cargar los pokémon. Inténtalo de nuevo más tarde.'
  } finally {
    loading.value = false
  }
}
</script>
```

La carga se lanza con el botón (`@click="cargarPokemons"`). En el ejemplo de Rick and Morty se lanza sola al montar el componente.

### `params` o escribir los datos en la URL

El resultado es el mismo (`.../pokemon?limit=20`):

```js
axios.get('https://pokeapi.co/api/v2/pokemon?limit=20')                   // en la URL
axios.get('https://pokeapi.co/api/v2/pokemon', { params: { limit: 20 } }) // con params
```

Con `params`, Axios añade el `?` y los `&` por nosotros y codifica los caracteres especiales (espacios, tildes…). Es más cómodo cuando los valores vienen de variables, por ejemplo `params: { name: busqueda.value }`. Para un valor fijo, escribirlo en la URL también es correcto.

### Bucle o `Promise.all`

La lista solo trae 20 nombres con su URL. Para obtener tipos e imagen hay que pedir **otras 20 peticiones**, una por pokémon.

* Con un **bucle `for` y `await`**, cada petición espera a que termine la anterior. Es lo más fácil de leer, pero más lento.
* Con **`Promise.all`**, las 20 peticiones salen a la vez y se espera a que terminen todas. Solo cambia el paso 2:

```js
const respuestas = await Promise.all(lista.map(p => axios.get(p.url)))
const detalles = respuestas.map(r => r.data)
```

Si una de las peticiones falla, falla el conjunto y se ejecuta el `catch`.

---

# 📌 3. Gestión de errores

Una petición puede fallar por problemas de red, por una respuesta HTTP de error o por parámetros incorrectos. Axios da información en el objeto de error:

```js
try {
  await axios.get('https://jsonplaceholder.typicode.com/posts/999999')
} catch (error) {
  if (error.response) {
    // El servidor respondió con un estado de error (por ejemplo, 404)
    console.error('Estado HTTP:', error.response.status)
  } else if (error.request) {
    // Se envió la petición, pero no hubo respuesta utilizable
    console.error('Sin respuesta del servidor')
  } else {
    console.error('Error al preparar la petición:', error.message)
  }
}
```

En una interfaz Vue, además de registrar el error, hay que **informar al usuario**: no se debe dejar la pantalla vacía sin explicación. Por eso las vistas tienen `loading` y `error`, y los muestran en la plantilla.

---

# 📌 4. Ejemplo independiente: Rick and Morty

`src/views/RickMortyAxios.vue` es un componente que no depende del resto de la pokédex (solo de `vue` y `axios`). Carga personajes de la [API de Rick and Morty](https://rickandmortyapi.com/documentation): `/api/character` devuelve un objeto con `info` y `results`.

Qué hace:

* Declara `personajes`, `busqueda`, `cargando` y `error` con `ref()`.
* Lanza una primera petición dentro de `onMounted()`.
* Usa `axios.get()` con `params` para buscar personajes por nombre.
* Muestra un mensaje durante la carga y otro si la petición falla.
* Si la búsqueda no encuentra nada, la API responde **404**; lo detectamos con `err.response.status` y mostramos un mensaje claro.
* Recorre `respuesta.data.results` con `v-for` y muestra las imágenes.

```js
async function cargarPersonajes() {
  cargando.value = true
  error.value = ''

  try {
    const respuesta = await axios.get('https://rickandmortyapi.com/api/character', {
      params: { name: busqueda.value }
    })
    personajes.value = respuesta.data.results
  } catch (err) {
    personajes.value = []
    if (err.response && err.response.status === 404) {
      error.value = 'No se encontraron personajes con ese nombre.'
    } else {
      error.value = 'No se pudieron cargar los personajes.'
    }
  } finally {
    cargando.value = false
  }
}

// Primera carga cuando el componente se monta
onMounted(cargarPersonajes)
```

Fíjate en la diferencia entre el **estado de los datos** (`personajes`) y el **estado de la petición** (`cargando` y `error`): los tres influyen en lo que ve el usuario.

Para verlo en la app, añade una ruta y un enlace en el menú:

```js
// src/router/index.js
import RickMortyAxios from '../views/RickMortyAxios.vue'
// ...dentro de routes:
{ path: '/rick-morty', name: 'rick-morty', component: RickMortyAxios },
```

```js
// src/App.vue, dentro del array enlaces
{ ruta: '/rick-morty', texto: '06b · Rick y Morty (Axios)' },
```

**Comprueba la petición:** abre las herramientas del navegador (F12 → Red/Network), haz una búsqueda e identifica la URL, el estado HTTP y el JSON recibido.

---

# 💡 Ampliación: instancia con `axios.create()`

Si todas las peticiones empiezan igual, se puede crear una **instancia** con la configuración común y reutilizarla:

```js
// src/utils/api.js
import axios from 'axios'

const api = axios.create({
  baseURL: 'https://pokeapi.co/api/v2',
  timeout: 10000
})

export default api
```

Entonces `api.get('/pokemon', { params: { limit: 20 } })` pide `https://pokeapi.co/api/v2/pokemon?limit=20`, y el `timeout` cancela la petición si tarda más de 10 segundos. En este proyecto no la usamos para mantener el código sencillo, pero es útil cuando hay muchas peticiones a la misma API.

---

# 🎨 Estilos

Los estilos de la pokédex son los mismos que en el apartado 05 (botón de carga, error y rejilla). Puedes copiarlos del archivo `PokedexBloque5Axios.vue`.

---

# 📝 Ejercicios

1. En `RickMortyAxios.vue`, cambia el diseño de las tarjetas y añade el identificador (`id`) del personaje.
2. Añade un contador de personajes encontrados.
3. Como ampliación, incorpora un selector de estado (`alive`, `dead`, `unknown`) y envíalo como otro parámetro de consulta (`params: { name: ..., status: ... }`).
4. En la pokédex, cambia el bucle por `Promise.all` y comprueba que la carga es más rápida.

---

# 🔗 Enlaces

🔙 **Volver al índice general**
[Ir al README](../README.md)

⏮️ **Apartado anterior**
[05 — Peticiones con fetch](./05-fetch.md)

⏭️ **Siguiente apartado**
[07 — Estado global con Pinia: login](./07-pinia-login.md)
