<template>

    <header class="py-3">
        <h1 class="text-center">Página login</h1>
    </header>

    <main class="container">
        <div class="alert alert-info alert-dismissible fade show" role="alert" v-if="message"
            :class="[color ? `alert-${color}` : '']">
            <strong>{{ message }}</strong>
            <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>
        </div>


        <form @submit.prevent="login">
            <div class="mb-3">
                <label class="form-label">Email:</label>
                <input type="text" class="form-control" name="email" required v-model="usuario.email">
            </div>
            <div class="mb-3">
                <label class="form-label">Password:</label>
                <input type="password" class="form-control" name="password" required v-model="usuario.password">
            </div>
            <div class="py-3">
                <button class="btn btn-primary">Login</button>
            </div>

            <!-- <div class="text-center" v-show="spinner">
                <div class="spinner-border" role="status">
                </div>
                <p>Redireccionando a home...</p>
            </div> -->
        </form>

    </main>
</template>


<script setup>
import { ref, defineProps } from 'vue';
import { useRouter } from 'vue-router';
import { useLoginStore } from '@/stores/login.store.js';

defineProps(["message", "color"]);

const loginStore = useLoginStore();



const router = useRouter();

const usuario = ref({
    email: "pedro@gmail.com",
    password: "123456"
});





const login = () => {

    let respuesta = loginStore.login(usuario.value.email, usuario.value.password);

    if (respuesta.success) {
        router.push({
            name: "home", params: {
                message: respuesta.success,
                color: 'success',
            },
        });

    } else {
        alert(respuesta.error);
    }

}

</script>

<style scoped lang="css">
header {
  background: var(--bg-primary);
  padding: 3rem 0;
  text-align: center;
  border-bottom: 1px solid var(--border-color);
}

header h1 {
  font-family: var(--font-serif);
  font-size: clamp(2rem, 6vw, 3.5rem);
  font-weight: 400;
  color: var(--text-primary);
  margin: 0;
}


.alert {
  max-width: 500px;
  margin: 2rem auto 0;
  border: none;
  border-radius: var(--border-radius);
  padding: 1.25rem 1.75rem;
  box-shadow: var(--shadow-light);
  backdrop-filter: blur(8px);
}

.alert-info {
  background: rgba(52, 152, 219, 0.08);
  border-left: 4px solid #3498db;
}

.alert-success {
  background: rgba(46, 204, 113, 0.08);
  border-left: 4px solid #27ae60;
}

.alert-danger {
  background: rgba(231, 76, 60, 0.08);
  border-left: 4px solid #e74c3c;
}

.btn-close {
  filter: grayscale(1) opacity(0.6);
  border-radius: 50%;
  width: 24px;
  height: 24px;
}


main.container {
  max-width: 450px; 
  padding: 4rem 1rem;
}

form {
  background: var(--bg-secondary);
  padding: 3rem 2.5rem;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow-light);
  border: 1px solid var(--border-color);
}

.form-label {
  font-family: var(--font-sans);
  font-weight: 500;
  color: var(--text-primary);
  margin-bottom: 0.875rem;
  display: block;
  font-size: 1.05rem;
  letter-spacing: -0.01em;
}

.form-control {
  background: var(--bg-primary);
  border: 2px solid var(--border-color);
  border-radius: calc(var(--border-radius) * 0.7);
  padding: 1.125rem 1.25rem;
  font-size: 1.05rem;
  transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
  height: 56px;
}

.form-control:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 0.3rem rgba(212, 165, 116, 0.15), var(--shadow-light);
  transform: translateY(-1px);
  background: var(--bg-secondary);
  outline: none;
}

.form-control::placeholder {
  color: var(--text-secondary);
  opacity: 0.8;
}


.btn-primary {
  width: 100%;
  border-radius: var(--border-radius);
  padding: 1.25rem;
  font-family: var(--font-sans);
  font-size: 1.125rem;
  font-weight: 500;
  background: #c2935c;
  border: none;
  box-shadow: var(--shadow-light);
  transition: all 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.btn-primary:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-hover);
  background: linear-gradient(135deg, #c2935c, #a8824e);
}

.btn-primary:active {
  transform: translateY(-1px);
}


@media (max-width: 576px) {
  form {
    padding: 2.5rem 2rem;
    margin: 0 1rem;
  }
}

</style>