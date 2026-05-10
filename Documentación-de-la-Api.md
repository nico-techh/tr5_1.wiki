# Documentación de la API

AirCheck Galicia consume dos servicios públicos de Open-Meteo:

1. Geocoding API
2. Air Quality API

La aplicación no necesita clave de API.

## 1. Geocoding API

Se utiliza para buscar una ciudad por nombre y obtener sus coordenadas.

### Endpoint

```text
https://geocoding-api.open-meteo.com/v1/search