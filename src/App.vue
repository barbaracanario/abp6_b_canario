<template>

  <nav class="d-flex justify-content-center align-items-center py-3 nav-libros" >
    
    <RouterLink to="/" class="mx-2">Home</RouterLink>
    <RouterLink to="/books" class="mx-2">Libros</RouterLink>

    <RouterLink to="/profile" class="mx-2" v-if="loginStore.sesion">Mi perfil</RouterLink>

    <RouterLink to="/login" class="mx-2" v-if="!loginStore.sesion">Login</RouterLink>

    <a href="" @click.prevent="logout" v-if="loginStore.sesion" >Logout</a>
  </nav>


  <RouterView />


</template>


<script setup>
import { RouterLink, RouterView } from 'vue-router'

import { useLoginStore } from '@/stores/login.store.js';
import { useRouter } from 'vue-router';

const router = useRouter();

const loginStore = useLoginStore();


const logout = () => {
  loginStore.$reset();
  router.push({ name: 'home', params: { message: 'Sesión cerrada correctamente', color: 'success' } });
}


</script>


<style>

:root {
  --bg-primary: #ffffff;
  --bg-secondary: #ffffff;
  --text-primary: #2c1810;
  --text-secondary: #6b5e4a;
  --accent: #e6b98c;
  --border-color: #e8e3d8;
  --shadow-light: 0 4px 12px rgba(0,0,0,0.08);
  --shadow-hover: 0 8px 24px rgba(0,0,0,0.12);
  --border-radius: 12px;
  --font-serif: 'Georgia', 'Times New Roman', serif;
  --font-sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--font-sans);
  background: var(--bg-primary);
  color: var(--text-primary);
  line-height: 1.6;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

nav{
   background-color:#c2935c;
}

.nav-libros a {
 text-decoration: none;
 color: rgb(254, 254, 254);
 margin-top: 1rem; 

}

</style>
