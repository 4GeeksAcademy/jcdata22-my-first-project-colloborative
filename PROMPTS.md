# Registro del uso de la IA

## Herramientas

- **GitHub Copilot:** generó el código de las páginas.
- **Un asistente de IA (Claude):** me ayudó a redactar los prompts, a revisar el resultado y a aprender el flujo de Git.

Yo revisé el código y decidí qué conservar.

---

## Prompt 1: crear las 5 vistas

Lo usé para que Copilot generara las páginas.

````markdown
# Mi primer proyecto profesional colaborativo: prototipo de tienda online de ropa

## ⚠️ Reglas importantes (léelas primero)

- Usa **solo HTML y Tailwind CSS** (por CDN).
- **No uses** React, Vue, Angular, Node ni ningún framework o herramienta de build.
- **No uses JavaScript** a menos que yo te lo pida después.
- Si dudas entre algo simple y algo avanzado, elige lo simple.

## Contexto

Trabajo en un equipo pequeño de una consultora. Una marca de ropa de Francia quiere un **prototipo visual** de su próxima tienda online, antes de pasar al desarrollo completo. Soy novato, así que explícame cada paso en lenguaje simple y con comentarios breves en el código.

## Qué pide el cliente

- **SEO bien trabajado:** estructura semántica, contenido indexable y buenas prácticas.
- **Diseño moderno y consistente** en todas las vistas.
- **Responsive completo:** móvil, tablet y escritorio (mobile-first).
- **5 vistas principales** en archivos separados.

## Estructura de archivos

Crea solo estos archivos:

```
/
├── index.html        (Home)
├── catalogo.html     (Catálogo)
├── producto.html     (Vista de producto)
├── carrito.html      (Carrito)
└── checkout.html     (Formulario de pago)
```

## Reglas para todas las vistas

- [ ] Estructura HTML5 semántica: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`.
- [ ] Un solo `<h1>` por página, con títulos ordenados (`h1`, `h2`, `h3`).
- [ ] En cada `<head>`: `<title>` único, `meta description`, `meta viewport` y `lang`.
- [ ] Todas las imágenes con `alt` descriptivo (usa imágenes de ejemplo, como `https://placehold.co`).
- [ ] La **navbar y el footer** son iguales en las 5 vistas: copia el mismo código en cada archivo.
- [ ] Usa una paleta de colores y una tipografía únicas para todo el sitio.
- [ ] Nombre de la marca: inventa uno de ejemplo y úsalo en todo el sitio.
- [ ] Textos en español.

## Vista 1: Home (`index.html`)

- [ ] **Navbar:** logo, barra de búsqueda y menú de cuenta de usuario.
- [ ] **Sección hero** que destaque productos especiales o campañas de la marca.
- [ ] **Dos secciones con listado horizontal de cards de producto:**
  - Nuevos lanzamientos
  - Más vendidos
- [ ] **Footer** con estas secciones:
  - Categorías: calzados, pantalones, camisas, accesorios
  - Legal: términos y condiciones, política de privacidad, sobre la marca
  - Contacto

## Vista 2: Catálogo (`catalogo.html`)

- [ ] Misma navbar y footer.
- [ ] **Barra de filtros** antes del listado:
  - Filtro por categoría
  - Filtro por talla
- [ ] **Rejilla (grid) de 4 columnas × 5 filas** = 20 productos visibles como referencia (en móvil y tablet se ajusta a menos columnas).

## Vista 3: Producto (`producto.html`)

- [ ] Misma navbar y footer.
- [ ] **Diseño en dos columnas:**
  - Izquierda: foto del producto, ocupando más o menos la mitad del ancho.
  - Derecha: nombre, código o referencia, talla, precio, selector de cantidad y botón **"Agregar al carrito"**.
- [ ] Debajo, una sección de **descripción detallada** con:
  - Materiales
  - Uso recomendado o escenarios donde se puede usar la prenda

## Vista 4: Carrito (`carrito.html`)

- [ ] Misma navbar y footer.
- [ ] Vista completa del carrito (**no** un panel lateral).
- [ ] **3 productos de ejemplo**, cada uno con: miniatura, precio unitario, cantidad y total por producto.
- [ ] **Cuadro de totales** con: subtotal, impuestos, total y botón **"Comprar"**, que enlaza a `checkout.html`.

## Vista 5: Checkout (`checkout.html`)

- [ ] Misma navbar y footer.
- [ ] Flujo visual en **3 pasos**, con un indicador de pasos arriba (sin JavaScript):
  1. Datos personales
  2. Dirección de entrega
  3. Pago con tarjeta (datos de tarjeta)
- [ ] Usa `<form>`, `<fieldset>`, `<legend>` y `<label>` asociados a cada campo con `for`.
- [ ] Tipos de input adecuados (`email`, `tel`, `text`, `number`).

## Cómo quiero que trabajes

1. **Antes de escribir código**, dime en pocas líneas tu plan y espera mi confirmación.
2. Haz **una vista a la vez**, en este orden: Home, Catálogo, Producto, Carrito, Checkout.
3. Al terminar cada vista, explícame qué hiciste y espera mi confirmación para seguir.
4. Al final, dime el comando exacto para ver el sitio en mi equipo (por ejemplo `npx serve`).
````

**Resultado:** Copilot creó las 5 vistas. El diseño quedó bien, pero al revisar `index.html` encontré varios problemas (abajo).

---

## Revisión que hice del resultado

Revisé el código de `index.html` contra los requisitos y encontré:

