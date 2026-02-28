<template>

  <header class="py-3">
    <h1 class="text-center mt-5">Busca tus libros favoritos</h1>
  </header>

  <main class="container">
    <div class="alert alert-dismissible fade show" role="alert" v-if="message" :class="[color ? `alert-${color}` : '']">
      <strong>{{ message }}</strong>
      <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>
    </div>


    <section class="py-3">
      <div class="text-center">
        
        <p>Los mejores libros clásicos para ti, estes donde estes</p>
      </div>
      <div class="d-flex justify-content-center">

      </div>
    </section>

  </main>
</template>


<script setup>

import { defineProps } from 'vue';
defineProps(["message", "color"]);
</script>

<style scoped lang="css">
p {
  margin: 2px;
}

#booksSlidesOnly{
 
  width: 20%;
}


header {
  background: linear-gradient(135deg, var(--bg-primary) 0%, #ffffff 100%);
  padding: 5rem 0 4rem;
  text-align: center;
}

header h1 {
  font-family: var(--font-serif);
  font-size: clamp(3rem, 8vw, 5rem);
  font-weight: 300;
  color: var(--text-primary);
  margin: 0;
  letter-spacing: -0.04em;
  line-height: 1.1;
}


.alert {
  max-width: 600px;
  margin: 2rem auto 3rem;
  border: none;
  border-radius: var(--border-radius);
  padding: 1.5rem 2rem;
  box-shadow: var(--shadow-light);
  font-family: var(--font-sans);
  backdrop-filter: blur(10px);
}

.alert-success {
  background: rgba(46, 204, 113, 0.1);
  border-left: 4px solid #27ae60;
  color: var(--text-primary);
}

.alert-danger {
  background: rgba(231, 76, 60, 0.1);
  border-left: 4px solid #e74c3c;
  color: var(--text-primary);
}

.alert strong {
  font-weight: 600;
}

.btn-close {
  filter: invert(0.5);
  opacity: 0.7;
  transition: opacity 0.3s ease;
}

.btn-close:hover {
  opacity: 1;
}


main.container {
  max-width: 900px;
  padding: 4rem 1rem;
}

section {
  text-align: center;
  padding: 3rem 0;
}

section p {
  font-family: var(--font-sans);
  font-size: clamp(1.2rem, 3vw, 1.5rem);
  color: var(--text-secondary);
  margin: 0.75rem 0 1.5rem;
  line-height: 1.6;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
  opacity: 0.9;
}


@media (max-width: 768px) {
  header {
    padding: 4rem 0 3rem;
  }
  
  main.container {
    padding: 3rem 1rem;
  }
  
  section {
    padding: 2rem 0;
  }
}

</style>