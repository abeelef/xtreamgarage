# Xtream Detailing

Web estática: abrir `index.html` mediante un servidor local o publicar los archivos en el alojamiento actual. Los archivos generados se pueden servir directamente; después de editar HTML, traducciones o estilos, ejecutar `npm ci` y `npm run build`.

```sh
python -m http.server 8000
```

## Páginas

- `index.html`: presentación, antes/después, marcas, equipo y opiniones.
- `ppf.html`, `pulido.html`, `ceramico.html`, `tintado.html`, `vinilado.html`.
- `detailing-exterior.html`, `detailing-interior-intermedio.html`, `detailing-interior-completo.html`, `limpieza-motor.html`.
- `galeria.html`: galería con ampliación de fotos.

El selector ES / CA / EN conserva el idioma entre páginas. Las traducciones se editan en `assets/translations.js`. El contenido base está en español. Los valores internos de las opciones de reserva permanecen en español; el formulario y el mensaje de WhatsApp se muestran en el idioma elegido.

## Tarifas

Pulido mínimo por tamaño: 250 / 330 / 400 / 450 €. Referencias por pasos: 250 / 460 / 620 €, sujetas a valoración. Cerámica: 250 / 450 / 550 €, con pulido previo presupuestado aparte. Mantener sincronizados texto, botones de reserva y opciones del formulario al cambiar tarifas.

## Comprobaciones

Las comprobaciones de navegador están en `tests/site.cjs`. Instalar Playwright y Chromium, iniciar el servidor anterior y ejecutar:

```sh
npm install
npx playwright install chromium
npm test
```

Los estilos de Tailwind están compilados en `assets/utilities.css`; ejecutar `npm run build:css` al añadir clases. Las fuentes y los iconos también se sirven localmente, con sus licencias en `assets/vendor/`. El mapa sigue siendo externo. Los enlaces de aviso legal, privacidad y cookies ya apuntaban a archivos ausentes en el repositorio; se necesitan los documentos reales para completarlos.

## Imágenes pendientes de aportar

Para que aparezcan en la web, guarda las cuatro imágenes en estas rutas exactas desde la raíz del proyecto. No hace falta cambiar el HTML ni ejecutar ninguna compilación: el comparador y la galería del servicio cargan automáticamente los archivos cuando existen.

| Carpeta | Nombre exacto del archivo | Contenido |
|---|---|---|
| `img/antesdespues/` | `antesVinilo.webp` | Vehículo antes de vinilar |
| `img/antesdespues/` | `despuesVinilo.webp` | El mismo vehículo después de vinilar |
| `img/` | `vinilado-1.webp` | Foto principal de un trabajo de vinilado |
| `img/` | `vinilado-2.webp` | Otra foto del trabajo: detalle o aplicación |

Usa formato WebP. Para el antes/después, procura fotografiar el mismo vehículo desde el mismo ángulo y distancia. Ejemplo: `img/antesdespues/antesVinilo.webp`. Las imágenes opcionales aparecen automáticamente al añadir los archivos con esos nombres exactos. El servicio mantiene el precio como presupuesto personalizado.

## Selección incorporada desde Drive

