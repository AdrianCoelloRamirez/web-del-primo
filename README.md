# Lampistería del Primo

Web de una página para un lampista ficticio de Barcelona que hace electricidad y fontanería a domicilio. Es un proyecto de clase.

**Web publicada:** <https://web-del-primo.vercel.app>

## Verla en local

No hay que instalar nada: abre `index.html` en el navegador. Si prefieres un servidor local, ejecuta esto en la carpeta del proyecto y entra en <http://localhost:8000>:

```bash
python -m http.server 8000
```

## Qué hay

| Archivo | Contenido |
| --- | --- |
| `index.html` | Toda la web, con un script al final |
| `style.css` | Todos los estilos. Los colores principales y las fuentes son variables en `:root` |
| `img/` | La foto de «Quién soy», en WebP y JPEG |

La página muestra servicios, averías frecuentes con un mensaje de WhatsApp ya escrito, precios, un vídeo, reseñas, zonas de trabajo y preguntas frecuentes. En el móvil, los botones de llamar y WhatsApp quedan fijos abajo.

## Decisiones técnicas

- **HTML, CSS y JavaScript sin librerías ni compilación.** El JavaScript abre la oferta de bienvenida, lanza las animaciones y carga el vídeo. Sin él, la página se lee entera y las preguntas se abren igual.
- **Animaciones opcionales.** No se activan si el sistema pide reducir el movimiento. Para verlas igualmente, añade `#anim` a la dirección y recarga.
- **El vídeo se carga al pulsarlo.** Hasta entonces solo se descarga la miniatura desde YouTube.
- **Adaptación a pantallas.** Combina flexbox, grid y algunas media queries.

## Datos ficticios

El teléfono, el WhatsApp, el NIF, la dirección, los precios, la oferta y las reseñas son inventados.

## Créditos

- Vídeo: [Fontanería David García](https://www.youtube.com/watch?v=WAl6vcT9Hhk), en YouTube.
- Foto de «Quién soy»: procedencia sin documentar.
- Tipografías: las del sistema. No se descarga ninguna.

## Colaborar

El trabajo pendiente está en las [issues](https://github.com/yurigo/web-del-primo/issues). Haz una rama por issue y abre un pull request con la plantilla del repositorio.
