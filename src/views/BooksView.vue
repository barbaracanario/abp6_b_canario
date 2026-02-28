<template>

    <header class="py-3">
        <h1 class="text-center">Listado de libros</h1>
    </header>

    <main class="container">

        <section v-if="loginStore.currentUser.admin">
            <h2 class="text-center">Agregar un nuevo libro</h2>

            <form @submit.prevent="crearLibro">
                <div class="mb-2">
                    <label class="form-label">Titulo:</label>
                    <input type="text" name="titulo" class="form-control" required v-model="libro.titulo">
                </div>
                <div class="mb-2">
                    <label class="form-label">Autor:</label>
                    <input type="text" name="autor" class="form-control" required v-model="libro.autor">
                </div>
                <div class="mb-2">
                    <label class="form-label">Categoría:</label>
                    <select name="categoria" class="form-control" v-model="libro.categoria" required>
                        <option value="">Elige una opción...</option>
                        <option v-for="(categoria, index) in booksStore.categorias" :key="index" :value="categoria">{{
                            categoria }}
                        </option>
                    </select>
                </div>
                <div class="py-2">
                    <button type="submit" class="btn btn-primary">Crear</button>
                </div>

            </form>
        </section>

        <section>
            <p class="text-center">Conoce nuestro listado de libros clásicos</p>

            <ul>
                <li v-for="libro in booksStore.libros" :key="libro.id">
                    Titulo: {{ libro.titulo }} - Autor: {{ libro.autor }}
                    <router-link
                        :to="{ name: 'book-detail', params: { id: libro.id, titulo: libro.titulo, categoria: libro.categoria, autor: libro.autor, imagen: libro.imagen} }">
                        Ver detalle
                    </router-link>

                    <button v-if="loginStore.currentUser.admin" class="btn btn-danger mx-2"
                        @click="eliminarLibro(libro.id)">Eliminar</button>
                </li>
            </ul>
        </section>

    </main>


</template>


<script setup>
import { ref } from 'vue';
import { useBooksStore } from '@/stores/books.store.js';
import { useLoginStore } from '@/stores/login.store.js';

const booksStore = useBooksStore();
const loginStore = useLoginStore();

const libro = ref({
   
    id: "",
    titulo: "",
    autor: "",
    categoria: "", 
    imagen:"",
});

const resetLibro = () => {
    
    libro.value.id = "";
    libro.value.titulo = "";
    libro.value.autor = "";
    libro.value.categoria = "";
    libro.value.imagen = "";
}


const crearLibro = () => {

    let respuesta = booksStore.crearLibro(libro.value.titulo, libro.value.autor, libro.value.categoria, libro.value.imagen);

    if (respuesta.success) {
        resetLibro();
        alert(respuesta.success);
    } else {
        alert(respuesta.error);
    }
}


const eliminarLibro = (id) => {

    let respuesta = booksStore.eliminarLibro(id);
    if (respuesta.success) {
        alert(respuesta.success);
    } else {
        alert(respuesta.error);
    }
}

</script>

<style scoped lang="css">

header {
  background: var(--bg-primary);
  padding: 2rem 0;
  border-bottom: 1px solid var(--border-color);
}

header h1 {
  font-family: var(--font-serif);
  font-size: clamp(2rem, 5vw, 3.5rem);
  font-weight: 400;
  color: var(--text-primary);
  margin: 0;
  letter-spacing: -0.02em;
}

main.container {
  max-width: 800px;
  padding: 3rem 1rem;
  background: var(--bg-secondary);
  min-height: 70vh;
}

/* Formulario admin: Elegante y espacioso */
section h2 {
  font-family: var(--font-serif);
  font-size: 2rem;
  text-align: center;
  color: var(--text-primary);
  margin-bottom: 2.5rem;
}

form {
  background: var(--bg-primary);
  padding: 2.5rem;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow-light);
  margin-bottom: 3rem;
}

.form-label {
  font-family: var(--font-sans);
  font-weight: 500;
  color: var(--text-primary);
  margin-bottom: 0.75rem;
  display: block;
}

.form-control, select.form-control {
  background: var(--bg-secondary);
  border: 2px solid var(--border-color);
  border-radius: var(--border-radius);
  padding: 1rem 1.25rem;
  font-size: 1rem;
  transition: all 0.3s ease;
  box-shadow: 0 2px 4px rgba(0,0,0,0.04);
}

.form-control:focus, select.form-control:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 0.25rem rgba(212, 165, 116, 0.15);
  outline: none;
  transform: translateY(-1px);
}

.btn {
  border-radius: var(--border-radius);
  padding: 1rem 2rem;
  font-weight: 500;
  transition: all 0.3s ease;
  box-shadow: var(--shadow-light);
}

.btn-primary {
  background: var(--accent);
  border-color: var(--accent);
}

.btn-primary:hover {
  background: #c2935c;
  border-color: #c2935c;
  transform: translateY(-2px);
  box-shadow: var(--shadow-hover);
}

.btn-danger {
  background: #dc3545;
  border-color: #dc3545;
}

.btn-danger:hover {
  background: #c82333;
  transform: translateY(-2px);
}

/* Lista de libros: Cards limpias */
ul {
  list-style: none;
  padding: 0;
}

li {
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: var(--border-radius);
  padding: 1.75rem;
  margin-bottom: 1rem;
  box-shadow: var(--shadow-light);
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}

li:hover {
  box-shadow: var(--shadow-hover);
  transform: translateY(-4px);
}

li a {
  color: var(--accent);
  text-decoration: none;
  font-weight: 500;
  padding: 0.5rem 1rem;
  border: 1px solid var(--accent);
  border-radius: 8px;
  transition: all 0.3s ease;
}

li a:hover {
  background: var(--accent);
  color: var(--bg-secondary);
}

/* Responsive */
@media (max-width: 768px) {
  main.container {
    padding: 2rem 1rem;
  }
  
  form {
    padding: 2rem;
  }
  
  li {
    flex-direction: column;
    text-align: center;
  }
}
</style>