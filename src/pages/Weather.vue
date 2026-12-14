<script setup>
import { onMounted, ref } from 'vue';
import axios from 'axios';
import WeatherCard from '../components/WeatherCard.vue';

const cities = [
  { name: 'Tallinn', latitude: 59.437, longitude: 24.7536 },
  { name: 'Tartu', latitude: 58.378, longitude: 26.729 },
  { name: 'Pärnu', latitude: 58.3859, longitude: 24.4971 },
  { name: 'Narva', latitude: 59.3797, longitude: 28.1791 },
];
const selectedCity = ref(cities[0].name);
const weather = ref(null);
const loading = ref(false);
const error = ref('');
let requestNumber = 0;

async function loadWeather() {
  const request = ++requestNumber;
  const city = cities.find(item => item.name === selectedCity.value);
  loading.value = true;
  error.value = '';
  weather.value = null;

  try {
    const response = await axios.get('https://api.open-meteo.com/v1/forecast', {
      params: {
        latitude: city.latitude,
        longitude: city.longitude,
        current: 'temperature_2m,apparent_temperature,relative_humidity_2m,wind_speed_10m,weather_code',
        timezone: 'Europe/Tallinn',
      },
    });
    if (request === requestNumber) weather.value = { ...response.data.current, city: city.name };
  } catch {
    if (request === requestNumber) error.value = 'Ilmaandmete laadimine ebaõnnestus. Proovi uuesti.';
  } finally {
    if (request === requestNumber) loading.value = false;
  }
}

onMounted(loadWeather);
</script>

<template>
  <div class="container content mt-5 px-4">
    <h1>Ilm Eestis</h1>
    <div class="field">
      <label class="label" for="city">Vali linn</label>
      <div class="control select">
        <select id="city" v-model="selectedCity" @change="loadWeather">
          <option v-for="city in cities" :key="city.name" :value="city.name">{{ city.name }}</option>
        </select>
      </div>
    </div>
    <div v-if="loading" class="notification is-info is-light" role="status">Ilmaandmete laadimine...</div>
    <div v-else-if="error" class="notification is-danger is-light" role="alert">
      <p>{{ error }}</p>
      <button class="button is-danger is-light" @click="loadWeather">Proovi uuesti</button>
    </div>
    <WeatherCard v-else-if="weather" :weather="weather" />
  </div>
</template>
