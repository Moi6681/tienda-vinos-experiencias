# Tienda de Experiencias de Cata de Vino — Plan de Implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Construir una tienda Shopify con tema personalizado para vender kits de cata de vino, incluyendo catálogo con filtros por nivel y temática, páginas de producto, y páginas de contenido digital accesibles por QR.

**Architecture:** Tema Shopify personalizado construido sobre Dawn (tema oficial de Shopify), con CSS custom properties para el sistema de diseño (colores, tipografía), secciones custom para cada bloque de la home, y una plantilla de página dedicada para el contenido digital QR. Los metadatos de producto usan tags de Shopify para el filtrado por nivel y temática.

**Tech Stack:** Shopify (plataforma e-commerce), Shopify CLI, Liquid (templating), CSS custom properties, Google Fonts (Nunito + Inter), Dawn theme como base.

## Global Constraints

- Idioma: Español — todo el copy en español
- Paleta: Borgoña `#7B2D42`, Crema `#F5EFE0`, Oliva `#8FB339`, Carbón `#2C2C2C`
- Fuentes: Nunito (títulos), Inter (cuerpo) — desde Google Fonts
- Tono: Casual, divertido, segunda persona ("tú"), sin esnobismo vinícola
- Precio: ~15–30 € — reflejar accesibilidad en el copy
- Base del tema: Dawn (versión más reciente)
- Tags de producto: `nivel:principiante`, `nivel:intermedio`, `nivel:experto`, `tematica:region`, `tematica:uva`, `tematica:maridaje`
- URL páginas QR: `/pages/kit-[handle-del-producto]` — no indexadas en menús
- Mobile-first: todas las secciones deben funcionar en móvil

---

### Task 1: Configuración del entorno Shopify

**Files:**
- Create: `vinos-experiencias/` (estructura completa del tema Dawn)
- Create: `vinos-experiencias/.gitignore`

**Interfaces:**
- Produces: Servidor local de desarrollo en `http://127.0.0.1:9292`

