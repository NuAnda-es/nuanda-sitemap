# NuAnda Sitemap

**Generador de sitemap XML para Windows y Mac, con control de llms.txt y de la preparación para la inteligencia artificial.**

[Página del programa y prueba gratis de 3 días](https://nuanda.es/software/nuanda-sitemap/) · En catalán: [README.ca.md](README.ca.md) · En italiano: [README.it.md](README.it.md)

> En este repositorio está la documentación del programa: guía, novedades de cada versión y avisos de errores. El programa se descarga solo desde [nuanda.es](https://nuanda.es/software/nuanda-sitemap/), con un código de activación.

![NuAnda Sitemap](https://nuanda.es/img/nuanda-sitemap-copertina.webp)

## Qué hace

- **Genera la sitemap como Google.** Recorre la web como un buscador, respeta robots.txt (con su crawl-delay), noindex y canonical, y quita duplicados y parámetros de URL inútiles.
- **Todos los formatos.** Sitemap XML y, si la web los necesita, de imágenes, de vídeo (YouTube, Vimeo, MP4) y de documentos (PDF, Word…), versión HTML, versión TXT, sitemap móvil y copia comprimida `.gz`.
- **Webs en varios idiomas.** Desde la versión 2.2.4 añade las alternativas hreflang según las reglas de Google y avisa de los errores.
- **Compara con la web.** Descarga la sitemap publicada (también desde robots.txt y los índices) y enseña las páginas nuevas y las que se han quitado.
- **Solo problemas reales.** 404, errores, redirecciones, noindex, duplicados y páginas bloqueadas por robots.txt, con explicaciones claras.
- **Fechas `lastmod` reales.** La fecha cambia solo cuando cambia de verdad el contenido de la página.
- **Subida segura.** Por FTP, FTPS o SFTP (importable de FileZilla), con confirmación, copia de seguridad en el servidor y comprobación posterior. También se puede trabajar sin conexión y guardar la sitemap en el ordenador.
- **llms.txt.** Lee llms.txt y llms-full.txt de la web y los evalúa: publicación, acceso de los bots de IA, estructura, enlaces y coherencia con la sitemap.
- **Preparación para la IA.** Comprueba si ChatGPT, Claude, Gemini y Perplexity pueden leer y citar la web, con puntuación e informe en PDF.

Funciona en español, catalán, italiano e inglés. Todo se hace en el ordenador, sin servicios online.

## Requisitos

| Sistema | Versión |
|---|---|
| Windows | Windows 10 u 11 de 64 bits |
| Mac | Chip Apple (M1 o posterior) y macOS 13 o posterior |

## Instalación

**Windows.** El instalador no lleva certificado de firma de código: si Windows SmartScreen lo detiene, pulsa «Más información» › «Ejecutar de todas formas».

**Mac.** El instalador no lleva certificado de Apple: se firma en el propio Mac durante la instalación. Si macOS lo bloquea la primera vez, haz clic con el botón derecho en el archivo y elige «Abrir», o ve a Ajustes del Sistema › Privacidad y seguridad › «Abrir igualmente».

Después abre el programa y ve a **Ajustes › Introducir código** para activar el código que recibes por correo.

## Uso en 6 pasos

1. Escribe el dominio y genera la sitemap.
2. Mira la comparación con la sitemap publicada y la pestaña Problemas.
3. Elige: **Subir al sitio** (con la conexión del sitio) o **Guardar en el ordenador**.
4. Antes de subir, el programa pide confirmación y guarda una copia en `/.nuanda-backup/`.
5. Revisa el llms.txt en la pestaña LLMS y la preparación para la IA.
6. La primera vez, envía la dirección de la sitemap a Google desde Search Console.

## Novedades

Mira [CHANGELOG.md](CHANGELOG.md).

## ¿Has encontrado un error o quieres una función?

Abre un aviso en [Issues](../../issues) indicando versión del programa, sistema (Windows o Mac) y qué ha pasado. No pongas contraseñas ni datos de acceso.

---

© NuAnda SEO Consulting S.L. · [nuanda.es](https://nuanda.es)
