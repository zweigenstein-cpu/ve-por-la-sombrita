# Ve por la Sombrita
Aplicación nativa para Android que optimiza rutas peatonales buscando la máxima sombra.
# ve-por-la-sombrita

## Mapa de ruta y sombras

- La app abre `MapActivity` y solicita una ruta peatonal real a Google Directions API.
- También dibuja polígonos grises semitransparentes con las sombras proyectadas de edificios de ejemplo.
- Si falla Directions (sin clave, red o cuota), usa una ruta de ejemplo como fallback.
- Selecciona origen y destino tocando el mapa (dos taps).

Configura tu clave de Google Maps en `app/src/main/res/values/strings.xml`:

`google_maps_api_key`

Debes tener habilitadas en Google Cloud:

- Maps SDK for Android
- Directions API