- [ ] **Step 1: Crear cuenta Shopify Partners y tienda de desarrollo**

  Ir a [partners.shopify.com](https://partners.shopify.com) → Crear cuenta (gratis) → Stores → Add store → Development store.
  Nombre sugerido: `vinos-experiencias-dev`

- [ ] **Step 2: Instalar Shopify CLI**

  ```bash
  npm install -g @shopify/cli @shopify/theme
  ```

  Verificar:
  ```bash
  shopify version
  ```
  Esperado: `shopify/X.X.X`

- [ ] **Step 3: Autenticar con la tienda**

  ```bash
  shopify auth login
  ```
  Sigue el flujo de autenticación en el navegador.

- [ ] **Step 4: Inicializar tema desde Dawn**

  ```bash
  shopify theme init vinos-experiencias --clone-url https://github.com/Shopify/dawn.git
  cd vinos-experiencias
  ```

- [ ] **Step 5: Crear .gitignore**

  Crear `vinos-experiencias/.gitignore` con:
  ```
  node_modules/
  .env
  *.log
  .DS_Store
  ```

- [ ] **Step 6: Arrancar servidor local**

  ```bash
  shopify theme dev --store tu-tienda.myshopify.com
  ```
  Esperado: Preview en `http://127.0.0.1:9292`. Dejar corriendo en una terminal.

- [ ] **Step 7: Verificar con theme check**

  ```bash
  shopify theme check
  ```
  Esperado: 0 errores en la instalación limpia de Dawn.

- [ ] **Step 8: Commit inicial**

  ```bash
  git init
  git add .
  git commit -m "feat: init tema Shopify desde Dawn"
  ```

---

### Task 2: Sistema de diseño — Colores y tipografía

**Files:**
- Modify: `assets/base.css`
- Modify: `layout/theme.liquid`

**Interfaces:**
- Produces: Variables CSS globales `--color-primario`, `--color-fondo`, `--color-acento`, `--color-texto`, fuentes Nunito e Inter disponibles en todo el tema

- [ ] **Step 1: Añadir Google Fonts al layout principal**

  En `layout/theme.liquid`, dentro de `<head>`, ANTES de la línea `{{ 'base.css' | asset_url | stylesheet_tag }}`, añadir:
  ```liquid
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
  ```

- [ ] **Step 2: Sobrescribir variables CSS de Dawn**

  Al inicio de `assets/base.css`, añadir estas variables (sobreescriben las de Dawn):
  ```css
  :root {
    /* Paleta de color */
    --color-primario: 123, 45, 66;       /* #7B2D42 Borgoña */
    --color-fondo: 245, 239, 224;        /* #F5EFE0 Crema */
    --color-acento: 143, 179, 57;        /* #8FB339 Oliva */
    --color-texto: 44, 44, 44;           /* #2C2C2C Carbón */
    --color-blanco: 255, 255, 255;

    /* Aliases para Dawn (Dawn usa estas variables internamente) */
    --color-background: var(--color-fondo);
    --color-foreground: var(--color-texto);
    --color-button: var(--color-acento);
    --color-button-text: var(--color-blanco);
    --color-secondary-button: var(--color-primario);

    /* Tipografía */
    --font-heading-family: 'Nunito', sans-serif;
    --font-heading-weight: 700;
    --font-body-family: 'Inter', sans-serif;
    --font-body-weight: 400;

    /* Espaciado base */
    --spacing-xs: 0.5rem;
    --spacing-sm: 1rem;
    --spacing-md: 2rem;
    --spacing-lg: 4rem;
    --spacing-xl: 6rem;

    /* Radio de borde */
    --border-radius-sm: 8px;
    --border-radius-md: 16px;
    --border-radius-lg: 24px;
  }

  body {
    background-color: rgb(var(--color-fondo));
    color: rgb(var(--color-texto));
    font-family: var(--font-body-family);
  }

  h1, h2, h3, h4, h5, h6 {
    font-family: var(--font-heading-family);
    font-weight: var(--font-heading-weight);
    color: rgb(var(--color-primario));
  }

  .btn-primario {
    background-color: rgb(var(--color-acento));
    color: rgb(var(--color-blanco));
    padding: 0.875rem 2rem;
    border-radius: var(--border-radius-sm);
    font-family: var(--font-heading-family);
    font-weight: 700;
    font-size: 1rem;
    border: none;
    cursor: pointer;
    text-decoration: none;
    display: inline-block;
    transition: opacity 0.2s ease;
  }

  .btn-primario:hover {
    opacity: 0.9;
  }

  .btn-secundario {
    background-color: transparent;
    color: rgb(var(--color-primario));
    padding: 0.875rem 2rem;
    border-radius: var(--border-radius-sm);
    font-family: var(--font-heading-family);
    font-weight: 700;
    font-size: 1rem;
    border: 2px solid rgb(var(--color-primario));
    cursor: pointer;
    text-decoration: none;
    display: inline-block;
    transition: all 0.2s ease;
  }

  .btn-secundario:hover {
    background-color: rgb(var(--color-primario));
    color: rgb(var(--color-blanco));
  }
  ```

- [ ] **Step 3: Verificar con theme check**

  ```bash
  shopify theme check
  ```
  Esperado: 0 errores.

- [ ] **Step 4: Verificar en el navegador**

  Abrir `http://127.0.0.1:9292`. El fondo debe ser crema (#F5EFE0), los títulos en borgoña, fuente Nunito visible en los headings.

- [ ] **Step 5: Commit**

  ```bash
  git add assets/base.css layout/theme.liquid
  git commit -m "feat: sistema de diseño — colores y tipografía personalizados"
  ```

---

### Task 3: Layout — Header y Footer

**Files:**
- Modify: `sections/header.liquid`
- Modify: `sections/footer.liquid`
- Modify: `assets/base.css`

**Interfaces:**
- Consumes: Variables CSS de Task 2 (`--color-primario`, `--color-fondo`, `--color-acento`)
- Produces: Navegación principal con logo y menú; footer con links, redes sociales y newsletter

- [ ] **Step 1: Personalizar estilos del header**

  Al final de `assets/base.css`, añadir:
  ```css
  /* ===== HEADER ===== */
  .header {
    background-color: rgb(var(--color-fondo));
    border-bottom: 2px solid rgb(var(--color-primario));
    padding: 1rem var(--spacing-md);
  }

  .header__heading-link {
    font-family: var(--font-heading-family);
    font-size: 1.5rem;
    font-weight: 800;
    color: rgb(var(--color-primario));
    text-decoration: none;
  }

  .header__menu-item a {
    font-family: var(--font-body-family);
    font-weight: 500;
    color: rgb(var(--color-texto));
    text-decoration: none;
    transition: color 0.2s;
  }

  .header__menu-item a:hover {
    color: rgb(var(--color-primario));
  }
  ```

- [ ] **Step 2: Actualizar el logo en el admin**

  En el panel de Shopify → Online Store → Themes → Customize → Header.
  Subir logo o usar texto "🍷 TuMarca" como nombre de la tienda (se cambiará cuando haya logo definitivo).

- [ ] **Step 3: Configurar menú de navegación principal**

  En el panel de Shopify → Online Store → Navigation → Main menu:
  - Inicio → `/`
  - Kits → `/collections/todos`
  - Cómo funciona → `/#como-funciona`
  - Sobre nosotros → `/pages/sobre-nosotros`
  - Contacto → `/pages/contacto`

- [ ] **Step 4: Personalizar estilos del footer**

  Al final de `assets/base.css`, añadir:
  ```css
  /* ===== FOOTER ===== */
  .footer {
    background-color: rgb(var(--color-primario));
    color: rgb(var(--color-fondo));
    padding: var(--spacing-lg) var(--spacing-md);
    margin-top: var(--spacing-xl);
  }

  .footer a {
    color: rgba(var(--color-fondo), 0.8);
    text-decoration: none;
    transition: color 0.2s;
  }

  .footer a:hover {
    color: rgb(var(--color-fondo));
  }

  .footer__heading {
    color: rgb(var(--color-fondo));
    font-family: var(--font-heading-family);
    font-size: 1rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin-bottom: var(--spacing-sm);
  }

  .footer__tagline {
    font-size: 0.875rem;
    opacity: 0.7;
    margin-top: var(--spacing-xs);
  }
  ```

- [ ] **Step 5: Verificar en el navegador (móvil y escritorio)**

  Abrir `http://127.0.0.1:9292`. Verificar:
  - Header en fondo crema con borde borgoña
  - Footer en fondo borgoña
  - Menú hamburguesa funciona en móvil

- [ ] **Step 6: Commit**

  ```bash
  git add sections/header.liquid sections/footer.liquid assets/base.css
  git commit -m "feat: header y footer con identidad visual de marca"
  ```

---

### Task 4: Home — Hero y Cómo funciona

**Files:**
- Create: `sections/hero-principal.liquid`
- Create: `sections/como-funciona.liquid`
- Modify: `templates/index.json`
- Modify: `assets/base.css`

**Interfaces:**
- Consumes: Variables CSS de Task 2, clases `.btn-primario` de Task 2
- Produces: Secciones `hero-principal` y `como-funciona` disponibles en el editor de temas

- [ ] **Step 1: Crear sección Hero**

  Crear `sections/hero-principal.liquid`:
  ```liquid
  <section class="hero-principal" id="hero">
    <div class="hero-principal__contenido">
      <h1 class="hero-principal__titulo">{{ section.settings.titulo }}</h1>
      <p class="hero-principal__subtitulo">{{ section.settings.subtitulo }}</p>
      <a href="{{ section.settings.url_cta }}" class="btn-primario hero-principal__cta">
        {{ section.settings.texto_cta }}
      </a>
    </div>
    {% if section.settings.imagen_kit != blank %}
    <div class="hero-principal__imagen">
      {{ section.settings.imagen_kit | image_url: width: 600 | image_tag: loading: 'eager', alt: 'Kit de cata de vino' }}
    </div>
    {% endif %}
  </section>

  {% schema %}
  {
    "name": "Hero Principal",
    "tag": "section",
    "settings": [
      {
        "type": "text",
        "id": "titulo",
        "label": "Título",
        "default": "Cata vinos. Ríete. Aprende. Repite."
      },
      {
        "type": "textarea",
        "id": "subtitulo",
        "label": "Subtítulo",
        "default": "Kits de cata con vinos seleccionados y juegos para disfrutar con tus amigos. Sin rollos, sin snobismo."
      },
      {
        "type": "text",
        "id": "texto_cta",
        "label": "Texto del botón",
        "default": "Ver kits"
      },
      {
        "type": "url",
        "id": "url_cta",
        "label": "URL del botón"
      },
      {
        "type": "image_picker",
        "id": "imagen_kit",
        "label": "Imagen del kit"
      }
    ],
    "presets": [
      {
        "name": "Hero Principal"
      }
    ]
  }
  {% endschema %}
  ```

- [ ] **Step 2: Estilos del Hero**

  Al final de `assets/base.css`, añadir:
  ```css
  /* ===== HERO ===== */
  .hero-principal {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: var(--spacing-lg);
    align-items: center;
    padding: var(--spacing-xl) var(--spacing-md);
    max-width: 1200px;
    margin: 0 auto;
  }

  .hero-principal__titulo {
    font-size: clamp(2rem, 5vw, 3.5rem);
    line-height: 1.1;
    margin-bottom: var(--spacing-sm);
    color: rgb(var(--color-primario));
  }

  .hero-principal__subtitulo {
    font-size: 1.125rem;
    color: rgb(var(--color-texto));
    opacity: 0.8;
    margin-bottom: var(--spacing-md);
    max-width: 480px;
  }

  .hero-principal__imagen img {
    width: 100%;
    border-radius: var(--border-radius-lg);
    box-shadow: 0 20px 60px rgba(var(--color-primario), 0.2);
  }

  @media (max-width: 768px) {
    .hero-principal {
      grid-template-columns: 1fr;
      text-align: center;
    }
    .hero-principal__imagen {
      order: -1;
    }
    .hero-principal__subtitulo {
      max-width: 100%;
    }
  }
  ```

- [ ] **Step 3: Crear sección Cómo Funciona**

  Crear `sections/como-funciona.liquid`:
  ```liquid
  <section class="como-funciona" id="como-funciona">
    <div class="como-funciona__contenedor">
      <h2 class="como-funciona__titulo">{{ section.settings.titulo }}</h2>
      <div class="como-funciona__pasos">
        {% for block in section.blocks %}
          <div class="como-funciona__paso" {{ block.shopify_attributes }}>
            <div class="como-funciona__numero">{{ forloop.index }}</div>
            <h3 class="como-funciona__paso-titulo">{{ block.settings.titulo }}</h3>
            <p class="como-funciona__paso-desc">{{ block.settings.descripcion }}</p>
          </div>
        {% endfor %}
      </div>
    </div>
  </section>

  {% schema %}
  {
    "name": "Cómo funciona",
    "tag": "section",
    "settings": [
      {
        "type": "text",
        "id": "titulo",
        "label": "Título de la sección",
        "default": "¿Cómo funciona?"
      }
    ],
    "blocks": [
      {
        "type": "paso",
        "name": "Paso",
        "settings": [
          {
            "type": "text",
            "id": "titulo",
            "label": "Título del paso",
            "default": "Elige tu kit"
          },
          {
            "type": "textarea",
            "id": "descripcion",
            "label": "Descripción",
            "default": "Principiante, intermedio o experto. Por uvas, regiones o maridajes."
          }
        ]
      }
    ],
    "presets": [
      {
        "name": "Cómo funciona",
        "blocks": [
          { "type": "paso", "settings": { "titulo": "Elige tu kit", "descripcion": "Principiante, intermedio o experto. Por uvas, regiones o maridajes." } },
          { "type": "paso", "settings": { "titulo": "Reúne a tus amigos", "descripcion": "El kit llega a casa listo para abrir. Ni apps ni complicaciones." } },
          { "type": "paso", "settings": { "titulo": "Abre y juega", "descripcion": "Catad, puntuad, reíros. Y aprended sin daros cuenta." } }
        ]
      }
    ]
  }
  {% endschema %}
  ```

- [ ] **Step 4: Estilos de Cómo Funciona**

  Al final de `assets/base.css`, añadir:
  ```css
  /* ===== CÓMO FUNCIONA ===== */
  .como-funciona {
    background-color: rgb(var(--color-primario));
    padding: var(--spacing-xl) var(--spacing-md);
  }

  .como-funciona__contenedor {
    max-width: 1200px;
    margin: 0 auto;
    text-align: center;
  }

  .como-funciona__titulo {
    color: rgb(var(--color-fondo));
    font-size: clamp(1.5rem, 3vw, 2.5rem);
    margin-bottom: var(--spacing-lg);
  }

  .como-funciona__pasos {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: var(--spacing-md);
  }

  .como-funciona__paso {
    padding: var(--spacing-md);
  }

  .como-funciona__numero {
    width: 56px;
    height: 56px;
    background-color: rgb(var(--color-acento));
    color: rgb(var(--color-blanco));
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: var(--font-heading-family);
    font-weight: 800;
    font-size: 1.5rem;
    margin: 0 auto var(--spacing-sm);
  }

  .como-funciona__paso-titulo {
    color: rgb(var(--color-fondo));
    font-size: 1.25rem;
    margin-bottom: var(--spacing-xs);
  }

  .como-funciona__paso-desc {
    color: rgba(var(--color-fondo), 0.8);
    font-size: 0.9375rem;
    line-height: 1.6;
  }

  @media (max-width: 768px) {
    .como-funciona__pasos {
      grid-template-columns: 1fr;
    }
  }
  ```

- [ ] **Step 5: Añadir secciones a la home (templates/index.json)**

  Abrir `templates/index.json` y añadir las dos secciones nuevas en el array `order` y en el objeto `sections`. El archivo debe quedar con esta estructura (mantener las secciones de Dawn que ya existan si son útiles, o reemplazar):
  ```json
  {
    "sections": {
      "hero-principal": {
        "type": "hero-principal",
        "settings": {}
      },
      "como-funciona": {
        "type": "como-funciona",
        "settings": {}
      }
    },
    "order": [
      "hero-principal",
      "como-funciona"
    ]
  }
  ```

- [ ] **Step 6: Verificar en el navegador**

  Abrir `http://127.0.0.1:9292`. Verificar:
  - Hero con dos columnas (texto + imagen) en escritorio
  - Una columna en móvil
  - Sección "Cómo funciona" con fondo borgoña y 3 pasos con círculos oliva

- [ ] **Step 7: Commit**

  ```bash
  git add sections/hero-principal.liquid sections/como-funciona.liquid templates/index.json assets/base.css
  git commit -m "feat: home — secciones hero y cómo funciona"
  ```

---

### Task 5: Home — Kits destacados, el juego, para quién y testimonios

**Files:**
- Create: `sections/kits-destacados.liquid`
- Create: `sections/el-juego.liquid`
- Create: `sections/para-quien.liquid`
- Create: `sections/testimonios.liquid`
- Create: `snippets/tarjeta-producto.liquid`
- Modify: `templates/index.json`
- Modify: `assets/base.css`

**Interfaces:**
- Consumes: Variables CSS de Task 2, snippet `tarjeta-producto` (definido en esta tarea)
- Produces: Home completa con las 7 secciones diseñadas en el spec

- [ ] **Step 1: Crear snippet tarjeta-producto**

  Crear `snippets/tarjeta-producto.liquid`:
  ```liquid
  {% comment %}
    Renderizar: {% render 'tarjeta-producto', producto: product %}
  {% endcomment %}
  <article class="tarjeta-producto">
    <a href="{{ producto.url }}" class="tarjeta-producto__link">
      {% if producto.featured_image %}
        {{ producto.featured_image | image_url: width: 400 | image_tag: class: 'tarjeta-producto__imagen', alt: producto.title, loading: 'lazy' }}
      {% endif %}
      <div class="tarjeta-producto__cuerpo">
        {% assign nivel_tag = producto.tags | where: "nivel:", "" | first %}
        {% if nivel_tag %}
          <span class="badge-nivel badge-nivel--{{ nivel_tag | remove: 'nivel:' }}">
            {{ nivel_tag | remove: 'nivel:' | capitalize }}
          </span>
        {% endif %}
        <h3 class="tarjeta-producto__nombre">{{ producto.title }}</h3>
        <p class="tarjeta-producto__precio">{{ producto.price | money }}</p>
        <span class="btn-primario tarjeta-producto__btn">Ver kit</span>
      </div>
    </a>
  </article>
  ```

- [ ] **Step 2: Estilos de tarjeta-producto y badge-nivel**

  Al final de `assets/base.css`, añadir:
  ```css
  /* ===== TARJETA PRODUCTO ===== */
  .tarjeta-producto {
    background: rgb(var(--color-blanco));
    border-radius: var(--border-radius-md);
    overflow: hidden;
    box-shadow: 0 4px 20px rgba(var(--color-texto), 0.08);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }

  .tarjeta-producto:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 40px rgba(var(--color-texto), 0.15);
  }

  .tarjeta-producto__link {
    text-decoration: none;
    color: inherit;
    display: block;
  }

  .tarjeta-producto__imagen {
    width: 100%;
    aspect-ratio: 4/3;
    object-fit: cover;
  }

  .tarjeta-producto__cuerpo {
    padding: var(--spacing-sm);
  }

  .tarjeta-producto__nombre {
    font-size: 1.125rem;
    color: rgb(var(--color-primario));
    margin: var(--spacing-xs) 0;
  }

  .tarjeta-producto__precio {
    font-size: 1.25rem;
    font-weight: 700;
    color: rgb(var(--color-acento));
    margin-bottom: var(--spacing-sm);
  }

  .tarjeta-producto__btn {
    width: 100%;
    text-align: center;
    font-size: 0.875rem;
    padding: 0.625rem 1rem;
  }

  /* Badges de nivel */
  .badge-nivel {
    display: inline-block;
    padding: 0.25rem 0.75rem;
    border-radius: 999px;
    font-size: 0.75rem;
    font-weight: 700;
    font-family: var(--font-heading-family);
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .badge-nivel--principiante {
    background-color: #E8F5E9;
    color: #2E7D32;
  }

  .badge-nivel--intermedio {
    background-color: #FFF3E0;
    color: #E65100;
  }

  .badge-nivel--experto {
    background-color: #F3E5F5;
    color: #6A1B9A;
  }
  ```

- [ ] **Step 3: Crear sección Kits Destacados**

  Crear `sections/kits-destacados.liquid`:
  ```liquid
  <section class="kits-destacados">
    <div class="kits-destacados__contenedor">
      <h2 class="kits-destacados__titulo">{{ section.settings.titulo }}</h2>
      <p class="kits-destacados__subtitulo">{{ section.settings.subtitulo }}</p>
      <div class="kits-destacados__grid">
        {% assign coleccion = collections[section.settings.coleccion] %}
        {% if coleccion != blank %}
          {% for producto in coleccion.products limit: section.settings.limite %}
            {% render 'tarjeta-producto', producto: producto %}
          {% endfor %}
        {% else %}
          {% for i in (1..4) %}
            <div class="tarjeta-producto tarjeta-producto--placeholder">
              {{ 'product-' | append: i | placeholder_svg_tag: 'tarjeta-producto__imagen' }}
              <div class="tarjeta-producto__cuerpo">
                <span class="badge-nivel badge-nivel--principiante">Principiante</span>
                <h3 class="tarjeta-producto__nombre">Kit de ejemplo {{ i }}</h3>
                <p class="tarjeta-producto__precio">19,99 €</p>
                <span class="btn-primario tarjeta-producto__btn">Ver kit</span>
              </div>
            </div>
          {% endfor %}
        {% endif %}
      </div>
      <div class="kits-destacados__ver-todos">
        <a href="/collections/todos" class="btn-secundario">Ver todos los kits</a>
      </div>
    </div>
  </section>

  {% schema %}
  {
    "name": "Kits destacados",
    "tag": "section",
    "settings": [
      {
        "type": "text",
        "id": "titulo",
        "label": "Título",
        "default": "Nuestros kits"
      },
      {
        "type": "text",
        "id": "subtitulo",
        "label": "Subtítulo",
        "default": "Elige el tuyo y empieza a disfrutar"
      },
      {
        "type": "collection",
        "id": "coleccion",
        "label": "Colección a mostrar"
      },
      {
        "type": "range",
        "id": "limite",
        "label": "Número de productos",
        "min": 2,
        "max": 8,
        "default": 4
      }
    ],
    "presets": [{ "name": "Kits destacados" }]
  }
  {% endschema %}
  ```

- [ ] **Step 4: Crear sección El Juego**

  Crear `sections/el-juego.liquid`:
  ```liquid
  <section class="el-juego">
    <div class="el-juego__contenedor">
      <div class="el-juego__texto">
        <h2>{{ section.settings.titulo }}</h2>
        <p>{{ section.settings.descripcion }}</p>
        <div class="el-juego__niveles">
          {% for block in section.blocks %}
            <div class="el-juego__nivel" {{ block.shopify_attributes }}>
              <span class="badge-nivel badge-nivel--{{ block.settings.clase }}">{{ block.settings.nombre }}</span>
              <p>{{ block.settings.descripcion }}</p>
            </div>
          {% endfor %}
        </div>
      </div>
    </div>
  </section>

  {% schema %}
  {
    "name": "El Juego",
    "tag": "section",
    "settings": [
      {
        "type": "text",
        "id": "titulo",
        "label": "Título",
        "default": "Cata, compite y aprende"
      },
      {
        "type": "textarea",
        "id": "descripcion",
        "label": "Descripción",
        "default": "Cada kit incluye una guía de cata y retos para competir con tus amigos. Con tres niveles de dificultad para que nadie se quede atrás... ni se aburra."
      }
    ],
    "blocks": [
      {
        "type": "nivel",
        "name": "Nivel",
        "settings": [
          { "type": "text", "id": "nombre", "label": "Nombre del nivel", "default": "Principiante" },
          { "type": "text", "id": "clase", "label": "Clase CSS", "default": "principiante" },
          { "type": "textarea", "id": "descripcion", "label": "Descripción", "default": "Perfectos si estás empezando. Aprendes sin darte cuenta." }
        ]
      }
    ],
    "presets": [
      {
        "name": "El Juego",
        "blocks": [
          { "type": "nivel", "settings": { "nombre": "Principiante", "clase": "principiante", "descripcion": "Perfectos si estás empezando. Aprendes sin darte cuenta." }},
          { "type": "nivel", "settings": { "nombre": "Intermedio", "clase": "intermedio", "descripcion": "Ya sabes algo. Ahora ponlo a prueba y aprende más." }},
          { "type": "nivel", "settings": { "nombre": "Experto", "clase": "experto", "descripcion": "Para los que de verdad quieren profundizar. Retos serios." }}
        ]
      }
    ]
  }
  {% endschema %}
  ```

- [ ] **Step 5: Crear sección Para Quién**

  Crear `sections/para-quien.liquid`:
  ```liquid
  <section class="para-quien">
    <div class="para-quien__contenedor">
      <h2 class="para-quien__titulo">{{ section.settings.titulo }}</h2>
      <div class="para-quien__bloques">
        {% for block in section.blocks %}
          <div class="para-quien__bloque" {{ block.shopify_attributes }}>
            <div class="para-quien__emoji">{{ block.settings.emoji }}</div>
            <h3>{{ block.settings.titulo }}</h3>
            <p>{{ block.settings.descripcion }}</p>
            <a href="{{ block.settings.url_cta }}" class="btn-primario">{{ block.settings.texto_cta }}</a>
          </div>
        {% endfor %}
      </div>
    </div>
  </section>

  {% schema %}
  {
    "name": "Para quién",
    "tag": "section",
    "settings": [
      { "type": "text", "id": "titulo", "label": "Título", "default": "¿Para quién es?" }
    ],
    "blocks": [
      {
        "type": "bloque",
        "name": "Bloque",
        "settings": [
          { "type": "text", "id": "emoji", "label": "Emoji", "default": "🥂" },
          { "type": "text", "id": "titulo", "label": "Título", "default": "Para una noche con amigos" },
          { "type": "textarea", "id": "descripcion", "label": "Descripción", "default": "Un plan diferente. Abres el kit, repartes las copas y empieza la diversión. El vino es la excusa perfecta." },
          { "type": "text", "id": "texto_cta", "label": "Texto botón", "default": "Quiero disfrutar" },
          { "type": "url", "id": "url_cta", "label": "URL botón" }
        ]
      }
    ],
    "presets": [
      {
        "name": "Para quién",
        "blocks": [
          { "type": "bloque", "settings": { "emoji": "🥂", "titulo": "Para una noche con amigos", "descripcion": "Un plan diferente. Abres el kit, repartes las copas y empieza la diversión. El vino es la excusa perfecta.", "texto_cta": "Quiero disfrutar" }},
          { "type": "bloque", "settings": { "emoji": "🍇", "titulo": "Para el que quiere aprender de verdad", "descripcion": "Descubre regiones, variedades y aromas. Con retos que te hacen pensar. Sin aburrirte, prometido.", "texto_cta": "Quiero aprender" }}
        ]
      }
    ]
  }
  {% endschema %}
  ```

- [ ] **Step 6: Crear sección Testimonios**

  Crear `sections/testimonios.liquid`:
  ```liquid
  <section class="testimonios">
    <div class="testimonios__contenedor">
      <h2 class="testimonios__titulo">{{ section.settings.titulo }}</h2>
      <div class="testimonios__grid">
        {% for block in section.blocks %}
          <blockquote class="testimonios__item" {{ block.shopify_attributes }}>
            <p class="testimonios__texto">"{{ block.settings.texto }}"</p>
            <footer class="testimonios__autor">— {{ block.settings.autor }}</footer>
          </blockquote>
        {% endfor %}
      </div>
    </div>
  </section>

  {% schema %}
  {
    "name": "Testimonios",
    "tag": "section",
    "settings": [
      { "type": "text", "id": "titulo", "label": "Título", "default": "Lo que dicen quienes ya lo probaron" }
    ],
    "blocks": [
      {
        "type": "testimonio",
        "name": "Testimonio",
        "settings": [
          { "type": "textarea", "id": "texto", "label": "Testimonio", "default": "Una noche increíble. Aprendimos un montón y nos reímos mucho más." },
          { "type": "text", "id": "autor", "label": "Autor", "default": "Laura y sus amigos, Madrid" }
        ]
      }
    ],
    "presets": [
      {
        "name": "Testimonios",
        "blocks": [
          { "type": "testimonio", "settings": { "texto": "Una noche increíble. Aprendimos un montón y nos reímos mucho más.", "autor": "Laura y sus amigos, Madrid" }},
          { "type": "testimonio", "settings": { "texto": "El regalo perfecto para mi pareja. Lo repetiremos seguro.", "autor": "Carlos, Barcelona" }},
          { "type": "testimonio", "settings": { "texto": "Llevaba años queriendo aprender de vino. Esto lo hace divertido de verdad.", "autor": "Marta, Sevilla" }}
        ]
      }
    ]
  }
  {% endschema %}
  ```

- [ ] **Step 7: Estilos de las secciones de home restantes**

  Al final de `assets/base.css`, añadir:
  ```css
  /* ===== KITS DESTACADOS ===== */
  .kits-destacados {
    padding: var(--spacing-xl) var(--spacing-md);
    max-width: 1200px;
    margin: 0 auto;
    text-align: center;
  }

  .kits-destacados__titulo {
    font-size: clamp(1.5rem, 3vw, 2.5rem);
    margin-bottom: var(--spacing-xs);
  }

  .kits-destacados__subtitulo {
    color: rgba(var(--color-texto), 0.7);
    margin-bottom: var(--spacing-lg);
  }

  .kits-destacados__grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: var(--spacing-md);
    text-align: left;
  }

  .kits-destacados__ver-todos {
    margin-top: var(--spacing-lg);
  }

  /* ===== EL JUEGO ===== */
  .el-juego {
    background-color: rgb(var(--color-fondo));
    padding: var(--spacing-xl) var(--spacing-md);
    border-top: 2px solid rgba(var(--color-primario), 0.1);
    border-bottom: 2px solid rgba(var(--color-primario), 0.1);
  }

  .el-juego__contenedor {
    max-width: 800px;
    margin: 0 auto;
  }

  .el-juego__contenedor h2 {
    font-size: clamp(1.5rem, 3vw, 2.5rem);
    margin-bottom: var(--spacing-sm);
  }

  .el-juego__contenedor p {
    margin-bottom: var(--spacing-md);
    font-size: 1.0625rem;
    line-height: 1.7;
  }

  .el-juego__niveles {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-sm);
  }

  .el-juego__nivel {
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
    background: rgb(var(--color-blanco));
    padding: var(--spacing-sm);
    border-radius: var(--border-radius-sm);
  }

  .el-juego__nivel p {
    margin: 0;
    font-size: 0.9375rem;
  }

  /* ===== PARA QUIÉN ===== */
  .para-quien {
    padding: var(--spacing-xl) var(--spacing-md);
    background-color: rgb(var(--color-fondo));
  }

  .para-quien__contenedor {
    max-width: 1200px;
    margin: 0 auto;
    text-align: center;
  }

  .para-quien__titulo {
    font-size: clamp(1.5rem, 3vw, 2.5rem);
    margin-bottom: var(--spacing-lg);
  }

  .para-quien__bloques {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: var(--spacing-md);
    text-align: left;
  }

  .para-quien__bloque {
    background: rgb(var(--color-blanco));
    padding: var(--spacing-md);
    border-radius: var(--border-radius-md);
    border-left: 4px solid rgb(var(--color-acento));
  }

  .para-quien__emoji {
    font-size: 2.5rem;
    margin-bottom: var(--spacing-sm);
  }

  .para-quien__bloque h3 {
    font-size: 1.375rem;
    margin-bottom: var(--spacing-xs);
  }

  .para-quien__bloque p {
    color: rgba(var(--color-texto), 0.75);
    margin-bottom: var(--spacing-md);
    line-height: 1.6;
  }

  @media (max-width: 768px) {
    .para-quien__bloques {
      grid-template-columns: 1fr;
    }
  }

  /* ===== TESTIMONIOS ===== */
  .testimonios {
    background-color: rgb(var(--color-primario));
    padding: var(--spacing-xl) var(--spacing-md);
    text-align: center;
  }

  .testimonios__contenedor {
    max-width: 1200px;
    margin: 0 auto;
  }

  .testimonios__titulo {
    color: rgb(var(--color-fondo));
    font-size: clamp(1.5rem, 3vw, 2.5rem);
    margin-bottom: var(--spacing-lg);
  }

  .testimonios__grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: var(--spacing-md);
  }

  .testimonios__item {
    background: rgba(var(--color-fondo), 0.1);
    border-radius: var(--border-radius-md);
    padding: var(--spacing-md);
    margin: 0;
    text-align: left;
  }

  .testimonios__texto {
    color: rgb(var(--color-fondo));
    font-size: 1rem;
    line-height: 1.7;
    margin-bottom: var(--spacing-sm);
    font-style: italic;
  }

  .testimonios__autor {
    color: rgba(var(--color-fondo), 0.6);
    font-size: 0.875rem;
  }
  ```

- [ ] **Step 8: Actualizar templates/index.json con todas las secciones**

  Reemplazar contenido de `templates/index.json`:
  ```json
  {
    "sections": {
      "hero-principal": { "type": "hero-principal", "settings": {} },
      "como-funciona": { "type": "como-funciona", "settings": {} },
      "kits-destacados": { "type": "kits-destacados", "settings": {} },
      "el-juego": { "type": "el-juego", "settings": {} },
      "para-quien": { "type": "para-quien", "settings": {} },
      "testimonios": { "type": "testimonios", "settings": {} }
    },
    "order": [
      "hero-principal",
      "como-funciona",
      "kits-destacados",
      "el-juego",
      "para-quien",
      "testimonios"
    ]
  }
  ```

- [ ] **Step 9: Verificar la home completa en el navegador**

  Abrir `http://127.0.0.1:9292`. Comprobar todas las secciones en orden, y que en móvil se ven bien.

- [ ] **Step 10: Commit**

  ```bash
  git add sections/ snippets/tarjeta-producto.liquid templates/index.json assets/base.css
  git commit -m "feat: home completa — kits, el juego, para quién, testimonios"
  ```

---

### Task 6: Estructura de productos en Shopify

**Files:**
- No code files — configuración en el panel de Shopify admin

**Interfaces:**
- Produces: Productos con tags de nivel y temática, colecciones filtradas, menús de navegación configurados

- [ ] **Step 1: Crear las colecciones de nivel**

  En Shopify Admin → Products → Collections → Create collection:
  - Nombre: `Principiante` / Handle: `principiante`
    - Tipo: Automated — Conditions: Product tag is equal to `nivel:principiante`
  - Nombre: `Intermedio` / Handle: `intermedio`
    - Tipo: Automated — Conditions: Product tag is equal to `nivel:intermedio`
  - Nombre: `Experto` / Handle: `experto`
    - Tipo: Automated — Conditions: Product tag is equal to `nivel:experto`

- [ ] **Step 2: Crear las colecciones de temática**

  Crear tres más:
  - Nombre: `Por región` / Handle: `region` — Tag: `tematica:region`
  - Nombre: `Por uva` / Handle: `uva` — Tag: `tematica:uva`
  - Nombre: `Por maridaje` / Handle: `maridaje` — Tag: `tematica:maridaje`

- [ ] **Step 3: Crear colección general "Todos los kits"**

  Nombre: `Todos los kits` / Handle: `todos`
  Tipo: Automated — Conditions: Product tag contains `nivel:`

- [ ] **Step 4: Crear 2-3 productos de prueba**

  Products → Add product:
  - Título: `Kit Vinos Blancos — Principiante`
  - Precio: `19.99`
  - Tags: `nivel:principiante`, `tematica:uva`
  - Descripción: breve descripción de prueba
  - Imagen: subir foto de prueba o placeholder

  Repetir para: `Kit Ribera del Duero — Intermedio` (tags: `nivel:intermedio`, `tematica:region`) y `Kit Tempranillo vs Garnacha — Experto` (tags: `nivel:experto`, `tematica:uva`)

- [ ] **Step 5: Verificar que las colecciones se llenan automáticamente**

  En cada colección, verificar que los productos de prueba aparecen en su colección correspondiente.

---

### Task 7: Página de catálogo (colección con filtros)

**Files:**
- Create: `sections/catalogo-filtros.liquid`
- Modify: `templates/collection.json`
- Modify: `assets/base.css`

**Interfaces:**
- Consumes: `snippets/tarjeta-producto.liquid` de Task 5, tags de productos de Task 6
- Produces: Página `/collections/todos` con filtros por nivel y temática funcionales

- [ ] **Step 1: Crear sección de filtros y grid**

  Crear `sections/catalogo-filtros.liquid`:
  ```liquid
  <section class="catalogo">
    <div class="catalogo__contenedor">
      <div class="catalogo__cabecera">
        <h1 class="catalogo__titulo">{{ collection.title }}</h1>
        <p class="catalogo__desc">{{ collection.description }}</p>
      </div>

      <div class="catalogo__layout">
        <aside class="catalogo__filtros">
          <h2 class="catalogo__filtros-titulo">Filtrar por</h2>

          <div class="catalogo__filtro-grupo">
            <h3 class="catalogo__filtro-label">Nivel</h3>
            {% assign niveles = 'principiante,intermedio,experto' | split: ',' %}
            {% for nivel in niveles %}
              <label class="catalogo__filtro-opcion">
                <input type="checkbox" class="filtro-check" data-filtro="nivel:{{ nivel }}"
                  {% if current_tags contains 'nivel:' | append: nivel %}checked{% endif %}>
                <span class="badge-nivel badge-nivel--{{ nivel }}">{{ nivel | capitalize }}</span>
              </label>
            {% endfor %}
          </div>

          <div class="catalogo__filtro-grupo">
            <h3 class="catalogo__filtro-label">Temática</h3>
            {% assign tematicas = 'region,uva,maridaje' | split: ',' %}
            {% assign nombres = 'Por región,Por uva,Por maridaje' | split: ',' %}
            {% for tematica in tematicas %}
              <label class="catalogo__filtro-opcion">
                <input type="checkbox" class="filtro-check" data-filtro="tematica:{{ tematica }}"
                  {% if current_tags contains 'tematica:' | append: tematica %}checked{% endif %}>
                {{ nombres[forloop.index0] }}
              </label>
            {% endfor %}
          </div>
        </aside>

        <div class="catalogo__productos">
          {% paginate collection.products by 12 %}
            {% if collection.products.size > 0 %}
              <div class="catalogo__grid" id="productos-grid">
                {% for producto in collection.products %}
                  {% render 'tarjeta-producto', producto: producto %}
                {% endfor %}
              </div>
              {% if paginate.pages > 1 %}
                <div class="catalogo__paginacion">
                  {{ paginate | default_pagination }}
                </div>
              {% endif %}
            {% else %}
              <p class="catalogo__vacio">No hay kits con estos filtros. ¡Prueba otra combinación!</p>
            {% endif %}
          {% endpaginate %}
        </div>
      </div>
    </div>
  </section>

  <script>
    document.querySelectorAll('.filtro-check').forEach(function(checkbox) {
      checkbox.addEventListener('change', function() {
        var tags = [];
        document.querySelectorAll('.filtro-check:checked').forEach(function(c) {
          tags.push(c.dataset.filtro);
        });
        if (tags.length === 0) {
          window.location.href = '/collections/todos';
        } else {
          window.location.href = '/collections/todos/' + tags.join('+');
        }
      });
    });
  </script>

  {% schema %}
  {
    "name": "Catálogo con filtros",
    "tag": "section",
    "settings": [],
    "presets": [{ "name": "Catálogo con filtros" }]
  }
  {% endschema %}
  ```

- [ ] **Step 2: Estilos del catálogo**

  Al final de `assets/base.css`, añadir:
  ```css
  /* ===== CATÁLOGO ===== */
  .catalogo {
    padding: var(--spacing-md) var(--spacing-md) var(--spacing-xl);
    max-width: 1200px;
    margin: 0 auto;
  }

  .catalogo__cabecera {
    margin-bottom: var(--spacing-lg);
  }

  .catalogo__titulo {
    font-size: clamp(1.75rem, 4vw, 3rem);
  }

  .catalogo__desc {
    color: rgba(var(--color-texto), 0.7);
    font-size: 1.0625rem;
  }

  .catalogo__layout {
    display: grid;
    grid-template-columns: 240px 1fr;
    gap: var(--spacing-lg);
    align-items: start;
  }

  .catalogo__filtros {
    position: sticky;
    top: 100px;
    background: rgb(var(--color-blanco));
    border-radius: var(--border-radius-md);
    padding: var(--spacing-md);
    box-shadow: 0 2px 12px rgba(var(--color-texto), 0.06);
  }

  .catalogo__filtros-titulo {
    font-size: 1rem;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: rgba(var(--color-texto), 0.5);
    margin-bottom: var(--spacing-md);
  }

  .catalogo__filtro-grupo {
    margin-bottom: var(--spacing-md);
  }

  .catalogo__filtro-label {
    font-size: 0.9375rem;
    font-weight: 700;
    color: rgb(var(--color-primario));
    margin-bottom: var(--spacing-xs);
  }

  .catalogo__filtro-opcion {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    cursor: pointer;
    padding: 0.25rem 0;
    font-size: 0.9375rem;
  }

  .catalogo__filtro-opcion input {
    accent-color: rgb(var(--color-acento));
  }

  .catalogo__grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: var(--spacing-md);
  }

  .catalogo__vacio {
    text-align: center;
    padding: var(--spacing-xl);
    color: rgba(var(--color-texto), 0.5);
  }

  .catalogo__paginacion {
    margin-top: var(--spacing-lg);
    text-align: center;
  }

  @media (max-width: 768px) {
    .catalogo__layout {
      grid-template-columns: 1fr;
    }
    .catalogo__filtros {
      position: static;
      display: flex;
      flex-wrap: wrap;
      gap: var(--spacing-md);
    }
    .catalogo__filtro-grupo {
      margin-bottom: 0;
      min-width: 140px;
    }
  }
  ```

- [ ] **Step 3: Actualizar template de colección**

  Reemplazar `templates/collection.json`:
  ```json
  {
    "sections": {
      "catalogo-filtros": {
        "type": "catalogo-filtros",
        "settings": {}
      }
    },
    "order": ["catalogo-filtros"]
  }
  ```

- [ ] **Step 4: Verificar en el navegador**

  Abrir `http://127.0.0.1:9292/collections/todos`. Verificar:
  - Los 3 productos de prueba aparecen en el grid
  - Los checkboxes de nivel filtran correctamente (cambia la URL y filtra)
  - En móvil los filtros se muestran horizontalmente

- [ ] **Step 5: Commit**

  ```bash
  git add sections/catalogo-filtros.liquid templates/collection.json assets/base.css
  git commit -m "feat: página de catálogo con filtros por nivel y temática"
  ```

---

### Task 8: Página de producto

**Files:**
- Create: `sections/producto-detalle.liquid`
- Modify: `templates/product.json`
- Modify: `assets/base.css`

**Interfaces:**
- Consumes: Variables CSS de Task 2, colecciones de Task 6
- Produces: Página de producto con fotos, descripción, qué incluye, cómo se juega, los vinos, mención del QR, y botón sticky de compra en móvil

- [ ] **Step 1: Crear sección de producto**

  Crear `sections/producto-detalle.liquid`:
  ```liquid
  <div class="producto-detalle">
    <div class="producto-detalle__contenedor">

      <!-- Galería de imágenes -->
      <div class="producto-detalle__galeria">
        {% if product.featured_image %}
          <div class="producto-detalle__imagen-principal">
            {{ product.featured_image | image_url: width: 700 | image_tag: loading: 'eager', alt: product.title }}
          </div>
        {% endif %}
        {% if product.images.size > 1 %}
          <div class="producto-detalle__miniaturas">
            {% for imagen in product.images %}
              {{ imagen | image_url: width: 150 | image_tag: class: 'producto-detalle__miniatura', alt: product.title, loading: 'lazy' }}
            {% endfor %}
          </div>
        {% endif %}
      </div>

      <!-- Info del producto -->
      <div class="producto-detalle__info">
        {% assign nivel_tag = product.tags | where: "nivel:", "" | first %}
        {% if nivel_tag %}
          <span class="badge-nivel badge-nivel--{{ nivel_tag | remove: 'nivel:' }}">
            {{ nivel_tag | remove: 'nivel:' | capitalize }}
          </span>
        {% endif %}

        <h1 class="producto-detalle__titulo">{{ product.title }}</h1>
        <p class="producto-detalle__precio">{{ product.price | money }}</p>

        <div class="producto-detalle__descripcion">
          {{ product.description }}
        </div>

        {% if section.settings.que_incluye != blank %}
        <div class="producto-detalle__incluye">
          <h2>¿Qué incluye?</h2>
          <div class="producto-detalle__incluye-contenido">
            {{ section.settings.que_incluye }}
          </div>
        </div>
        {% endif %}

        {% if section.settings.como_se_juega != blank %}
        <div class="producto-detalle__juego">
          <h2>¿Cómo se juega?</h2>
          {{ section.settings.como_se_juega }}
        </div>
        {% endif %}

        <!-- Botón de compra -->
        <div class="producto-detalle__compra" id="compra-fija">
          {% form 'product', product %}
            <input type="hidden" name="id" value="{{ product.selected_or_first_available_variant.id }}">
            <button type="submit" class="btn-primario producto-detalle__btn-compra"
              {% unless product.available %}disabled{% endunless %}>
              {% if product.available %}
                Añadir al carrito — {{ product.price | money }}
              {% else %}
                Agotado por ahora
              {% endif %}
            </button>
          {% endform %}
        </div>

        <!-- Mención del QR -->
        {% if section.settings.pagina_qr != blank %}
        <div class="producto-detalle__qr">
          <p>📱 Este kit incluye un <strong>QR con contenido digital exclusivo</strong>: vídeos de cada vino, reglas ampliadas y curiosidades. Solo accesible con el kit en mano.</p>
        </div>
        {% endif %}
      </div>
    </div>

    <!-- Los vinos -->
    {% if section.blocks.size > 0 %}
    <div class="producto-detalle__vinos">
      <div class="producto-detalle__vinos-contenedor">
        <h2>Los vinos del kit</h2>
        <div class="producto-detalle__vinos-grid">
          {% for block in section.blocks %}
            <div class="vino-card" {{ block.shopify_attributes }}>
              {% if block.settings.imagen != blank %}
                {{ block.settings.imagen | image_url: width: 200 | image_tag: class: 'vino-card__imagen', alt: block.settings.nombre, loading: 'lazy' }}
              {% endif %}
              <div class="vino-card__info">
                <h3 class="vino-card__nombre">{{ block.settings.nombre }}</h3>
                <p class="vino-card__origen">{{ block.settings.origen }}</p>
                <p class="vino-card__notas">{{ block.settings.notas }}</p>
              </div>
            </div>
          {% endfor %}
        </div>
      </div>
    </div>
    {% endif %}
  </div>

  <!-- Botón sticky en móvil -->
  <div class="producto-detalle__compra-sticky">
    {% form 'product', product %}
      <input type="hidden" name="id" value="{{ product.selected_or_first_available_variant.id }}">
      <button type="submit" class="btn-primario"
        {% unless product.available %}disabled{% endunless %}>
        {% if product.available %}Añadir al carrito — {{ product.price | money }}{% else %}Agotado{% endif %}
      </button>
    {% endform %}
  </div>

  {% schema %}
  {
    "name": "Producto detalle",
    "tag": "div",
    "settings": [
      {
        "type": "richtext",
        "id": "que_incluye",
        "label": "¿Qué incluye?",
        "default": "<ul><li>2 botellas de vino seleccionado</li><li>Tarjetas de cata</li><li>Fichas de retos por niveles</li><li>QR con contenido digital</li></ul>"
      },
      {
        "type": "richtext",
        "id": "como_se_juega",
        "label": "¿Cómo se juega?",
        "default": "<p>Cada cata tiene 3 rondas. En cada ronda catáis el vino siguiendo la guía y luego completáis los retos del nivel elegido. Al final, quien más puntos tenga... pone el siguiente kit.</p>"
      },
      {
        "type": "page",
        "id": "pagina_qr",
        "label": "Página de contenido QR (opcional)"
      }
    ],
    "blocks": [
      {
        "type": "vino",
        "name": "Vino",
        "settings": [
          { "type": "image_picker", "id": "imagen", "label": "Imagen de la botella" },
          { "type": "text", "id": "nombre", "label": "Nombre del vino", "default": "Nombre del vino" },
          { "type": "text", "id": "origen", "label": "Origen", "default": "Ribera del Duero, España" },
          { "type": "textarea", "id": "notas", "label": "Notas de cata (sin tecnicismos)", "default": "Tinto con sabor a frutos rojos, un poco especiado y largo en boca. Muy fácil de disfrutar." }
        ]
      }
    ],
    "presets": [{ "name": "Producto detalle" }]
  }
  {% endschema %}
  ```

- [ ] **Step 2: Estilos de la página de producto**

  Al final de `assets/base.css`, añadir:
  ```css
  /* ===== PRODUCTO DETALLE ===== */
  .producto-detalle__contenedor {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: var(--spacing-lg);
    max-width: 1200px;
    margin: var(--spacing-md) auto;
    padding: 0 var(--spacing-md);
    align-items: start;
  }

  .producto-detalle__imagen-principal img {
    width: 100%;
    border-radius: var(--border-radius-md);
  }

  .producto-detalle__miniaturas {
    display: flex;
    gap: 0.5rem;
    margin-top: 0.5rem;
  }

  .producto-detalle__miniatura {
    width: 72px;
    height: 72px;
    object-fit: cover;
    border-radius: var(--border-radius-sm);
    cursor: pointer;
    border: 2px solid transparent;
    transition: border-color 0.2s;
  }

  .producto-detalle__miniatura:hover {
    border-color: rgb(var(--color-acento));
  }

  .producto-detalle__titulo {
    font-size: clamp(1.5rem, 3vw, 2.25rem);
    margin: var(--spacing-xs) 0;
  }

  .producto-detalle__precio {
    font-size: 2rem;
    font-weight: 800;
    color: rgb(var(--color-acento));
    font-family: var(--font-heading-family);
    margin-bottom: var(--spacing-md);
  }

  .producto-detalle__descripcion,
  .producto-detalle__juego {
    margin-bottom: var(--spacing-md);
    line-height: 1.7;
  }

  .producto-detalle__incluye,
  .producto-detalle__juego {
    margin-bottom: var(--spacing-md);
  }

  .producto-detalle__incluye h2,
  .producto-detalle__juego h2 {
    font-size: 1.125rem;
    margin-bottom: var(--spacing-xs);
  }

  .producto-detalle__incluye-contenido ul {
    padding-left: 1.25rem;
    line-height: 2;
  }

  .producto-detalle__btn-compra {
    width: 100%;
    text-align: center;
    padding: 1rem;
    font-size: 1.125rem;
    margin-bottom: var(--spacing-sm);
  }

  .producto-detalle__qr {
    background: rgba(var(--color-acento), 0.1);
    border-left: 3px solid rgb(var(--color-acento));
    padding: var(--spacing-sm);
    border-radius: 0 var(--border-radius-sm) var(--border-radius-sm) 0;
    font-size: 0.9375rem;
    line-height: 1.6;
  }

  /* Vinos del kit */
  .producto-detalle__vinos {
    background-color: rgb(var(--color-fondo));
    border-top: 2px solid rgba(var(--color-primario), 0.1);
    padding: var(--spacing-xl) var(--spacing-md);
    margin-top: var(--spacing-xl);
  }

  .producto-detalle__vinos-contenedor {
    max-width: 1200px;
    margin: 0 auto;
  }

  .producto-detalle__vinos h2 {
    font-size: 2rem;
    margin-bottom: var(--spacing-lg);
  }

  .producto-detalle__vinos-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: var(--spacing-md);
  }

  .vino-card {
    background: rgb(var(--color-blanco));
    border-radius: var(--border-radius-md);
    overflow: hidden;
    display: flex;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm);
    align-items: flex-start;
  }

  .vino-card__imagen {
    width: 80px;
    height: 110px;
    object-fit: cover;
    border-radius: var(--border-radius-sm);
    flex-shrink: 0;
  }

  .vino-card__nombre {
    font-size: 1rem;
    margin-bottom: 0.25rem;
    color: rgb(var(--color-primario));
  }

  .vino-card__origen {
    font-size: 0.8125rem;
    color: rgba(var(--color-texto), 0.5);
    margin-bottom: 0.5rem;
    font-style: italic;
  }

  .vino-card__notas {
    font-size: 0.875rem;
    line-height: 1.5;
  }

  /* Sticky CTA móvil */
  .producto-detalle__compra-sticky {
    display: none;
  }

  @media (max-width: 768px) {
    .producto-detalle__contenedor {
      grid-template-columns: 1fr;
    }

    .producto-detalle__compra {
      display: none;
    }

    .producto-detalle__compra-sticky {
      display: block;
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      padding: var(--spacing-sm);
      background: rgb(var(--color-fondo));
      border-top: 1px solid rgba(var(--color-primario), 0.15);
      z-index: 100;
    }

    .producto-detalle__compra-sticky .btn-primario {
      width: 100%;
      text-align: center;
    }
  }
  ```

- [ ] **Step 3: Actualizar template de producto**

  Reemplazar `templates/product.json`:
  ```json
  {
    "sections": {
      "producto-detalle": {
        "type": "producto-detalle",
        "settings": {}
      }
    },
    "order": ["producto-detalle"]
  }
  ```

- [ ] **Step 4: Verificar en el navegador**

  Abrir `http://127.0.0.1:9292/products/[handle-del-producto-de-prueba]`. Comprobar:
  - Dos columnas en escritorio (galería izq, info der)
  - Badge de nivel visible
  - Botón de compra funcional (añade al carrito)
  - En móvil: una columna, botón sticky en la parte inferior

- [ ] **Step 5: Commit**

  ```bash
  git add sections/producto-detalle.liquid templates/product.json assets/base.css
  git commit -m "feat: página de producto con galería, vinos, niveles y sticky CTA"
  ```

---

### Task 9: Páginas de contenido digital (QR)

**Files:**
- Create: `sections/qr-contenido.liquid`
- Create: `templates/page.qr-contenido.json`
- Modify: `assets/base.css`

**Interfaces:**
- Consumes: Variables CSS de Task 2
- Produces: Template de página `/pages/kit-[handle]` accesible por QR, con fichas de vinos, reglas ampliadas y extras

- [ ] **Step 1: Crear sección de contenido QR**

  Crear `sections/qr-contenido.liquid`:
  ```liquid
  <div class="qr-contenido">

    <!-- Bienvenida -->
    <section class="qr-contenido__bienvenida">
      <div class="qr-contenido__bienvenida-inner">
        <div class="qr-contenido__logo">🍷</div>
        <h1 class="qr-contenido__titulo">{{ section.settings.titulo_kit }}</h1>
        <p class="qr-contenido__intro">{{ section.settings.intro }}</p>
      </div>
    </section>

    <!-- Los vinos -->
    {% if section.blocks.size > 0 %}
    <section class="qr-contenido__vinos">
      <div class="qr-contenido__seccion-inner">
        <h2 class="qr-contenido__seccion-titulo">Los vinos de esta noche</h2>
        <div class="qr-contenido__vinos-lista">
          {% for block in section.blocks %}
            {% if block.type == 'vino' %}
            <div class="qr-vino" {{ block.shopify_attributes }}>
              <div class="qr-vino__header">
                <h3 class="qr-vino__nombre">{{ block.settings.nombre }}</h3>
                <span class="qr-vino__origen">{{ block.settings.origen }}</span>
              </div>
              {% if block.settings.video_url != blank %}
                <div class="qr-vino__video">
                  <iframe src="{{ block.settings.video_url }}" frameborder="0" allowfullscreen loading="lazy"></iframe>
                </div>
              {% endif %}
              <div class="qr-vino__historia">
                <h4>Su historia</h4>
                <p>{{ block.settings.historia }}</p>
              </div>
              <div class="qr-vino__notas">
                <h4>Lo que vas a notar</h4>
                <p>{{ block.settings.notas }}</p>
              </div>
            </div>
            {% endif %}
          {% endfor %}
        </div>
      </div>
    </section>
    {% endif %}

    <!-- Reglas ampliadas -->
    {% if section.settings.reglas != blank %}
    <section class="qr-contenido__reglas">
      <div class="qr-contenido__seccion-inner">
        <h2 class="qr-contenido__seccion-titulo">Las reglas (versión completa)</h2>
        <div class="qr-contenido__reglas-texto">
          {{ section.settings.reglas }}
        </div>
      </div>
    </section>
    {% endif %}

    <!-- Extras -->
    <section class="qr-contenido__extras">
      <div class="qr-contenido__seccion-inner">
        <h2 class="qr-contenido__seccion-titulo">Para completar la noche</h2>
        <div class="qr-contenido__extras-grid">
          {% if section.settings.maridaje != blank %}
          <div class="qr-extra-card">
            <div class="qr-extra-card__emoji">🍕</div>
            <h3>Maridajes sugeridos</h3>
            <p>{{ section.settings.maridaje }}</p>
          </div>
          {% endif %}
          {% if section.settings.musica != blank %}
          <div class="qr-extra-card">
            <div class="qr-extra-card__emoji">🎵</div>
            <h3>Música para la noche</h3>
            <p>{{ section.settings.musica }}</p>
          </div>
          {% endif %}
          {% if section.settings.curiosidad != blank %}
          <div class="qr-extra-card">
            <div class="qr-extra-card__emoji">🧠</div>
            <h3>¿Sabías que...?</h3>
            <p>{{ section.settings.curiosidad }}</p>
          </div>
          {% endif %}
        </div>
      </div>
    </section>

    <!-- Siguiente kit CTA -->
    <section class="qr-contenido__cta-siguiente">
      <h2>¿Quieres más?</h2>
      <p>Hay más kits esperándote. Sube de nivel o prueba una temática diferente.</p>
      <a href="/collections/todos" class="btn-primario">Ver todos los kits</a>
    </section>

  </div>

  {% schema %}
  {
    "name": "Contenido QR",
    "tag": "div",
    "settings": [
      { "type": "text", "id": "titulo_kit", "label": "Nombre del kit", "default": "Kit Vinos Blancos — Principiante" },
      { "type": "textarea", "id": "intro", "label": "Introducción", "default": "¡Bienvenidos a vuestra cata! Esta noche vais a descubrir tres vinos blancos increíbles. Nada de rollos técnicos — solo disfrutar, aprender y competir." },
      { "type": "richtext", "id": "reglas", "label": "Reglas ampliadas" },
      { "type": "textarea", "id": "maridaje", "label": "Maridajes sugeridos", "default": "Tabla de quesos, jamón ibérico, salmón ahumado o unas aceitunas y listo." },
      { "type": "textarea", "id": "musica", "label": "Música recomendada", "default": "Busca en Spotify 'Jazz para cenas' o 'Indie folk español'. Ambiente asegurado." },
      { "type": "textarea", "id": "curiosidad", "label": "Curiosidad", "default": "El vino blanco no existe como variedad — es el resultado de fermentar sin pieles. Por eso puede hacerse con uvas tintas también." }
    ],
    "blocks": [
      {
        "type": "vino",
        "name": "Vino",
        "settings": [
          { "type": "text", "id": "nombre", "label": "Nombre del vino", "default": "Albariño Mar de Frades" },
          { "type": "text", "id": "origen", "label": "Origen", "default": "Rías Baixas, Galicia" },
          { "type": "url", "id": "video_url", "label": "URL del vídeo (YouTube embed o similar)" },
          { "type": "textarea", "id": "historia", "label": "Historia del vino", "default": "Viene de la costa de Galicia, donde el océano Atlántico le da ese toque salino tan especial. La bodega lleva décadas mimando esta uva gallega por excelencia." },
          { "type": "textarea", "id": "notas", "label": "Lo que vas a notar", "default": "Olor a melocotón y flores blancas. En boca fresco, con ese punto salado al final. Muy fácil de beber." }
        ]
      }
    ],
    "presets": [{ "name": "Contenido QR" }]
  }
  {% endschema %}
  ```

- [ ] **Step 2: Crear template de página QR**

  Crear `templates/page.qr-contenido.json`:
  ```json
  {
    "sections": {
      "qr-contenido": {
        "type": "qr-contenido",
        "settings": {}
      }
    },
    "order": ["qr-contenido"]
  }
  ```

- [ ] **Step 3: Estilos de las páginas QR**

  Al final de `assets/base.css`, añadir:
  ```css
  /* ===== CONTENIDO QR ===== */
  .qr-contenido__bienvenida {
    background: linear-gradient(135deg, rgb(var(--color-primario)), #5a1f30);
    padding: var(--spacing-xl) var(--spacing-md);
    text-align: center;
    color: rgb(var(--color-fondo));
  }

  .qr-contenido__bienvenida-inner {
    max-width: 700px;
    margin: 0 auto;
  }

  .qr-contenido__logo {
    font-size: 4rem;
    margin-bottom: var(--spacing-sm);
  }

  .qr-contenido__titulo {
    color: rgb(var(--color-fondo));
    font-size: clamp(1.75rem, 5vw, 3rem);
    margin-bottom: var(--spacing-sm);
  }

  .qr-contenido__intro {
    color: rgba(var(--color-fondo), 0.85);
    font-size: 1.125rem;
    line-height: 1.7;
  }

  .qr-contenido__seccion-inner {
    max-width: 900px;
    margin: 0 auto;
    padding: var(--spacing-xl) var(--spacing-md);
  }

  .qr-contenido__seccion-titulo {
    font-size: clamp(1.375rem, 3vw, 2rem);
    margin-bottom: var(--spacing-lg);
    border-bottom: 3px solid rgb(var(--color-acento));
    padding-bottom: var(--spacing-sm);
  }

  /* Fichas de vino */
  .qr-contenido__vinos {
    background-color: rgb(var(--color-fondo));
  }

  .qr-contenido__vinos-lista {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-lg);
  }

  .qr-vino {
    background: rgb(var(--color-blanco));
    border-radius: var(--border-radius-md);
    overflow: hidden;
    box-shadow: 0 4px 20px rgba(var(--color-texto), 0.07);
  }

  .qr-vino__header {
    background-color: rgb(var(--color-primario));
    padding: var(--spacing-sm) var(--spacing-md);
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 0.5rem;
  }

  .qr-vino__nombre {
    color: rgb(var(--color-fondo));
    font-size: 1.25rem;
    margin: 0;
  }

  .qr-vino__origen {
    color: rgba(var(--color-fondo), 0.7);
    font-size: 0.875rem;
    font-style: italic;
  }

  .qr-vino__video {
    position: relative;
    padding-bottom: 56.25%;
    height: 0;
    overflow: hidden;
  }

  .qr-vino__video iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
  }

  .qr-vino__historia,
  .qr-vino__notas {
    padding: var(--spacing-sm) var(--spacing-md);
    border-bottom: 1px solid rgba(var(--color-texto), 0.08);
  }

  .qr-vino__historia h4,
  .qr-vino__notas h4 {
    font-size: 0.8125rem;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: rgb(var(--color-acento));
    margin-bottom: 0.5rem;
  }

  .qr-vino__historia p,
  .qr-vino__notas p {
    line-height: 1.7;
    font-size: 0.9375rem;
  }

  /* Reglas */
  .qr-contenido__reglas {
    background-color: rgba(var(--color-primario), 0.04);
  }

  .qr-contenido__reglas-texto {
    line-height: 1.8;
  }

  /* Extras */
  .qr-contenido__extras {
    background-color: rgb(var(--color-fondo));
  }

  .qr-contenido__extras-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: var(--spacing-md);
  }

  .qr-extra-card {
    background: rgb(var(--color-blanco));
    border-radius: var(--border-radius-md);
    padding: var(--spacing-md);
    text-align: center;
  }

  .qr-extra-card__emoji {
    font-size: 2.5rem;
    margin-bottom: var(--spacing-xs);
  }

  .qr-extra-card h3 {
    font-size: 1rem;
    margin-bottom: 0.5rem;
    color: rgb(var(--color-primario));
  }

  .qr-extra-card p {
    font-size: 0.9375rem;
    line-height: 1.6;
    color: rgba(var(--color-texto), 0.75);
  }

  /* CTA final */
  .qr-contenido__cta-siguiente {
    background-color: rgb(var(--color-acento));
    padding: var(--spacing-xl) var(--spacing-md);
    text-align: center;
  }

  .qr-contenido__cta-siguiente h2 {
    color: rgb(var(--color-blanco));
    font-size: 2rem;
    margin-bottom: var(--spacing-xs);
  }

  .qr-contenido__cta-siguiente p {
    color: rgba(var(--color-blanco), 0.85);
    margin-bottom: var(--spacing-md);
    font-size: 1.0625rem;
  }

  .qr-contenido__cta-siguiente .btn-primario {
    background-color: rgb(var(--color-blanco));
    color: rgb(var(--color-acento));
  }
  ```

- [ ] **Step 4: Crear una página QR de prueba en Shopify Admin**

  En Shopify Admin → Online Store → Pages → Add page:
  - Título: `Kit Vinos Blancos — Principiante`
  - Handle (URL): `kit-vinos-blancos-principiante`
  - Template: seleccionar `qr-contenido`
  - Guardar

- [ ] **Step 5: Personalizar el contenido de la página desde el editor de temas**

  Online Store → Themes → Customize → navegar a la nueva página → añadir bloques de vino y rellenar el contenido de ejemplo.

- [ ] **Step 6: Verificar en el navegador**

  Abrir `http://127.0.0.1:9292/pages/kit-vinos-blancos-principiante`. Verificar:
  - Header de bienvenida en borgoña
  - Fichas de vinos con header oscuro
  - Sección de extras con las 3 tarjetas
  - CTA final en verde oliva
  - Todo funciona en móvil

- [ ] **Step 7: Commit**

  ```bash
  git add sections/qr-contenido.liquid templates/page.qr-contenido.json assets/base.css
  git commit -m "feat: páginas de contenido digital accesibles por QR"
  ```

---

### Task 10: Pulido final y configuración de la tienda

**Files:**
- Modify: `layout/theme.liquid`
- Modify: `config/settings_data.json`
- Modify: `assets/base.css`

**Interfaces:**
- Consumes: Todo lo construido en Tasks 1-9
- Produces: Tienda lista para publicar con SEO básico, 404 personalizado, configuración de pagos y envíos

- [ ] **Step 1: Configurar meta tags SEO básicos en theme.liquid**

  En `layout/theme.liquid`, dentro de `<head>`, añadir después de `<title>`:
  ```liquid
  <meta name="description" content="{% if page_description %}{{ page_description }}{% else %}Kits de cata de vino para disfrutar con amigos. Aprende jugando con vinos seleccionados y materiales de cata. Desde 19,99 €.{% endif %}">
  <meta property="og:title" content="{{ page_title }}">
  <meta property="og:description" content="{% if page_description %}{{ page_description }}{% else %}Kits de cata de vino para disfrutar con amigos.{% endif %}">
  {% if product and product.featured_image %}
    <meta property="og:image" content="{{ product.featured_image | image_url: width: 1200 }}">
  {% endif %}
  ```

- [ ] **Step 2: Personalizar página 404**

  En Shopify Admin → Online Store → Themes → Edit code → Templates → `404.json` (o `404.liquid`). Añadir copy amigable:

  Si es Liquid, añadir:
  ```liquid
  <section style="text-align:center; padding: 6rem 2rem;">
    <div style="font-size:4rem; margin-bottom:1rem;">🍷</div>
    <h1 style="color: #7B2D42; font-family: 'Nunito', sans-serif;">Esta página no existe</h1>
    <p style="color: #666; margin: 1rem 0 2rem;">Como los vinos buenos, algunas cosas no se pueden encontrar a la primera.</p>
    <a href="/" class="btn-primario">Volver al inicio</a>
  </section>
  ```

- [ ] **Step 3: Configurar moneda y país**

  Shopify Admin → Settings → General:
  - Store currency: EUR (€)
  - Country: Spain

- [ ] **Step 4: Configurar métodos de pago**

  Shopify Admin → Settings → Payments:
  - Activar Shopify Payments (tarjeta de crédito)
  - Activar PayPal (opcional pero recomendado)
  - Activar Bizum si está disponible en tu plan

- [ ] **Step 5: Configurar envíos**

  Shopify Admin → Settings → Shipping and delivery:
  - Zona "España": tarifa estándar 4,95 € / gratis desde 40 €
  - Zona "Europa": tarifa estándar 9,95 €

- [ ] **Step 6: Crear página "Sobre nosotros"**

  Shopify Admin → Online Store → Pages → Add page:
  - Título: `Sobre nosotros`
  - Handle: `sobre-nosotros`
  - Contenido: explicar la filosofía "vino sin esnobismo", quién hay detrás, por qué nació el proyecto

- [ ] **Step 7: Crear página "Preguntas frecuentes"**

  Shopify Admin → Online Store → Pages → Add page:
  - Título: `Preguntas frecuentes`
  - Handle: `faq`
  - Responder: ¿Cuántas personas necesito?, ¿Cómo se hace la cata?, ¿Qué pasa si no sé nada de vino?, ¿Puedo regalar un kit?, ¿Cuánto tarda el envío?

- [ ] **Step 8: Verificación final con theme check**

  ```bash
  shopify theme check
  ```
  Esperado: 0 errores. Si hay warnings, evaluar uno a uno.

- [ ] **Step 9: Publicar tema en la tienda**

  ```bash
  shopify theme push --live
  ```
  O desde el admin: Online Store → Themes → Actions → Publish.

- [ ] **Step 10: Commit final**

  ```bash
  git add .
  git commit -m "feat: configuración final — SEO, 404, páginas de soporte, tienda lista"
  ```

---

## Resumen de archivos creados/modificados

| Archivo | Tipo | Tarea |
|---------|------|-------|
| `layout/theme.liquid` | Modify | 2, 10 |
| `assets/base.css` | Modify | 2, 3, 4, 5, 7, 8, 9 |
| `sections/hero-principal.liquid` | Create | 4 |
| `sections/como-funciona.liquid` | Create | 4 |
| `sections/kits-destacados.liquid` | Create | 5 |
| `sections/el-juego.liquid` | Create | 5 |
| `sections/para-quien.liquid` | Create | 5 |
| `sections/testimonios.liquid` | Create | 5 |
| `sections/catalogo-filtros.liquid` | Create | 7 |
| `sections/producto-detalle.liquid` | Create | 8 |
| `sections/qr-contenido.liquid` | Create | 9 |
| `snippets/tarjeta-producto.liquid` | Create | 5 |
| `templates/index.json` | Modify | 4, 5 |
| `templates/collection.json` | Modify | 7 |
| `templates/product.json` | Modify | 8 |
| `templates/page.qr-contenido.json` | Create | 9 |
