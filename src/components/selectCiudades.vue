<template>
    <div class="container d-flex justify-content-center my-3">
        <div class="col-4">

            <select @change="seleccionarCiudad" class="select-personalizado form-select my-5"
                aria-label="Default select example">

                <option selected>Selecciona una ciudad...</option>

                <option v-for="ciudad in ciudades" :key="ciudad.id" :value="ciudad.nombre">
                    {{ ciudad.nombre }}
                </option>
            </select>
        </div>
    </div>
</template>

<script setup>
defineProps({
    ciudades: Array
})

const emit = defineEmits(['seleccionar'])
const seleccionarCiudad = (event) => {
    emit('seleccionar', event.target.value)
}
</script>

<style scoped>
.select-personalizado {
    appearance: none;
    background-color: #ffffff;
    border: 2px solid #e0e0e0;
    border-radius: 15px;
    padding: 12px 30px 12px 20px;
    font-size: 15px;
    transition: all 0.3s ease;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    cursor: pointer;
}


.select-personalizado:hover {
    border-color: #0d6efd;
}


.select-personalizado:focus {
    border-color: #6610f2;
    box-shadow: 0 0 0 0.25rem rgba(102, 16, 242, 0.2);
    outline: none;
}


</style>