<script lang="ts" setup>
import type { Map as MapboxGl } from "mapbox-gl";

useHead({
  title: "Roga's 3D Map App",
  htmlAttrs: { lang: "en" },
  meta: [
    { name: "description", content: "An interactive 3D terrain map centered on your location." },
  ],
});

const MAP_ID = "TheMap";
const FALLBACK_CENTER: [number, number] = [-125.6, 49.65]; // Vancouver Island
const LOCATION_ZOOM = 12;

const coords = ref<{ latitude: number; longitude: number } | null>(null);
const locationMessage = ref<string | null>(null);
const map = shallowRef<MapboxGl | null>(null);

const mapOptions = {
  style: "mapbox://styles/ryanroga/cla4jnruj000s15ruek5x1j0q",
  center: FALLBACK_CENTER,
  zoom: 6.5,
  pitch: 60,
  maxPitch: 85,
};

// Adds terrain and sky only when the custom style does not already define them.
const enable3D = (instance: MapboxGl) => {
  if (!instance.getSource("mapbox-dem")) {
    instance.addSource("mapbox-dem", {
      type: "raster-dem",
      url: "mapbox://mapbox.mapbox-terrain-dem-v1",
      tileSize: 512,
      maxzoom: 14,
    });
  }
  if (!instance.getTerrain()) {
    instance.setTerrain({ source: "mapbox-dem", exaggeration: 1.5 });
  }
  if (!instance.getLayer("sky")) {
    instance.addLayer({
      id: "sky",
      type: "sky",
      paint: {
        "sky-type": "atmosphere",
        "sky-atmosphere-sun-intensity": 15,
      },
    });
  }
};

useMapbox(MAP_ID, (instance) => {
  enable3D(instance);
  map.value = instance;
});

// Fly to the user once both the map and their position are available.
watch([map, coords], ([instance, position]) => {
  if (!instance || !position) return;
  instance.flyTo({
    center: [position.longitude, position.latitude],
    zoom: LOCATION_ZOOM,
    essential: true,
  });
});

const geolocationErrorMessages: Record<number, string> = {
  1: "Location access was denied, so the map is showing a default area.",
  2: "Your location is unavailable, so the map is showing a default area.",
  3: "Finding your location timed out, so the map is showing a default area.",
};

onMounted(() => {
  if (!navigator.geolocation) {
    locationMessage.value = "This browser does not support geolocation, so the map is showing a default area.";
    return;
  }
  navigator.geolocation.getCurrentPosition(
    (position) => {
      coords.value = {
        latitude: position.coords.latitude,
        longitude: position.coords.longitude,
      };
    },
    (err) => {
      locationMessage.value = geolocationErrorMessages[err.code] ?? err.message;
    },
    { timeout: 10000, maximumAge: 5 * 60 * 1000 },
  );
});
</script>

<template>
  <div class="h-dvh bg-gray-500">
    <MapboxMap
      :map-id="MAP_ID"
      class="absolute inset-0 h-full w-full"
      :options="mapOptions"
    >
      <MapboxNavigationControl :options="{ visualizePitch: true }" />
      <MapboxGeolocateControl
        :options="{ trackUserLocation: true, showUserHeading: true }"
      />
      <MapboxFullscreenControl />
      <MapboxScaleControl position="bottom-left" />
    </MapboxMap>

    <p
      v-if="locationMessage"
      role="status"
      class="absolute bottom-8 left-1/2 z-10 max-w-sm -translate-x-1/2 rounded bg-black/70 px-4 py-2 text-center text-sm text-white shadow"
    >
      {{ locationMessage }}
    </p>
  </div>
</template>
