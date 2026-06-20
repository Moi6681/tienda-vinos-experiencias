# Diseño: Tienda de Experiencias de Cata de Vino
**Fecha:** 2026-06-20
**Estado:** Aprobado

---

## 1. Concepto del producto

Una tienda online que vende **kits físicos de cata de vino** pensados para disfrutar en grupo. Cada kit combina:
- Vinos seleccionados + materiales de juego (tarjetas de cata, fichas de retos, sistema de puntuación)
- Una experiencia que mezcla **cata guiada** con **juego competitivo por niveles**
- Acceso a **contenido digital complementario** mediante QR incluido en el kit (vídeos, fichas de cada vino, reglas ampliadas)

El kit funciona de forma completamente autónoma, sin necesidad de dispositivos. El digital es un bonus, no una dependencia.

---

## 2. Público objetivo

- **Grupo de amigos** que buscan un plan diferente y divertido para una noche
- **Aficionados al vino** que quieren aprender sin que les resulte aburrido o intimidante

---

## 3. Modelo de negocio

- **Producto:** Kit físico (vinos + materiales). Todo incluido, listo para abrir y jugar.
- **Precio:** Gama accesible, ~15–30 €. Pensado como regalo o plan de noche.
- **Catálogo con doble eje:**
  - **Nivel:** Principiante / Intermedio / Experto
  - **Temática:** Por región vinícola / Por variedad de uva / Por maridaje con comida
- **Tamaño de grupo:** Flexible. El mismo kit funciona para cualquier número de personas.
- **Plataforma e-commerce:** Shopify (gestión de inventario, pagos, envíos y escalabilidad).

---

## 4. Identidad visual y marca

La marca parte desde cero. Tono **divertido y desenfadado** — sin elitismo vinícola, accesible para quien no sabe nada de vino.

### Paleta de color
| Rol | Color | Hex |
|-----|-------|-----|
| Principal | Borgoña profundo | `#7B2D42` |
| Fondo | Crema cálida | `#F5EFE0` |
| Acento / CTA | Verde oliva vibrante | `#8FB339` |
| Texto | Carbón | `#2C2C2C` |

### Tipografía
- **Títulos:** Sans-serif redondeada con personalidad (Nunito o Raleway)
- **Cuerpo:** Limpia y legible (Inter)

### Estilo visual
- Ilustraciones o iconos propios, no fotos de stock genéricas
- Mucho espacio en blanco
- Lenguaje en segunda persona, cercano, no tiene miedo de ser gracioso
- Tarjetas de producto con buen peso visual

---

## 5. Arquitectura de páginas

### Páginas públicas de la tienda
| Página | Propósito |
|--------|-----------|
| **Home** | Presentar el concepto, generar deseo, llevar al catálogo |
| **Catálogo** | Todos los kits, filtrables por nivel y temática |
| **Página de producto** | Detalle de cada kit: vinos, mecánica de juego, niveles, QR |
| **Sobre nosotros** | Historia de la marca, filosofía "vino sin snobismo" |
| **Carrito y checkout** | Proceso de compra (gestionado por Shopify) |
| **FAQ / Contacto / Envíos** | Soporte y confianza |

### Páginas de contenido digital (QR)
Accesibles exclusivamente desde el QR incluido en cada kit. No aparecen en el menú ni en el catálogo. Dan sensación de contenido exclusivo.

---

## 6. Diseño de la Home

Estructura de arriba a abajo:

1. **Hero** — Titular potente (ej. *"Cata vinos. Ríete. Aprende. Repite."*), subtítulo en una frase, CTA principal (*"Ver kits"*), imagen/ilustración del kit abierto mostrando su contenido.
2. **Cómo funciona** — 3 pasos visuales: *Elige tu kit → Reúne a tus amigos → Abre y juega.*
3. **Kits destacados** — 3-4 tarjetas de los kits más representativos. Botón para ver el catálogo completo.
4. **El juego en acción** — Explicación breve de la mecánica: cata guiada + retos + niveles. Iconos o infografía simple.
5. **Para quién es** — Dos bloques con copy diferenciado: *"Para una noche con amigos"* y *"Para el que quiere aprender de verdad"*.
6. **Confianza** — Testimonios de clientes, número de kits enviados o frase de impacto.
7. **Footer** — Navegación, redes sociales, newsletter, políticas.

---

## 7. Diseño del catálogo

- Cuadrícula de tarjetas de producto
- Filtros por **Nivel** (Principiante / Intermedio / Experto) y **Temática** (Región / Uva / Maridaje)
- Cada tarjeta muestra: nombre del kit, badge de nivel, temática, precio, botón de compra rápida

---

## 8. Diseño de la página de producto

Estructura de cada kit:
1. Fotos del kit (packaging + contenido abierto + tarjetas de juego)
2. Titular y descripción de la experiencia
3. **¿Qué incluye?** — Lista clara: X botellas, tarjetas de cata, fichas de retos, materiales
4. **Cómo se juega** — Mecánica y niveles explicados brevemente
5. **Los vinos** — Ficha accesible de cada vino (origen, uva, notas de cata sin tecnicismos)
6. **Contenido digital** — Mención del QR y adelanto de lo que encontrarán
7. **Botón "Añadir al carrito"** — Visible y fijo en versión móvil

---

## 9. Diseño de páginas QR (contenido digital)

Una página por kit, accesible solo desde el QR del kit físico. Pensada para usarse durante la cata.

Estructura:
1. **Bienvenida** — Título del kit + intro de tono divertido
2. **Los vinos** — Ficha por cada vino: vídeo corto o foto, bodega y origen, historia contada de forma amena, notas de cata sin tecnicismos
3. **Reglas ampliadas** — Versión completa de los retos y sistema de puntuación por niveles
4. **Extras** — Curiosidades, maridajes sugeridos, música recomendada para la noche

---

## 10. Decisiones técnicas

| Decisión | Elección | Motivo |
|----------|----------|--------|
| Plataforma e-commerce | Shopify | Gestión integrada de pagos, inventario y envíos. Escala con el catálogo. |
| Tema | Personalizado sobre tema base Shopify | Control visual completo manteniendo la infraestructura de Shopify |
| Contenido digital (QR) | Páginas dentro de la web | Sin app externa, sin fricción, mantenimiento sencillo |
| Tipografía | Nunito/Raleway + Inter | Disponibles en Google Fonts, sin coste, gran legibilidad |

---

## 11. Lo que queda por definir (fuera del alcance de este spec)

- Nombre de la marca y dominio
- Logo e iconografía
- Fotografía de producto y estilo fotográfico
- Redacción de copies finales
- Selección concreta de vinos para los primeros kits
- Estrategia de envíos y logística
