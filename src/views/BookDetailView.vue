<template>

    <header class="py-3 text-center">
        <h1>{{ titulo }}</h1>
    </header>

    <main class="container">
        <section>
            <div class="portada-container">
                <img :src="`/${imagen}`" class="portada-img" @error="onImageError" />
            </div>

            <div class="mt-3 text-center">
                <h2>Autor: {{ autor }}</h2>
                <p>Categoría: {{ categoria }}</p>
                <p>ID Libro: {{ id }}</p>
            </div>
        </section>
        <div class="py-3">
            <button class="btn btn-primary" @click="volver">Volver</button>
        </div>
    </main>
</template>


<script setup>
import { useRouter } from 'vue-router';
import { ref, defineProps } from 'vue';

const router = useRouter()

const props = defineProps({
    id: String,
    titulo: String,
    autor: String,
    categoria: String,
    imagen: String
});

const imagenSrc = ref(props.imagen || '/img/default-book.jpg')

const onImageError = () => {
    imagenSrc.value = '/img/default-book.jpg'
}

const volver = () => {
    router.go(-1);
}

</script>

<style scoped lang="css">
header {
    background: linear-gradient(135deg, var(--bg-primary) 0%, #ffffff 100%);
    padding: 4rem 0 3rem;
    text-align: center;
    position: relative;
    overflow: hidden;
}

header::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--border-color), transparent);
}

header h1 {
    font-family: var(--font-serif);
    font-size: clamp(2.5rem, 7vw, 4.5rem);
    font-weight: 300;
    color: var(--text-primary);
    margin: 0 0 0.5rem 0;
    letter-spacing: -0.03em;
    opacity: 0.9;
}

header h2 {
    font-family: var(--font-serif);
    font-size: clamp(1.75rem, 5vw, 3rem);
    font-weight: 400;
    color: var(--text-primary);
    margin: 0;
    letter-spacing: -0.01em;
}

main.container {
    max-width: 700px;
    padding: 4rem 1rem;
    background: var(--bg-secondary);
}


section {
    text-align: center;
}

section>div {
    background: var(--bg-primary);
    padding: 4rem 3rem;
    border-radius: var(--border-radius);
    box-shadow: var(--shadow-light);
    margin: 2rem auto;
    max-width: 600px;
    border: 1px solid var(--border-color);
}

section h2 {
    font-family: var(--font-serif);
    font-size: clamp(1.5rem, 4vw, 2.5rem);
    color: var(--text-primary);
    margin: 0 0 1.5rem 0;
    font-weight: 400;
}

section p {
    font-family: var(--font-sans);
    font-size: 1.25rem;
    color: var(--text-secondary);
    margin: 1.25rem 0;
    font-weight: 300;
    line-height: 1.6;
}

section p strong {
    color: var(--text-primary);
}


div.py-3 {
    text-align: center;
    padding: 2rem 0 !important;
}

.btn-primary {
    border-radius: var(--border-radius);
    padding: 1.25rem 3rem;
    font-family: var(--font-sans);
    font-size: 1.1rem;
    font-weight: 500;
    background: var(--accent);
    border: 2px solid var(--accent);
    box-shadow: var(--shadow-light);
    transition: all 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    position: relative;
    overflow: hidden;
}

.btn-primary:hover {
    background: #c2935c;
    border-color: #c2935c;
    transform: translateY(-4px) scale(1.02);
    box-shadow: var(--shadow-hover);
}

.btn-primary:active {
    transform: translateY(-2px);
}

.portada-container {
    margin-bottom: 3rem;
    display: block;
    max-width: 400px;
    position: relative;
}

.portada-img {
    width: 100%;
    height: 500px;
    object-fit: cover;
    border-radius: var(--border-radius);
    box-shadow: var(--shadow-hover);
    border: 8px solid var(--bg-secondary);
}


.info-container {
    background: var(--bg-primary);
    padding: 3rem;
    border-radius: var(--border-radius);
    box-shadow: var(--shadow-light);
    margin: 2rem auto;
    margin-top: 2rem;
    max-width: 600px;
    border: 1px solid var(--border-color);
}



@media (max-width: 768px) {
    header {
        padding: 3rem 0 2rem;
    }

    main.container {
        padding: 2.5rem 1rem;
    }

    section>div {
        padding: 3rem 2rem;
        margin: 1.5rem auto;
    }
}
</style>