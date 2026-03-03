<template>
    <div class="container d-flex justify-content-center align-items-center">
        <div class="weather-card">

            <div class="temperatura">
                <img :src="climaTemplado" alt="Clima" class="img-clima" />
                {{ hoy }}°C
            </div>

            <div class="ciudad">
                {{ ciudad }}
            </div>

            <div class="divisor"></div>

            <div class="dias">
                <div class="dia">
                    <span class="titulo">Hoy</span>
                    <span class="valor">{{ hoy }}°C</span>
                </div>

                <div class="dia">
                    <span class="titulo">Mañana</span>
                    <span class="valor">{{ manana }}°C</span>
                </div>
            </div>

        </div>
    </div>
</template>

<script setup>
import climaTemplado from '@/assets/img/clima-templado.png'
defineProps({
    ciudad: String,
    hoy: String,
    manana: String
})
</script>
<style scoped>
.img-clima {
    width: 120px;
    margin: 10px 0;
}
.weather-card {
    width: 340px;
    padding: 40px 30px;
    border-radius: 35px;
    background: linear-gradient(180deg, #63d2c6, #6a63b6);
    color: white;
    text-align: center;
    box-shadow: 0 30px 60px rgba(0, 0, 0, 0.25);
}

/* Temperatura grande */
.temperatura {
    font-size: 60px;
    font-weight: 600;
    margin-bottom: 10px;
}

/* Ciudad */
.ciudad {
    font-size: 24px;
    font-weight: 300;
    margin-bottom: 30px;
}

/* Línea divisora */
.divisor {
    height: 2px;
    background: rgba(255, 255, 255, 0.3);
    margin: 20px 0;
}

/* Contenedor días */
.dias {
    display: flex;
    justify-content: space-between;
}

/* Cada día */
.dia {
    display: flex;
    flex-direction: column;
    gap: 2px;
}

.titulo {
    font-size: 14px;
    opacity: 0.8;
}

.valor {
    font-size: 18px;
    font-weight: 500;
}
</style>