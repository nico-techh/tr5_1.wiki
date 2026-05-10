# Decisiones de arquitectura

Esta página recoge algunas decisiones tomadas durante el desarrollo de AirCheck Galicia.

## ADR 1 — Uso de Provider y ChangeNotifier

### Contexto

La aplicación necesita compartir datos entre varias pantallas:

- ciudad favorita
- lista de ciudades
- ciudad seleccionada
- estados de carga
- errores
- veredicto deportivo

### Decisión

Se decidió usar `provider` con un `ChangeNotifier`.

### Motivos

- Es suficiente para una aplicación pequeña.
- Se integra bien con Flutter.
- Permite separar estado y vista.
- Facilita que las pantallas observen cambios sin llamar directamente a la API.

### Consecuencias

La lógica principal queda centralizada en `AirVm`.

La vista queda más limpia porque solo observa el estado y muestra datos.

## ADR 2 — Separar API y repositorio

### Contexto

La aplicación necesita hacer dos operaciones distintas:

1. Buscar ciudad y coordenadas.
2. Consultar calidad del aire con esas coordenadas.

### Decisión

Se decidió separar:

```text
AirApi
AirRepository
```

### Motivos

`AirApi` solo se encarga de hacer peticiones HTTP y devolver JSON.

`AirRepository` combina los datos y devuelve objetos preparados para la aplicación.

### Consecuencias

El código queda más mantenible.

Si cambia la API, los cambios se concentran en la capa de datos.

## ADR 3 — Gráfica de barras para comparar ciudades

### Contexto

La pantalla principal debe ayudar al usuario a decidir rápidamente dónde hay mejor calidad del aire.

### Decisión

Se eligió una gráfica de barras para comparar el AQI europeo entre ciudades.

### Motivos

- Permite comparar varias ciudades de forma rápida.
- El usuario puede ver qué ciudad tiene AQI más bajo.
- Encaja bien con datos numéricos por ciudad.

### Consecuencias

La gráfica aporta una lectura práctica y no solo decorativa.

## ADR 4 — Gráfica circular para contaminantes

### Contexto

La pantalla de detalle debe mostrar qué contaminante destaca más en una ciudad concreta.

### Decisión

Se eligió una gráfica circular para PM10, PM2.5, NO2 y ozono.

### Motivos

- Permite ver proporciones entre contaminantes.
- Es fácil de entender.
- Complementa la tabla de valores.

### Consecuencias

La pantalla de detalle muestra tanto valores exactos como una vista visual de composición.