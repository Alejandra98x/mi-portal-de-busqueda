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

En Supabase (tabla `datos` y bucket privado `documentos`, ver `supabase.sql`). Cada usuario solo puede leer y cambiar lo suyo. Quien administra el proyecto de Supabase puede ver todo. Límite de la página: 10 MB por archivo.

El acceso es por invitación: desactiva los registros nuevos en Authentication y crea cada usuario en Authentication > Users > Add user.

## Pendiente: vacantes diarias por perfil

Una tarea programada consultaría una vez al día las fuentes que lo permitan, filtrando por rol e idioma. Hay que revisar los términos de cada fuente antes de usarla.
