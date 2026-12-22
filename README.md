# Talcahuano en Dos Tiempos

Mapa interactivo del patrimonio de Talcahuano en el cambio de siglo (fines del siglo XIX y primeras décadas del XX). Muestra cómo vivían la élite, los sectores medios, los obreros y portuarios y los sectores populares, comparando fotografías de ayer y de hoy en los mismos lugares.

**Abrir la app:** https://rodriguezlalan-sys.github.io/talcahuano-dos-tiempos./

Proyecto **Cartografías** · I° Medio F · Colegio Etchegoyen Brisa del Sol, Talcahuano.
Historia, Geografía y Ciencias Sociales · Artes Visuales · Tecnología.

## Qué se puede hacer

- **Mapa de hitos:** círculos numerados, vista de calles o satélite, tu ubicación (GPS) y la distancia a cada hito.
- **Filtros:** por grupo social (élite, sectores medios, obreros y portuarios, sectores populares) y por comuna.
- **Ficha de cada hito:** comparador ayer / hoy, reseña, importancia, cambios entre siglos y una pregunta para pensar.
- **Ruta a pie:** el camino dibujado en el mapa y las indicaciones paso a paso, más un botón para navegar con Google Maps.
- **Mi colección:** al marcar "Lo visité" se desbloquea la lámina del hito.
- **Capturar un patrimonio:** foto de hoy, ubicación, tipo, grupo social y reseña. La propuesta queda en revisión.

## Cómo está hecha

Todo está en un solo archivo, `index.html`:

| Parte | Para qué sirve |
|---|---|
| HTML | La estructura de la página |
| CSS | Colores, tipografías y diseño para celular |
| React | Las partes interactivas (fichas, filtros, colección) |
| Leaflet / Google Maps | El mapa |

El código está comentado en español y ordenado por secciones numeradas.

## Agregar un hito

Abre `index.html`, busca la sección **1. DATOS DE LOS HITOS**, copia un bloque `{ ... }` completo, pégalo al final de la lista y cambia sus datos (número, nombre, coordenadas, grupos, reseña y créditos de las fotos). Usa siempre los textos de las fichas del equipo.

## Conectar Google Maps (opcional)

Sin clave, la app usa un mapa libre (Esri / OpenStreetMap). Con una clave de Google Maps se activan el mapa de Google, sus rutas a pie y Street View:

1. En console.cloud.google.com activa **Maps JavaScript API**, **Routes API** y **Street View Static API**.
2. Crea una clave y restríngela a `https://rodriguezlalan-sys.github.io/*`.
3. Pégala en `index.html`, en la línea `const CLAVE_GOOGLE_MAPS = '';`

## Créditos

Equipo del proyecto: Francisca, Cristóbal, Nicolás, Agustín, Javiera, Trinidad y Manuel (I° Medio F).
Desarrollo de la app: equipo de desarrollo encabezado por el profesor Alan Rodríguez Luengo, de la asignatura de Tecnología.
Guía patrimonial: profesor Andrés Mardones.
Asesoría en fotografía patrimonial y arquitectónica: profesora Constanza Barraza (Arte).
Fotografías antiguas: autor y fuente por confirmar.
Mapas: Google Maps o © Esri y © OpenStreetMap. Rutas: Google Maps u OSRM / FOSSGIS.