- No tenía **Schema.org**, y el enunciado lo pide.
- En móvil desaparecían la búsqueda y las categorías, sin alternativa.
- Los precios estaban en **$**, y la marca es francesa.
- Faltaban `aria-label` en la búsqueda, en los dos `nav` y en los botones "Ver", y los emojis no tenían texto accesible.
- El amarillo de los precios tenía poco contraste.
- "Contacto" aparecía dos veces en el footer.
- El nombre de la marca estaba escrito de dos formas, y el copyright decía 2024.

---

## Prompt 2: correcciones y Schema.org

Lo usé para corregir lo que encontré en la revisión.

````markdown
# Correcciones del prototipo de tienda online (Élégance Couture)

## ⚠️ Reglas importantes (léelas primero)

- Usa **solo HTML y Tailwind CSS** (por CDN).
- **No uses** React, Vue, Node ni ningún framework o herramienta de build.
- **No uses JavaScript.** Para el menú de móvil usa solo HTML (por ejemplo `<details>` y `<summary>`).
- **No cambies nada que no esté en esta lista.** El diseño actual me gusta.
- Soy novato: explícame cada cambio en lenguaje simple.

## Contexto

Ya existen 5 archivos: `index.html`, `catalogo.html`, `producto.html`, `carrito.html` y `checkout.html`. La **navbar y el footer se repiten** en los cinco, así que los cambios de esas partes deben quedar **iguales en todos los archivos**.

## Cómo quiero que trabajes

1. Empieza con `index.html`, aplica los cambios y espera mi confirmación.
2. Luego pasa a `catalogo.html`, `producto.html`, `carrito.html` y `checkout.html`, de uno en uno.
3. Al terminar cada archivo, dime en pocas líneas qué cambiaste.

---

## Parte A: correcciones de navbar y footer (en las 5 vistas)

### Marca
- [ ] Unifica el nombre como **Élégance Couture** (con acentos) en `<title>`, `meta description`, logo, footer y copyright.

### Navbar: móvil y accesibilidad
- [ ] En móvil la **barra de búsqueda** y las **categorías** están ocultas y no hay alternativa. Haz que se puedan usar en móvil, solo con HTML (`<details>` y `<summary>` como menú desplegable).
- [ ] Envuelve la búsqueda en `<form role="search">` y dale al campo un `aria-label="Buscar prendas"`.
- [ ] Pon `aria-label` a cada `<nav>`: `aria-label="Principal"` y `aria-label="Categorías"`.
- [ ] Los enlaces de **Carrito** y **favoritos (❤️)** deben tener texto accesible: agrega `aria-label` y marca el emoji con `aria-hidden="true"`.

### Footer
- [ ] En **Legal** deja solo: Términos y Condiciones, Política de Privacidad y Sobre la Marca. **Quita "Contacto"** de esa lista, porque ya existe la sección Contacto.
- [ ] Cambia el copyright a **2026**.

### Contraste
- [ ] Cambia el amarillo `yellow-600` por `yellow-700` en textos (logo "COUTURE", precios y enlaces), para mejorar el contraste. Mantén el diseño.

---

## Parte B: correcciones de contenido

### Moneda
- [ ] Cambia el símbolo **$** por **€** en todos los precios (la marca es francesa). Escribe el precio así: `89 €`.

### Botones "Ver" (en las cards de producto)
- [ ] Hazlos accesibles: agrega `aria-label` con el nombre del producto, por ejemplo `aria-label="Ver Chaqueta Denim Premium"`.

### Vista de producto (`producto.html`)
- [ ] El botón debe decir exactamente **"Añadir al carrito"**.

### Imágenes
- [ ] Agrega `width="400"` y `height="500"` a las imágenes de las cards, y `loading="lazy"` a las que no están al inicio de la página.

### Código limpio
- [ ] Reemplaza el `style="min-width: min-content;"` por la clase equivalente de Tailwind (`min-w-min`).

---

## Parte C: Schema.org (JSON-LD)

Agrega cada bloque dentro del `<head>`, en un `<script type="application/ld+json">`.

**Regla de oro:** los datos del Schema deben **coincidir con lo que se ve en la página**: mismo nombre, precio, referencia y moneda (**EUR**).

### `index.html`
- [ ] `Organization`: nombre "Élégance Couture", `url`, `logo`, `email` (info@elegancecouture.fr), `telephone` (+33 1 23 45 67 89) y `address` (París, Francia).
- [ ] `WebSite`: nombre y `url`. **No** incluyas `SearchAction`, porque la búsqueda aún no funciona.

### `catalogo.html`
- [ ] `CollectionPage` con un `ItemList` de los productos visibles (nombre, `url` y posición).
- [ ] `BreadcrumbList`: Inicio > Catálogo.

### `producto.html`
- [ ] `Product` con: `name`, `sku` (la referencia), `image`, `description`, `brand` (Élégance Couture), `material` y un `offers` de tipo `Offer` con `price`, `priceCurrency: "EUR"` y `availability: "https://schema.org/InStock"`.
- [ ] `BreadcrumbList`: Inicio > Catálogo > nombre del producto.

### `carrito.html` y `checkout.html`
- [ ] **Sin Schema.org.** Agrega `<meta name="robots" content="noindex">`, porque no deben aparecer en buscadores.

### Dirección web
- [ ] Todavía no hay dirección definitiva. Usa `https://www.ejemplo.com/` como marcador y ponlo en un comentario HTML (`<!-- Reemplazar por la URL real -->`).

---

## Al terminar

1. Dime, en una lista corta, qué archivos cambiaste y qué cambios hiciste.
2. Indícame cómo validar el Schema.org (validator.schema.org y el Rich Results Test de Google).
3. Recuérdame el comando para ver el sitio en mi equipo (por ejemplo `npx serve`).
````

**Resultado:** Copilot aplicó las correcciones. Después subí cada vista a su rama y revisé cada Pull Request en **Files changed** antes del merge.
