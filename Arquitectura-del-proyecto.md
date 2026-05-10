# Arquitectura del proyecto

AirCheck Galicia está organizada siguiendo una arquitectura MVVM. Esta estructura separa la interfaz, la lógica de estado, el acceso a datos y los modelos.

## Flujo general

```text
Vista → ViewModel → Repositorio → API → Open-Meteo
```

La vista observa el estado del ViewModel.  
El ViewModel pide los datos al repositorio.  
El repositorio combina la búsqueda de ciudad con la consulta de calidad del aire.  
La clase API realiza las peticiones HTTP a Open-Meteo.

## Capas del proyecto

### API

Archivo:

```text
lib/data/air_api.dart
```

Responsabilidad:

- Hacer peticiones HTTP a Open-Meteo.
- Aplicar timeout.
- Decodificar JSON.
- Lanzar errores si la respuesta no es válida.

### Modelos

Archivos:

```text
lib/models/city.dart
lib/models/air_reading.dart
```

Responsabilidad:

- Representar una ciudad.
- Representar una lectura actual de calidad del aire.
- Convertir JSON en objetos Dart mediante `fromJson`.

### Repositorio

Archivo:

```text
lib/data/air_repository.dart
```

Responsabilidad:

- Combinar datos de la Geocoding API y la Air Quality API.
- Devolver objetos preparados para el ViewModel.
- Centralizar la lista de ciudades gallegas consultadas.

### ViewModel

Archivo:

```text
lib/viewmodels/air_vm.dart
```

Responsabilidad:

- Gestionar estado de carga.
- Gestionar errores.
- Guardar ciudad favorita.
- Guardar ciudad seleccionada.
- Calcular el veredicto deportivo según el AQI europeo.

### Vistas

Archivos:

```text
lib/views/home_page.dart
lib/views/detail_page.dart
```

Responsabilidad:

- Mostrar datos al usuario.
- Observar el ViewModel.
- Navegar entre pantallas.
- No llamar directamente a la API.

### Widgets

Archivos:

```text
lib/widgets/air_bar_chart.dart
lib/widgets/air_pie_chart.dart
```

Responsabilidad:

- Mostrar la gráfica de barras comparativa.
- Mostrar la gráfica circular de contaminantes.

### Servicios

Archivo:

```text
lib/services/pdf_service.dart
```

Responsabilidad:

- Generar el informe PDF con los datos actuales de una ciudad.

## Estructura de carpetas

```text
lib/
  main.dart
  data/
    air_api.dart
    air_repository.dart
  models/
    city.dart
    air_reading.dart
  viewmodels/
    air_vm.dart
  views/
    home_page.dart
    detail_page.dart
  widgets/
    air_bar_chart.dart
    air_pie_chart.dart
  services/
    pdf_service.dart
```

## Ventaja de esta arquitectura

La vista no depende directamente de la API. Esto permite que el código sea más fácil de mantener, probar y modificar. Si cambia la API, los cambios se concentran principalmente en la capa `data` y en los modelos.