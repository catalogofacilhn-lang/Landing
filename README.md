# CatálogoFácil — Landing

Página de captación de **CatálogoFácil**, emprendimiento de **Axel Suazo** (Honduras).
Creamos catálogos y tiendas web para negocios pequeños que venden por WhatsApp, Facebook e Instagram.

**Objetivo único de la página:** que el visitante escriba por WhatsApp.
Todo lo que no ayuda a ese objetivo quedó fuera.

---

## Contenido

| Archivo | Para qué |
|---|---|
| `index.html` | La página completa. Un solo archivo, sin librerías ni imágenes externas. |
| `README.md` | Este documento. |
| `Img/` | Carpeta opcional para logo y capturas de ejemplos. |

---

## Publicar en GitHub Pages

1. Crea un repositorio público (ej. `catalogofacil`).
2. Sube `index.html` y `README.md`.
3. **Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save**.
4. En 1–2 minutos queda en `https://TU-USUARIO.github.io/catalogofacil/`.

Alternativa más rápida: arrastra la carpeta a [app.netlify.com/drop](https://app.netlify.com/drop).

---

## Cómo editar

Abre `index.html` y busca los comentarios `<!-- #EDITAR -->`. Ahí está todo el texto que se cambia con frecuencia.

### Colores

Al inicio del archivo, en `:root`:

```css
--azul:          #163489;  /* color principal, tomado del logo */
--azul-osc:      #0F2463;  /* fondos oscuros y hover */
--azul-suave:    #EEF2FC;  /* fichas e íconos */
--naranja:       #F46814;  /* acento: botones y detalles, del logo */
--naranja-hover: #D4520A;
--naranja-suave: #FFF2E9;
--tinta:         #15192B;  /* texto y footer */
--gris:          #6B7080;  /* texto secundario */
--linea:         #E4E7EE;  /* bordes */
--papel:         #FFFFFF;
--papel-2:       #F6F7FA;  /* secciones alternas */
```

Azul y naranja salen del archivo del logo, medidos pixel a pixel.
El verde `#25D366` quedó **solo** en el botón flotante de WhatsApp y en la barra del celular del hero: los botones de acción son naranjas, así la página se ve de la marca y no de WhatsApp.

### Logo

Es tu logo real, **incrustado en el HTML en base64** (el isotipo de los cuatro cuadros con el cursor). Aparece en dos lugares, ambos marcados con `<!-- #EDITAR LOGO -->`: el header y el footer. El favicon es una versión simplificada de la cuadrícula, dibujada en SVG.

Se recortó el margen blanco del archivo original y se volvió transparente el fondo, así que el logo queda bien sobre cualquier color claro. En el footer, que es oscuro, va dentro de una **ficha blanca redondeada** (`.ficha-logo`) para que contraste y el trazo blanco del cursor no se pierda.

Para cambiarlo por otra versión, sustituye el valor de `src` en los dos `<img class="isotipo">`, o usa un archivo suelto:

```html
<img class="isotipo" src="Img/marca/logo.png" alt="" width="160" height="160">
```

En móvil el texto "CatálogoFácil" se oculta en el header y queda solo el símbolo.

---

## Reglas de diseño (respetarlas al editar)

- Una sola tipografía del sistema. La jerarquía se hace con tamaño y peso: 48/32/24/18/16/14.
- Títulos en oración, nunca en mayúsculas. Sin etiquetas del tipo "NUESTROS SERVICIOS".
- Contenedor de 1100px, 24px de margen en móvil, texto a 65 caracteres por línea.
- Ritmo vertical: 96px entre secciones en escritorio, 64px en móvil. Espaciado en múltiplos de 8.
- Bordes de 1px en lugar de sombras. Solo la tarjeta destacada lleva sombra suave.
- Radios: 12px en tarjetas, 8px en botones. No mezclar.
- Íconos SVG de línea, trazo 1.5px, en gris. Sin emojis.
- El naranja solo en elementos pequeños: botones, enlaces, números de paso y detalles del logo.
- Movimiento casi nulo: solo hover de botones y apertura del acordeón. Respeta `prefers-reduced-motion`.

---

## Accesibilidad

- Contraste AA en todos los textos.
- Cinco puntos de quiebre: 1080px, 980px, 760px y 400px, más el diseño base. Probado de 320px a pantallas anchas.
- En móvil desaparecen los efectos de levantar tarjetas al pasar el cursor, que ahí no aportan.
- El pie del footer lleva espacio extra abajo para que el botón flotante de WhatsApp no tape el texto.
- Foco visible con teclado (`:focus-visible` en azul).
- Botones de mínimo 48px de alto.
- Íconos decorativos marcados con `aria-hidden`; el botón flotante lleva `aria-label`.
- El acordeón usa `<details>`/`<summary>` nativo, que funciona con lector de pantalla.

---

## Datos de la marca

| | |
|---|---|
| Marca | CatálogoFácil |
| Dueño | Axel Suazo |
| WhatsApp | +504 8848-6204 |
| Facebook | /CatalogoFacil |
| Instagram | @CatalogoFacil |
| Cobertura | Todo Honduras, entrega 100% en línea |
| Promesa | Tu catálogo listo y vendiendo, sin complicaciones |
