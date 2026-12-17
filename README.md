# 🎬 CineVibe

Aplicación web estática para explorar películas y series en streaming, consultar portadas originales a través de **TMDB (API v3)**, filtrar por plataforma y tipo, añadir títulos personalizados y guardar valoraciones (escala de 5 caras) y reseñas en el navegador mediante `localStorage`.

## Características

- **Integración con TMDB API v3**: búsqueda global de películas y series, descubrimiento por plataforma y carga de portadas en alta resolución.
- **Modo Demo sin clave**: funciona directamente con un catálogo de ejemplo y títulos añadidos manualmente si aún no has configurado tu clave de TMDB.
- **Filtros rápidos**: filtra por plataforma (*Netflix*, *Prime Video*, *Disney+*, *Hulu*, *HBO Max*), por formato (*Todo*, *Películas*, *Series*) o por texto.
- **Valoraciones y reseñas locales**: puntúa títulos de 1 a 5 caras (`😡` a `😄`), escribe reseñas y almacénalas en `localStorage` sin necesidad de backend.
- **Títulos personalizados**: añade películas o series propias indicando año, plataforma, sinopsis y URL de portada opcional.

## Uso rápido

1. Clona o descarga este repositorio.
2. Abre `index.html` en tu navegador (o sírvelo con cualquier servidor estático).
3. *(Opcional)* Haz clic en **⚙️ API TMDB**, introduce tu clave gratuita de [The Movie Database](https://www.themoviedb.org/signup) (v3 auth) y guarda para activar el catálogo en tiempo real y las portadas oficiales.

## Despliegue en GitHub Pages

1. Sube los archivos a un repositorio de GitHub.
2. Ve a **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`, y guarda los cambios.

## Aviso sobre datos y privacidad

- Las valoraciones, reseñas, títulos añadidos manualmente y la clave de TMDB (si decides guardarla) se almacenan localmente en el `localStorage` del navegador.
- Los enlaces externos a proveedores en la interfaz apuntan a **JustWatch**.
