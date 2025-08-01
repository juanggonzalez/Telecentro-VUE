<script setup lang="ts">
import { ref, computed } from 'vue';
import UserCard from './UserCard.vue';

// ESTADO REACTIVO DEL COMPONENTE PADRE
// Usamos `ref` para crear un array de usuarios reactivo. 
// Cada objeto tiene un `id` único para poder identificarlo.
const users = ref([
    { id: 1, userName: 'María García', userEmail: 'maria.garcia@email.com', isActive: true },
    { id: 2, userName: 'Juan Pérez', userEmail: 'juan.perez@email.com', isActive: false },
    { id: 3, userName: 'Ana López', userEmail: 'ana.lopez@email.com', isActive: true },
    { id: 4, userName: 'Pedro Rodríguez', userEmail: 'pedro.rodriguez@email.com', isActive: false },
]);

// PROPIEDADES COMPUTADAS
// `computed` para contar los usuarios activos. Se recalcula automáticamente
// cada vez que el array `users` cambia.
const activeUsersCount = computed(() => {
    return users.value.filter(user => user.isActive).length;
});

// MÉTODOS
// Método que se llama cuando un hijo emite el evento 'toggle-status'.
// Recibe el `userId` y encuentra al usuario en el array para cambiar su estado.
const toggleUserStatus = (userId: number) => {
    const user = users.value.find(u => u.id === userId);
    if (user) {
        user.isActive = !user.isActive;
    }
};

</script>

<template>
    <div class="user-card-container-wrapper">
        <!-- 
        Se usa el `activeUsersCount` para mostrar la cantidad de usuarios activos.
        -->
        <h1 class="user-card-container-title">
            Lista de usuarios ({{ activeUsersCount }} activos)
        </h1>

        <div class="user-card-container">
            <!-- 
            Usamos `v-for` para iterar sobre el array reactivo `users`.
            - `:key="user.id"`: Es crucial para que Vue pueda rastrear cada elemento.
            - Enviamos las props de cada usuario al componente `UserCard`.
            - `@toggle-status="toggleUserStatus"`: Escuchamos el evento `toggle-status` 
              emitido por el hijo y llamamos al método del padre `toggleUserStatus`.
            -->
            <UserCard v-for="user in users" :key="user.id" :user-id="user.id" :user-name="user.userName"
                :user-email="user.userEmail" :is-active="user.isActive" @toggle-status="toggleUserStatus" />
        </div>
    </div>
</template>

<style scoped>
.user-card-container-wrapper {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 2rem;
}

.user-card-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    padding: 2rem;
    border-radius: 1rem;
    box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -4px rgba(0, 0, 0, 0.1);
    background-color: #2b8b8763;
    max-width: 1200px;
    width: 100%;
}

.user-card-container-title {
    font-size: 2rem;
    font-weight: bold;
    color: #1f2937;
    margin-bottom: 2rem;
    text-align: center;
    padding: 2rem;
    border-radius: 1rem;
    box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -4px rgba(0, 0, 0, 0.1);
    width: 100%;
    max-width: 1200px;
    background-color: #2b8b8763;
}
</style>
