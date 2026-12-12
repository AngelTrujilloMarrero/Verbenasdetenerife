# Verbenas de Tenerife

Lista semanal de verbenas de Tenerife: fecha, lugar, hora y artista u orquesta, con enlace a la fuente original.

Web: https://AngelTrujilloMarrero.github.io/Verbenasdetenerife/

Réplica de la antigua web [DeBelingoConAngel](https://github.com/AngelTrujilloMarrero/DeBelingoConAngel) (React + Vite), rehecha en Astro: portada con la lista, Estadísticas, Formaciones, Carnaval, Bio y redes, Método y fuentes, Privacidad y Términos.

## Cómo funciona

Cada semana se revisan las publicaciones de comisiones de fiestas, grupos y orquestas, ayuntamientos y la página Verbenas Canarias, y el viernes por la tarde se contrastan con la lista de Sili García, que publica los viernes en modo texto. El sábado se repasan solo los cambios y cancelaciones.

Todas las revisiones semanales («intocables») caen entre el miércoles y el viernes antes de Sili (19:30). El lunes, el martes y el domingo se usan como refuerzo.

| Día | Hora | Qué se revisa |
| --- | --- | --- |
| Domingo | 11:00 | Refuerzo: repaso del finde en curso, cambios de última hora |
| Domingo | 18:00 | Refuerzo: avance de la semana que viene |
| Lunes | 11:00 | Refuerzo: repaso del fin de semana (Sili, La Ruta, Verbenas Canarias, agregadores) |
| Lunes | 18:00 | Refuerzo: caza de verbenas dudosas, incluidos los «me gusta» de Facebook e Instagram |
| Martes | 11:00 | Refuerzo: segunda vuelta a los 31 ayuntamientos (webs y PDFs) |
| Martes | 18:00 | Refuerzo: sincronización entre base local, Firebase y JSON de la web, y limpieza de cuentas inactivas |
| Miércoles | 10:00 | Instagram: bandas, artistas, cultura y carnaval (36 cuentas) |
| Miércoles | 11:00 | Facebook sin clasificar, lote domingo: asociaciones y resto (24) |
| Miércoles | 17:00 | Instagram: comisiones de fiestas (22) |
| Miércoles | 18:00 | Las 31 comisiones de fiestas, Verbenas Canarias, La Ruta del Cherne, lagenda.org y CanariasFiestas |
| Jueves | 10:00 | Facebook sin clasificar, lote lunes: bandas y artistas (24) |
| Jueves | 11:00 | Facebook sin clasificar, lote martes: productoras, medios y cultura (25) |
| Jueves | 17:00 | Instagram: orquestas y grupos (34) |
| Jueves | 18:00 | Los 24 grupos musicales y las 29 orquestas |
| Viernes | 10:00 | Instagram: ayuntamientos (7) |
| Viernes | 11:00 | Los ayuntamientos (24 de 31 municipios) y Fiestas de Santa Cruz |
| Viernes | 19:30 | Contraste con Sili García (publicación y comentarios), La Ruta del Cherne y Tenerife Se Vive; lista final unificada |
| Viernes | 20:30 | Foto de la agenda del fin de semana para TikTok (@ngel.trujillo750) |
| Sábado | 11:00 | Repaso rápido: cambios y cancelaciones |
| Sábado | 19:00 | Revisión de Sili García y sus comentarios |

El detalle completo está en la página [Método y fuentes](https://AngelTrujilloMarrero.github.io/Verbenasdetenerife/metodo/) de la web.

### Reglas de lectura

- Las cuentas de Facebook se leen de una en una, con 60 segundos de pausa entre cuenta y cuenta, nunca en paralelo, para evitar bloqueos. Instagram se lee en lotes de 10 usuarios, con 60 segundos entre lotes.
- Cada publicación revisada se anota durante 7 días: si su URL ya se revisó en los últimos 7 días, se salta.
- Se guarda cada verbena encontrada, también las de fechas futuras, sin duplicar. Los datos que no se leen bien se marcan como dudosos en vez de inventarlos.
- Los artistas usan siempre el nombre canónico de `data/formaciones.json` (por ejemplo «Tropin», no «Orquesta Tropin»). Si un artista no existe, se crea con un nombre simplificado y se añade al archivo.

### Fuentes

- **Sili García** (Facebook, `sili.garcia`): publica la lista los viernes por la tarde en modo texto. Se revisan también los comentarios de su publicación, por si aparece una verbena nueva o avisan de una cancelación o cambio.
- **La Ruta del Cherne** (Facebook, `@larutadelcherne`): fuente principal, publica la agenda diaria de bailes.
- **Verbenas Canarias** (Facebook).
- **Agregadores y webs oficiales**: lagenda.org, CanariasFiestas, Tenerife Se Vive y Fiestas de Santa Cruz.
- **Facebook**: 225 cuentas seguidas y clasificadas (ayuntamientos, comisiones, orquestas, grupos, bandas, carnaval, fuentes y sin clasificar).
- **Instagram** (@atrujimar): 99 cuentas relevantes.
- **«Me gusta» de Facebook e Instagram**: el lunes por la tarde se revisan los registros de actividad (Facebook: «Comentarios y reacciones»; Instagram: «Tu actividad» → «Me gusta»), por si hay alguna verbena que se pilló a mano.

### Agenda de TikTok

Cada viernes a las 20:30, después de cerrar la lista con Sili, se genera la foto vertical (1080x1920) con las verbenas del fin de semana y se publica en TikTok (@ngel.trujillo750). Con más de 10 verbenas salen varias fotos en carrusel. La publicación automática por Sentworth está pendiente de que TikTok apruebe la conexión (previsto el 23 de diciembre de 2026); hasta entonces se publica desde TikTok Studio.

## Datos

La web es estática (Astro 7, sin SSR) y lee las verbenas en vivo desde Firebase Realtime Database por REST, sin apiKey ni secretos:

- Proyecto: `verbenasdetenerife-b9f68` (europe-west1)
- URL: `https://verbenasdetenerife-b9f68-default-rtdb.europe-west1.firebasedatabase.app`
- Ruta: `/verbenas.json`

Si la base de datos aún no tiene verbenas, la web muestra la copia local de `data/verbenas.json` y un aviso de que la primera lista llega el viernes 11 de diciembre de 2026 a las 19:30.

Cada barrido actualiza tres sitios a la vez: la base local, Firebase y `data/verbenas.json`. Si alguno de los tres se queda desactualizado, la web puede mostrar datos viejos.

### Modelo de datos

Cada verbena en `/verbenas` es un objeto con estos campos:

```json
{
  "fecha": "2026-12-12",
  "hora": "23:00",
  "lugar": "Plaza de la Iglesia",
  "municipio": "La Laguna",
  "isla": "Tenerife",
  "artista": "Tropin",
  "fuente": "Sili García",
  "fuente_url": "https://www.facebook.com/sili.garcia/posts/...",
  "formato": "texto"
}
```

- `fecha`: ISO `YYYY-MM-DD` (obligatorio para ordenar y filtrar).
- `hora`: texto libre, por ejemplo `23:00`.
- `isla`: nombre de la isla (`Tenerife`, `Gran Canaria`, `Lanzarote`, `Fuerteventura`, `La Palma`, `La Gomera` o `El Hierro`). Toda verbena lleva su isla; las nuevas verbenas de otras islas se guardan con su isla, y la web las muestra con el selector de isla.
- `fuente_url`: enlace a la publicación original, cuando existe.
- `formato`: `texto`, `foto`, `pdf`, `enlace` o `video`.

Reglas: sin duplicados (misma fecha, lugar y artista), y si un dato no se lee bien se marca como dudoso en vez de inventarlo.

### Actualizar las verbenas en Realtime Database

1. En la consola de Firebase, abre Realtime Database del proyecto `verbenasdetenerife-b9f68`.
2. Añade o edita entradas bajo el nodo `/verbenas` con el formato anterior.
3. La web las muestra en la siguiente visita (lectura por REST, sin necesidad de redesplegar).

La lista de cuentas está en `data/cuentas.json` (225 cuentas clasificadas: nombre, tipo y municipio). Es información pública y sirve como contenido inicial y como página de fuentes. Las formaciones y sus recuentos de actuaciones están en `data/formaciones.json` (185 formaciones), y el histórico de 2024-2025 (1.307 eventos) en `data/historico.json`, que alimenta la página de Estadísticas.

## La web

- **Portada**: próximas verbenas por día, con buscador (lupa en el banner), el tiempo de cada municipio (Open-Meteo, con enlace a Windy) y los avisos de AEMET sobre la propia tarjeta del evento cuando afectan a su zona y a su fecha.
- **Selector de isla**: en la portada y en Estadísticas, una fila de píldoras con la silueta de cada isla canaria (iconos en `public/islas/`). Por defecto, la isla seleccionada es Tenerife. En la vista de «Todas las islas», cada tarjeta de la portada muestra su isla (icono + nombre); el buscador también encuentra verbenas por el nombre de la isla. Filtrar por isla limita también el desplegable de municipios a esa isla; la búsqueda de texto sigue funcionando dentro de la selección. Las islas sin verbenas todavía muestran «Todavía no hay verbenas de … Estamos ampliando la lista isla a isla.» En Estadísticas, los datos históricos de 2024 y 2025 son solo de Tenerife: al elegir otra isla en esos años se muestra una nota y las secciones quedan vacías.
- **Estadísticas**: top 15 de actuaciones por orquesta, por mes, ranking completo y comparativa interanual, con años 2024, 2025 y 2026.
- **Formaciones**: las 185 formaciones con sus actuaciones en 2024 y 2025.
- **Carnaval**: solo activa de enero al 15 de marzo.
- **Método y fuentes**: cómo se hace la lista, fuentes y calendario semanal de barridos. Desde el 2026-12-12 está oculta del menú (la página sigue existiendo en `/metodo/`, sin enlace).

## Desarrollo local

```bash
npm install
npm run dev
```

## Publicación

Al hacer push a `main`, el workflow `.github/workflows/deploy.yml` construye el sitio con Astro 7 (Node 22) y lo publica en GitHub Pages. En el repositorio hay que tener activado Pages con origen **GitHub Actions**.

> Nunca se guardan claves en este repo. La web solo usa la URL pública de la base de datos. No se incluye `firebase-config.json` ni ninguna clave de servicio.