Carpeta de origen: [Fotos Web](https://drive.google.com/drive/folders/1aCsxbyXWM0MVhen3CGmJaQ4jqIBDxqm0). Se han conservado sin cambios todos los archivos de imagen anteriores y el logo transparente actual.

| Archivo incorporado | Original en «Antes y después» | Uso |
|---|---|---|
| `img/antesdespues/antesPulido.webp` | `IMG20260604140726.jpg` | Comparador de pulido: marcas en la pintura |
| `img/antesdespues/despuesPulido.webp` | `IMG20260604142249.jpg` | Comparador de pulido: acabado posterior |
| `img/galeria/interior-bmw-salpicadero.webp` | `IMG20260716194726.jpg` | Nueva foto ampliable de interior BMW |
| `img/galeria/interior-mercedes.webp` | `IMG20260828160156.jpg` | Nueva foto ampliable de interior Mercedes |

Estas cuatro fotos pasan de 25,44 MB de originales a 0,55 MB en conjunto: WebP calidad 83, lado máximo 1600 px, orientación EXIF aplicada y sin metadatos. No se han retocado los resultados del trabajo. Las tomas del comparador corresponden a la misma zona, con una pequeña diferencia de encuadre; para una alineación perfecta harían falta tomas con cámara fija.

Siguen pendientes las **cuatro fotos de vinilado** de la tabla anterior. No se ha identificado material inequívoco para esos huecos en la selección revisada; no usar fotos de PPF como si fueran vinilado. Los logos de las tres marcas ya están incorporados.

## Inventario de imágenes existentes

- `foto-equipo.webp`
- `img/antesdespues/antesPulido.webp`
- `img/antesdespues/despuesPulido.webp`
- `img/galeria/interior-bmw-salpicadero.webp`
- `img/galeria/interior-mercedes.webp`
- `img/antesdespues/antesInterior.webp`
- `img/antesdespues/despuesInterior.webp`
- `img/ceramicoBase1.webp`
- `img/ceramicoBase2.webp`
- `img/detailingExteriorBase1.webp`
- `img/detailingExteriorBase2.webp`
- `img/detailingInterioBase2.webp`
- `img/detailingInteriorBase1.webp`
- `img/galeria/antespulidobmw.webp`
- `img/galeria/bmw.webp`
- `img/galeria/despuespulidobmw.webp`
- `img/galeria/interiorazul.webp`
- `img/galeria/interiorbmwnegro.webp`
- `img/galeria/interiornaranja.webp`
- `img/galeria/lambo.webp`
- `img/galeria/pantallappf.webp`
- `img/galeria/porsche.webp`
- `img/galeria/trabajando1.webp`
- `img/labocosmetica-logo.webp`
- `img/limpiezaBasicaBase1.webp`
- `img/limpiezaBasicaBase2.webp`
- `img/limpiezaIntegralDetalladaBase1.webp`
- `img/limpiezaIntegralDetalladaBase2.webp`
- `img/logo-xtream-detailing-perfil-transparente.webp`
- `img/logo-xtream-detailing-perfil.webp`
- `img/logo-xtream-detailing-transparente.webp`
- `img/logo-xtream-detailing.webp`
- `img/logo.webp`
- `img/logo_fondo_negro.webp`
- `img/motor1.webp`
- `img/motor2.webp`
- `img/plantillas_coches/4x4.webp`
- `img/plantillas_coches/compacto.webp`
- `img/plantillas_coches/furgoneta.webp`
- `img/plantillas_coches/pequeno.webp`
- `img/plantillas_coches/sedan.webp`
- `img/ppfBase.webp`
- `img/pulidoBase.webp`
- `img/tintadoBase.webp`
- `img/video/poster.webp`

## Fotos que conviene revisar o sustituir

- `img/limpiezaBasicaBase1.webp` se utiliza en detailing interior completo, pero muestra un lavado exterior. Se conserva por indicación del propietario de mantener las imágenes existentes; cualquier sustitución queda pendiente de su decisión.
- La galería conserva sus fotos actuales; no requiere nuevas imágenes para funcionar. Verificar visualmente el orden real de las fotos `antespulidobmw.webp` y `despuespulidobmw.webp` antes de reutilizarlas como comparador: las etiquetas originales no coinciden con los nombres.
- Los logotipos antiguos `img/logo.webp` y `img/logo_fondo_negro.webp` se conservan como archivo histórico; no son necesarios para la marca visible.
- El vídeo existente `img/video/video-hero.mp4` se conserva. WebP se aplica a las imágenes, no al vídeo.

## Preparación técnica para producción

- El español se mantiene en la raíz, el catalán en `/ca/` y el inglés en `/en/`. Cada URL contiene el texto traducido en el HTML; funciona e indexa sin JavaScript. Los archivos de `ca/` y `en/` son generados: editar los HTML españoles y `assets/translations.js`, después ejecutar `npm run build`.
- El idioma se determina por la URL. Los enlaces antiguos con `?lang=` redirigen a la URL correspondiente. Los enlaces de idioma sin JavaScript siguen disponibles.
- `robots.txt` permite indexación. Se incluye canonical relativo y datos estructurados del negocio con dirección y teléfono ya presentes en la web. No se han inventado horarios, razón social ni datos fiscales.
- Cuando el cliente confirme el dominio, ejecutar `SITE_URL=https://DOMINIO-CONFIRMADO npm run build` (en PowerShell: `$env:SITE_URL='https://DOMINIO-CONFIRMADO'; npm run build`). Esto genera `sitemap.xml`, canonical absolutos, hreflang y metadatos sociales con URLs absolutas. **No ejecutar el ejemplo literalmente** ni publicar URLs de un dominio sin confirmar.
- El mapa de Google no hace ninguna petición hasta pulsar «Cargar mapa de Google».
- El vídeo se comprime a 540 px de ancho y 24 fps, sin audio y con faststart. En móvil, ahorro de datos o movimiento reducido, se conserva el póster y la reproducción es manual. Incluye botón de pausa; se pausa al ocultar la pestaña.
- Se han añadido dimensiones de imagen, enlace para saltar al contenido, nombres accesibles en enlaces sociales y mejoras de contraste.
- `_headers.example` es una plantilla de caché y cabeceras para Cloudflare Pages/Netlify. **No está activada:** falta confirmar alojamiento y adaptar su configuración. La compresión Brotli/gzip se configura en el servidor.
- Permanecen pendientes los documentos legales, los datos del titular, horarios confirmados, condiciones de anticipo/cancelación y el dominio/alojamiento. Las rutas legales originales siguen pendientes de contenido real.

Comprobaciones: `npm test` verifica navegación, idiomas, reservas y móvil; `npm run test:production` comprueba HTML traducido sin JavaScript, carga diferida de terceros, preferencias de movimiento y accesibilidad automática WCAG A/AA. Una auditoría automática no sustituye una revisión manual con tecnologías de asistencia.


## Ampliación visual: marcas, servicios y galería

Los logos se sirven localmente y sus atributos `alt` identifican la marca. Fuentes oficiales:

- `img/marcas/system-x.webp`: [System X](https://systemx.com), recurso `https://systemx.com/cdn/shop/files/SystemX_logo2x.webp?v=1765381175`.
- `img/marcas/ultracoat.svg`: [Ultracoat](https://ultracoat.eu), recurso `https://ultracoat.eu/cdn/shop/files/Logo_UltraCoat_White.svg?v=1770217853`. Se conserva SVG por ser vectorial y ligero.
- `img/marcas/stek.webp`: [STEK Automotive](https://stekautomotive.com), recurso `https://d31muh84oxzu1x.cloudfront.net/0fafa56b-73e9-49b2-b588-691d2e4e4cab.webp`.
- Labocosmetica conserva su archivo actual. La presencia de marcas describe los productos utilizados, no una certificación o afiliación.

Nuevas fotos seleccionadas de la misma carpeta Drive, convertidas a WebP con lado máximo de 1600 px:

| Archivo | Original | Uso |
|---|---|---|
| `img/galeria/audi-interior-azul.webp` | `Audi RS Q3 AZUL/IMG20260513164510.jpg` | Galería y segunda foto de detailing interior intermedio |
| `img/galeria/audi-salpicadero-azul.webp` | `Audi RS Q3 AZUL/IMG20260513164211.jpg` | Galería |
| `img/galeria/ppf-consola.webp` | `PPF/IMG20260714183302.jpg` | Galería |
| `img/ppf-detalle.webp` | `PPF/IMG20260713153223.jpg` | Segunda foto de PPF |
| `img/pulido-trabajo.webp` | `Pulido/Corrección/IMG_20260902_00422013.jpeg` | Segunda foto de pulido |
| `img/tintado-trasera.webp` | `Antes y después/IMG20260804175421.jpg` | Segunda foto de tintado |

Las fotografías existentes se conservan. PPF, pulido y tintado muestran ahora dos fotos además del fondo original. La galería suma exactamente tres fotos.

Las cuatro imágenes de `img/plantillas_coches/{pequeno,compacto,sedan,4x4}.webp` se han sustituido por ilustraciones realistas generadas, con transparencia, de 760 × 360 px. Son ejemplos orientativos de tamaño, no fotos de trabajos ni modelos garantizados. Se ha eliminado el filtro CSS que las convertía en siluetas blancas. `furgoneta.webp` queda archivado sin cambios.
