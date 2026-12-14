# Mi Portal de Búsqueda

Panel para organizar la búsqueda de trabajo remoto: nombre del candidato, CVs y cover letters por tipo de rol, portales separados por idioma, seguimiento de postulaciones, respuestas listas para copiar, respaldo y exportación a Excel.

## Publicar con GitHub Pages

1. Crea un repositorio en https://github.com/new (con el plan gratuito, Pages requiere que sea público).
2. En el repositorio: **Add file → Upload files**, sube `index.html` y `README.md`, y pulsa **Commit changes**.
3. **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
4. En unos minutos GitHub muestra la dirección del sitio en esa misma pantalla.

No subas CVs ni datos personales al repositorio.

## Videos de la página inicial

Crea una carpeta `videos` en el repositorio y sube `bienvenida.mp4`, `cv.mp4` y `seguimiento.mp4` (MP4 H.264, máximo 25 MB cada uno si los subes desde la web). Mientras falten, la página muestra "Video próximamente". En un repositorio público cualquiera puede verlos.

## Cómo se guardan los datos

Todo queda en el navegador de cada persona (IndexedDB). No se envía a GitHub ni a ningún servidor. No hay cuentas ni contraseñas: quien use el mismo navegador ve los mismos datos. Si se borran los datos del navegador se pierde todo, así que usa **Descargar respaldo**.

Límite: 10 MB por archivo (PDF o Word).

## Fase 2: cada usuario con su propia información (pendiente)

GitHub Pages solo sirve archivos; no puede controlar quién ve qué. Opción propuesta: Supabase.

- Inicio de sesión con Supabase Auth.
- Tablas de perfil, roles y estados con Row Level Security (`auth.uid() = user_id`).
- CVs y cover letters en un bucket privado de Supabase Storage, con una carpeta por usuario.
- Antes de usar datos reales, probar con dos cuentas que ninguna pueda leer lo de la otra.

`supabase.sql` ya contiene la tabla, el bucket y las reglas. **La página todavía no usa Supabase**: falta crear el proyecto, ejecutar ese archivo en el SQL Editor y conectar el inicio de sesión y el guardado en `index.html`. Para esa conexión harán falta la URL del proyecto y la clave pública (anon / publishable). La clave secreta (service_role) nunca debe ir en la página ni en el repositorio.

## Fase 3: vacantes diarias por perfil (pendiente)

- Una tarea programada (GitHub Actions o una función programada de Supabase) consulta las fuentes una vez al día.
- Filtra por los roles e idioma de cada perfil y guarda las coincidencias.
- Fuentes con API o feed público: Himalayas, Remote OK, Remotive, We Work Remotely. Revisar los términos de cada una antes de usarla: piden citar la fuente y enlazar la oferta original, y algunas limitan cómo redistribuir las vacantes.
- Para LinkedIn, FlexJobs y los demás portales, mientras no se confirme una vía permitida, usar sus propias alertas por correo.
