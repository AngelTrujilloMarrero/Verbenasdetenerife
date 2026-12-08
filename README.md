# Verbenas de Tenerife

Lista semanal de verbenas de Tenerife: fecha, lugar, hora y artista u orquesta, con enlace a la fuente original.

Web: https://AngelTrujilloMarrero.github.io/Verbenasdetenerife/

## Cómo funciona

Cada semana se revisan las publicaciones de comisiones de fiestas, grupos y orquestas, ayuntamientos y la página Verbenas Canarias, y el viernes por la tarde se contrastan con la lista de Sili García. El sábado por la mañana se repasan solo los cambios y cancelaciones.

| Día | Hora | Qué se revisa |
| --- | --- | --- |
| Miércoles | 18:00 | Las 31 comisiones de fiestas y Verbenas Canarias |
| Jueves | 18:00 | Los 24 grupos musicales y las 29 orquestas |
| Viernes | 11:00 | Los ayuntamientos (24 de 31 municipios) |
| Viernes | 19:30 | Contraste con Sili García y lista final unificada |
| Sábado | 11:00 | Repaso rápido: cambios y cancelaciones |

El detalle completo está en la página [Método](https://AngelTrujilloMarrero.github.io/Verbenasdetenerife/metodo/) de la web.

## Datos

La web es estática (Astro, sin SSR) y lee las verbenas en vivo desde Firebase Realtime Database por REST, sin apiKey ni secretos:

- Proyecto: `verbenasdetenerife-b9f68` (europe-west1)
- URL: `https://verbenasdetenerife-b9f68-default-rtdb.europe-west1.firebasedatabase.app`
- Ruta: `/verbenas.json`

Si la base de datos aún no tiene verbenas, la web muestra la copia local de `data/verbenas.json` (vacía al principio) y un aviso de que la primera lista llega el viernes 11 de diciembre de 2026 a las 19:30.

### Modelo de datos

Cada verbena en `/verbenas` es un objeto con estos campos:

```json
{
  "fecha": "2026-12-12",
  "hora": "23:00",
  "lugar": "Plaza de la Iglesia",
  "municipio": "La Laguna",
  "artista": "Orquesta Tropin",
  "fuente": "Sili García",
  "fuente_url": "https://www.facebook.com/sili.garcia/posts/...",
  "formato": "texto"
}
```

- `fecha`: ISO `YYYY-MM-DD` (obligatorio para ordenar y filtrar).
- `hora`: texto libre, por ejemplo `23:00`.
- `fuente_url`: enlace a la publicación original, cuando existe.
- `formato`: `texto`, `foto`, `pdf`, `enlace` o `video`.

Reglas: sin duplicados (misma fecha, lugar y artista), y si un dato no se lee bien se marca como dudoso en vez de inventarlo.

### Actualizar las verbenas en Realtime Database

1. En la consola de Firebase, abre Realtime Database del proyecto `verbenasdetenerife-b9f68`.
2. Añade o edita entradas bajo el nodo `/verbenas` con el formato anterior.
3. La web las muestra en la siguiente visita (lectura por REST, sin necesidad de redesplegar).

La lista de cuentas está en `data/cuentas.json` (224 cuentas clasificadas: nombre, tipo y municipio). Es información pública y sirve como contenido inicial y como página de fuentes.

## Desarrollo local

```bash
npm install
npm run dev
```

## Publicación

Al hacer push a `main`, el workflow `.github/workflows/deploy.yml` construye el sitio con Astro y lo publica en GitHub Pages. En el repositorio hay que tener activado Pages con origen **GitHub Actions**.

> Nunca se guardan claves en este repo. La web solo usa la URL pública de la base de datos. No se incluye `firebase-config.json` ni ninguna clave de servicio.
