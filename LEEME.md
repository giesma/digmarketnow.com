# digmarketnow.com

Sitio estático de una página. HTML/CSS/JS puro, sin dependencias ni build.

## Archivos

- `index.html` — el sitio completo
- `robots.txt` — para buscadores
- `sitemap.xml` — mapa del sitio

## Antes de publicar — reemplazar estos placeholders

En `index.html`:

| Buscar | Reemplazar por |
|---|---|
| `hola@digmarketnow.com` | el email real (aparece 2 veces: JSON-LD y sección contacto) |
| `+00 000 000 000` | el teléfono real (aparece 2 veces) |
| `https://formspree.io/f/TU_ENDPOINT` | el endpoint real de Formspree |
| `og-image.jpg` | subir una imagen 1200×630 px con ese nombre |

También revisar los números del hero (`+120`, `3.4×`, `98%`) y los textos de "Por qué DigMarketNow": son plausibles pero inventados. Si el negocio es nuevo, cambiarlos por afirmaciones verdaderas o borrar el bloque `.hero-stats`.

## Formulario de contacto

El formulario usa [Formspree](https://formspree.io) (plan gratuito: 50 envíos/mes).

1. Crear cuenta en formspree.io
2. New Form → copiar el ID que da (ej. `xaqkvonk`)
3. En `index.html` reemplazar `TU_ENDPOINT` por ese ID

Alternativa sin terceros: Bluehost permite PHP, así que se puede hacer un `contacto.php` con `mail()`. Avisar si se prefiere esa vía.

## Subir a Bluehost

**Opción A — File Manager (más simple)**

1. Entrar al panel de Bluehost → *Advanced* → *File Manager*
2. Abrir la carpeta `public_html` (si el dominio es adicional, será `public_html/digmarketnow.com`)
3. Borrar el `index.html` o `default.html` de bienvenida que trae Bluehost
4. *Upload* → subir `index.html`, `robots.txt`, `sitemap.xml` y la imagen `og-image.jpg`

**Opción B — FTP**

Crear una cuenta FTP desde el panel (*Advanced → FTP Accounts*) y conectarse con FileZilla:

```
Host:     ftp.digmarketnow.com
Usuario:  el de la cuenta FTP creada
Puerto:   21
Carpeta:  /public_html
```

## Después de publicar

- Verificar que https:// funcione (Bluehost da certificado SSL gratis en *Security → SSL*)
- Forzar redirección de http a https
- Dar de alta el sitio en Google Search Console y enviar el `sitemap.xml`
- Probar el formulario enviando una consulta de prueba
