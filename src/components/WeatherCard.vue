<script setup>
import { computed } from 'vue';

const props = defineProps({
  weather: { type: Object, required: true },
});

const description = computed(() => {
  const code = props.weather.weather_code;
  if (code === 0) return 'Selge';
  if ([1, 2, 3].includes(code)) return 'Pilvine';
  if ([45, 48].includes(code)) return 'Udu';
  if ([51, 53, 55, 56, 57].includes(code)) return 'Uduvihm';
  if ([61, 63, 65, 66, 67, 80, 81, 82].includes(code)) return 'Vihm';
  if ([71, 73, 75, 77, 85, 86].includes(code)) return 'Lumi';
  if ([95, 96, 99].includes(code)) return 'Äike';
  return 'Ilmaolud teadmata';
});
</script>

<template>
  <div class="card" style="max-width: 32rem">
    <div class="card-content">
      <p class="title is-4">{{ weather.city }}</p>
      <p class="subtitle is-5">{{ description }}</p>
      <p class="title is-2">{{ weather.temperature_2m }} °C</p>
      <p>Tundub nagu {{ weather.apparent_temperature }} °C</p>
      <p>Õhuniiskus: {{ weather.relative_humidity_2m }}%</p>
      <p>Tuule kiirus: {{ weather.wind_speed_10m }} km/h</p>
    </div>
  </div>
</template>
