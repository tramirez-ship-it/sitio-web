# Cómo funciona este sitio (guía sencilla)

## Qué es
Un sitio "estático": un conjunto de archivos de texto que un servicio gratuito
(GitHub Pages) convierte en páginas web. No hay base de datos ni panel que
mantener, ni mensualidades de hosting.

## Dónde está cada cosa
- `_config.yml` → su correo, teléfono y ciudad (aparecen en el pie de página).
- `index.html` → la portada: presentación, CV resumido y áreas de práctica.
- `penal/index.html` y `civil/index.html` → la descripción de cada área.
- `assets/img/` → su foto (`foto.jpg`).
- `_posts/` → los comentarios semanales (un archivo por comentario).

## Publicar un comentario semanal
Cree un archivo en `_posts/` con el nombre `AAAA-MM-DD-titulo-corto.md`, por ejemplo
`2027-01-05-prision-preventiva-y-plazos.md`, con este contenido:

    ---
    title: "Título del comentario"
    categories: penal        # o: civil
    ---
    Aquí el texto. Un párrafo por bloque, separado por una línea en blanco.

    ## Subtítulo
    Más texto. **negrita**, *cursiva*, > cita.

El comentario aparece solo en la sección que indique `categories` y también en
"Comentarios recientes" de la portada. Lo más simple: envíele a Claude el texto
(o un Word) y pídale "publícalo en penal"; Claude crea el archivo por usted.

## Preguntas frecuentes
Están en `_data/preguntas.yml`, separadas en `penal` y `civil`. Para agregar una,
copie un bloque `- pregunta: ... / respuesta: ...` y cambie el texto.

## Enlaces y WhatsApp
En `_config.yml`: `whatsapp` (número sin + ni espacios), `linkedin`,
`perfil_academico` y `suscripcion_url` (dirección del formulario de suscripción).
