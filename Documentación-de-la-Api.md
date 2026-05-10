# Documentación de la API

AirCheck Galicia consume dos servicios públicos de Open-Meteo:

- Geocoding API
- Air Quality API

La aplicación no necesita clave de API.

## Geocoding API

Se utiliza para buscar una ciudad por nombre y obtener sus coordenadas.

### Endpoint

```text
https://geocoding-api.open-meteo.com/v1/search
```

### Ejemplo de llamada

```text
https://geocoding-api.open-meteo.com/v1/search?name=A%20Coruña&count=1&language=es&format=json
```

### Parámetros usados

| Parámetro | Tipo | Descripción |
|---|---|---|
| `name` | String | Nombre de la ciudad buscada |
| `count` | Number | Número máximo de resultados |
| `language` | String | Idioma de la respuesta |
| `format` | String | Formato de la respuesta |

### Ejemplo de respuesta JSON

```json
{
  "results": [
    {
      "id": 3119841,
      "name": "La Coruña",
      "latitude": 43.37135,
      "longitude": -8.396,
      "country": "España"
    }
  ]
}
```

### Campos usados por la app

| Campo | Tipo | Uso |
|---|---|---|
| `name` | String | Nombre de la ciudad |
| `latitude` | Number | Latitud para consultar calidad del aire |
| `longitude` | Number | Longitud para consultar calidad del aire |
| `country` | String | País mostrado en el detalle |

## Air Quality API

Se utiliza para consultar la calidad del aire actual a partir de latitud y longitud.

### Endpoint

```text
https://air-quality-api.open-meteo.com/v1/air-quality
```

### Ejemplo de llamada

```text
https://air-quality-api.open-meteo.com/v1/air-quality?latitude=43.37&longitude=-8.40&current=european_aqi,pm10,pm2_5,nitrogen_dioxide,ozone,sulphur_dioxide,carbon_monoxide&timezone=Europe/Madrid
```

### Parámetros usados

| Parámetro | Tipo | Descripción |
|---|---|---|
| `latitude` | Number | Latitud de la ciudad |
| `longitude` | Number | Longitud de la ciudad |
| `current` | String | Variables actuales solicitadas |
| `timezone` | String | Zona horaria usada para la fecha |

### Variables solicitadas

| Variable | Tipo | Descripción |
|---|---|---|
| `european_aqi` | Number | Índice europeo de calidad del aire |
| `pm10` | Number | Partículas PM10 |
| `pm2_5` | Number | Partículas PM2.5 |
| `nitrogen_dioxide` | Number | Dióxido de nitrógeno |
| `ozone` | Number | Ozono |
| `sulphur_dioxide` | Number | Dióxido de azufre |
| `carbon_monoxide` | Number | Monóxido de carbono |

### Ejemplo de respuesta JSON

```json
{
  "latitude": 43.375,
  "longitude": -8.375,
  "generationtime_ms": 0.04,
  "utc_offset_seconds": 3600,
  "timezone": "Europe/Madrid",
  "current": {
    "time": "2026-05-10T12:00",
    "european_aqi": 35,
    "pm10": 12.4,
    "pm2_5": 7.2,
    "nitrogen_dioxide": 18.1,
    "ozone": 63.5,
    "sulphur_dioxide": 2.1,
    "carbon_monoxide": 156.0
  }
}
```

## Relación entre datos

La aplicación primero busca la ciudad para obtener sus coordenadas.

```text
Ciudad → coordenadas → calidad del aire
```

Después usa esas coordenadas para consultar la calidad del aire.

En el código, esta relación está centralizada en:

```text
AirRepository
```

El repositorio devuelve un objeto que agrupa:

```text
City + AirReading = CityAirData
```

## Archivos afectados si cambia la API

Si Open-Meteo cambia nombres de campos, formatos o endpoints, los archivos más afectados serían:

```text
lib/data/air_api.dart
lib/models/city.dart
lib/models/air_reading.dart
lib/data/air_repository.dart
```

Por ejemplo, si `pm2_5` cambiase de nombre, habría que modificar el parseo en `AirReading.fromJson`.