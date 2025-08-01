<script setup lang="ts">
import { ref, computed } from 'vue';

// PROPIEDADES (PROPS) DEL COMPONENTE
// Se define una interfaz para asegurar que las props tengan un tipo de dato específico (tipificación fuerte).
interface UserProps {
    userId: number;
    userName: string;
    userEmail: string;
    isActive: boolean;
}

// `withDefaults` nos permite asignar valores predeterminados a las props.
const props = withDefaults(defineProps<UserProps>(), {
    userId: 0,
    userName: 'Usuario Anónimo',
    userEmail: 'correo@ejemplo.com',
    isActive: false,
});

// EVENTOS (EMITS)
// `defineEmits` declara los eventos personalizados que este componente puede
// "emitir" o enviar a su componente padre.
// El evento 'toggle-status' ahora envía el `userId` como argumento.
const emits = defineEmits<{
    (e: 'toggle-status', userId: number): void;
}>();

// ESTADO REACTIVO
// `ref` crea una variable reactiva para el estado del hover.
const isHovered = ref(false);

// PROPIEDADES COMPUTADAS
// `computed` crea una propiedad que se recalcula automáticamente.
// Depende de la prop `isActive` que ahora es la única fuente de verdad para el estado.
const statusText = computed(() => {
    return props.isActive ? 'Activo' : 'Inactivo';
});

</script>

<template>
    <div 
        class="user-card" 
        :class="{ 'is-active': props.isActive, 'is-hovered': isHovered }"
        @mouseover="isHovered = true"
        @mouseleave="isHovered = false"
    >
        <div class="user-info">
            <h3 class="user-name">{{ props.userName }}</h3>
            <p class="user-email">{{ props.userEmail }}</p>
            <p class="user-status">Estado: {{ statusText }}</p>
        </div>
        
        <div class="user-actions">
            <button @click="emits('toggle-status', props.userId)" class="toggle-button">
                Cambiar Estado
            </button>
        </div>
    </div>
</template>

<style scoped>
.user-card {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 2rem;
    padding: 1.5rem 2rem;
    border-radius: 1rem;
    box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -4px rgba(0, 0, 0, 0.1);
    background-color: #fff;
    border-left: 6px solid #e5e7eb;
    transition: all 0.3s ease-in-out;
}

.user-card.is-active {
    border-left: 6px solid #22c55e;
    background-color: #f0fdf4;
}

.user-card.is-hovered {
    transform: translateY(-5px);
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.1);
}

.user-info {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
}

.user-name {
    font-size: 1.5rem;
    font-weight: 700;
    color: #1f2937;
    margin: 0;
}

.user-email {
    font-size: 1rem;
    color: #6b7280;
    margin: 0;
}

.user-status {
    font-size: 0.875rem;
    color: #374151;
    font-style: italic;
    font-weight: 500;
    margin: 0;
}

.toggle-button {
    padding: 10px;
    border-radius: 0.5rem;
    border: none;
    background-color: #2a8a85c4;
    color: #fff;
    cursor: pointer;
    font-weight: 600;
    transition: background-color 0.2s ease;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
    max-width: 100px;
}

.toggle-button:hover {
    background-color: #2c8a7a;
}
</style>
