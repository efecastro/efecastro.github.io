# CLAUDE.md · Portafolio de Federico Castro (@efecastrooo)

> Contexto completo del proyecto para cualquier sesión nueva de Claude (Claude Code o chat).
> Léelo antes de tocar nada. Idioma de trabajo: **español** (Federico es colombiano, escribe informal).

---

## 1. Quién es y qué busca

- **Federico Castro** (Colombia, Medellín/Envigado). Editor de video y diseñador gráfico; también programador
  (SENA: Programación de aplicaciones y servicios para la nube, 2022–2024).
- **Objetivo del portafolio:** conseguir clientes, sobre todo **creadores de contenido de TikTok/YouTube**
  (edición de videos largos, reels, miniaturas, flyers, logos). Su economía depende de la edición.
- **Marca personal:** `@efecastrooo` (Instagram, TikTok, X). WhatsApp +57 311 678 4485.
  Correo: federicob-2004@hotmail.com.
- **Gustos de diseño:** oscuro, morado tipo clips de Premiere, rojo neón, tipografía condensada blanca;
  efectos **sutiles**, nada saturado, que se vea "nítido", profesional. Odia: que la página se vea larga
  y vacía, cifras/contadores inventados ("que putas no"), botones de "ver más", cosas que fallen en celular.

## 2. Dónde vive

- **Repositorio:** `efecastro.github.io` (cuenta GitHub `efecastro`) → publicado en **https://efecastro.github.io**
- Carpeta local (Mac): `~/Downloads/PORTAFOLIO  LA K SISABE/efecastro.github.io` (ojo: dos espacios en el nombre).
- Publica con **GitHub Desktop** (Commit → Push). GitHub Pages despliega desde `main` / root.
- La carpeta `sitio-web` (al lado) es una **copia vieja**, no se usa.
- La cuenta GitHub vieja `Castrof55` se perdió (su portafolio viejo sigue en castrof55.github.io/Portafolio).

## 3. Stack y arquitectura

Sitio **estático**, sin frameworks ni build: `index.html` + `css/styles.css` + `js/data.js` + `js/main.js`.

| Archivo | Rol |
|---|---|
| `js/data.js` | **TODO el contenido** (objeto `window.PORTFOLIO`): skills, featured, highlights, reels, clients, flyers, thumbnails, logos, brandCase, services, whatsapp. |
| `js/main.js` | Renderiza `data.js` e interacciones. Bloques numerados 0–8 (utilidades, nav, sobre mí, videos, trabajos, diseño, branding, servicios, lightbox/carruseles/reveal). |
| `css/styles.css` | Estilos. Variables en `:root` (colores, fuentes). Media queries al final (960px, 760px, 480px). |
| `index.html` | Estructura y textos fijos (hero, sobre mí, habilidades/educación, contacto). Las demás secciones son contenedores vacíos con `id` que llena `main.js`. |
| `GUIA-DEL-PROYECTO.md` | Guía para Federico (cómo agregar cosas). |
| `assets/` | `img/` (hero, about, favicon, og-cover), `video/` (mp4 + poster jpg), `flyers/`, `logos/`, `thumbs/`, `avatars/`. |

**Cache busting:** `index.html` carga `styles.css`, `data.js`, `main.js` con `?v=AAAAMMDDx`. **Súbelo en cada
cambio** (si no, navegadores mezclan versiones viejas y la página puede quedar en blanco).

**Fail-safe:** `main.js` agrega la clase `js` al `<html>`; `.js .reveal` se oculta para animar. Si hay un error
JS, un listener quita la clase `js` y todo se muestra. No quitar esto.

## 4. Orden de la página (acordado con Federico — no cambiar sin preguntar)

1. **Portada:** "FEDERICO" relleno / "CASTRO" contorno, kicker "Portafolio" + timecode estilo Premiere,
   cabezal azul animado, destello sutil en el nombre. Fondo: `hero.webp` (su diseño de Premiere recortado).
2. **Sobre mí** (`#sobre-mi`): bio + foto en Vespa (`about.webp`). Sin cifras.
3. **Trabajos** (`#trabajos`):
   - **Video destacado:** "Adivina la streamer 2" (fondo blanco, Andresitow/Andresosky, yt `fNx1N6XFDZk`). `views` vacío.
   - **Destacados** (`highlights`, fila de 3, todos mp4 propios): Color grading (Andresitow, antes/después),
     Motion design (intro c.kickssVlog con máscara del arcángel), Intro de vlog (LaJotadera, La Boca).
     Los videos completos de LaJotadera van SOLO en su fila de cliente.
   - **Reels y TikToks** (`reels`): Make up 21 años y FEM (Karen Giraldo), Buen Punto (producción + grabación + edición).
   - **Clientes** (`clients`, filas desplegables, **todas cerradas al cargar**), en este orden:
     Andresitow (6) · El Muñetones (7, incluye serie completa Squid Games Colombia con patrocinio Honda Motos)
     · Ñero Entertainment (4) · c.kickssVlog (6) · Pelicanger (1) · say_guz (3) · LaJotadera (3) · Karen Giraldo (2 reels).
     Cada cliente tiene `avatar` en `assets/avatars/`. Karen usa la miniatura de su reel (él lo pidió así).
4. **Diseño** (`#diseno`): carrusel de flyers (Halloween animado con sonido; Simulacro y San Valentín con
   antes/después; Diciembre, Día de la Mujer, Special Birthday) + **Miniaturas** (fila pensada para 3:
   pila apilada de Squid Games con las 5 que se despliega al tocar + GTA San Andreas; Federico va a mandar una 3ª).
5. **Logos & branding** (`#branding`): tarjetas cuadradas por marca con variaciones al tocar (Adonay,
   Brasa Negra, MD Lash Studio, Mandipalmas) + caso de estudio "Los Perritos del Piti" (carrusel del manual).
6. **Apps y automatizaciones** (`#apps`, en el menú "Apps"): tarjetas COMPACTAS (celular con demo en loop
   sin sonido + nombre + 1 frase + 4 funciones + tecnologías). Hoy: **Mis cuentas** (finanzas + cuentas de cobro
   automáticas; PWA · Supabase · Cloudflare). Pendiente: **Ritmo** (rutina diaria + calorías).
   Federico pidió que sea corta: "solo lo importante y lo llamativo". Solo datos de ejemplo, NUNCA reales
   (el PDF de ejemplo de cuenta de cobro NO se publicó porque tenía C.C. y cuenta con pinta real).
7. **Habilidades** (`#habilidades`): skills con estrellas (Premiere 5, AE 3, CapCut 5, Ps 4, Ai 3, Lr 5;
   Python 4, C# 5, Java 2, HTML/CSS 4, SQL/MySQL 4, Nube 3), educación, idiomas, "Además".
8. **Servicios** (`#servicios`): 5 tarjetas (Reels, YouTube, Miniaturas, Flyers y logos, Apps web) con
   "Cotizar" → WhatsApp con mensaje prellenado. La grilla es auto-fit (se acomoda sola si se agregan más).
9. **Contacto:** correo, botón WhatsApp, iconos Instagram / TikTok / X. Botón flotante de WhatsApp
   (aparece tras la portada, se oculta en contacto).

## 5. Comportamientos importantes (y por qué)

- **YouTube:** la vista previa al pasar el cursor con la API de YouTube **se eliminó** porque los anuncios la
  trababan (sin botón "Omitir"). Ahora: clic → iframe normal de YouTube con controles/sonido (anuncios
  omitibles). Uno abierto a la vez. En celular se muestra el iframe directo. Campo opcional `preview`
  (clip mp4 propio) para vista previa sin anuncios.
- **Videos propios:** hover = reproduce (celular: tocar), botón sonido + barrita de volumen (se guarda en
  localStorage), barra de tiempo para adelantar/retroceder. Requiere servidor con Range (GitHub Pages / Live Server OK).
- **Antes/después:** PC = la línea sigue al mouse; **celular = sin arrastre** (chocaba con deslizar el
  carrusel); botones Antes/Después o tocar la imagen.
- **Siempre abre en la portada:** `history.scrollRestoration = "manual"`, se limpia `#hash`, y los enlaces
  del menú hacen scroll sin agregar `#` a la URL (Federico se quejaba de que abría en Flyers).
- **Doble toque en celular:** los efectos `:hover` van dentro de `@media (hover: hover)`.
- **Videos:** se comprimen a 720–1280 px, H.264, CRF 21–24, `+faststart`; GitHub no acepta >100 MB por archivo.
  Repo pesa ~55 MB.

## 6. Historial de errores (aprende de ellos)

- Editar CSS con reemplazos de texto por rangos **borró sin querer** los estilos de Servicios y del botón
  flotante de WhatsApp (salió un icono gigante). → Revisa `git diff` antes de entregar; nunca borres por rangos
  sin verificar qué hay dentro.
- PC en blanco: caché del navegador mezcló `data.js` viejo con HTML nuevo. → cache busting + fail-safe.
- La Ñ de títulos grandes (Anton) se montaba: `.h2 { line-height: 1.1 }`.

## 7. Pendientes e ideas (priorizadas)

1. **Showreel 30–60 s** en la portada (lo que más pesa para un cliente). Federico debe exportarlo.
2. **Caso de estudio Squid Games Colombia** (serie de 5 episodios + 5 miniaturas + patrocinio Honda Motos + vistas).
3. **Pruebas sociales:** vistas (featured `views`), testimonios cortos de El Muñe / Andresitow, "Han confiado en mí".
4. **Tercera miniatura** para completar el trío (Federico la enviará).
5. **Clips `preview`** sin anuncios para los mejores videos de YouTube (sacados de sus archivos originales).
6. Si hace una intro mejor, reemplazar `assets/video/intro-lajotadera.mp4` en `highlights`.
7. Correo profesional (ej. Gmail con la marca) en vez de hotmail; dominio propio (`efecastro.com`).
8. Analítica simple (GoatCounter/Plausible) para saber visitas.
9. Pelicanger tiene 1 solo video → agregar 2–3 o bajarlo de orden.

## 8. Reglas para trabajar con Federico

- Responder en español, directo, sin tecnicismos innecesarios; decir qué cambió y cómo publicarlo
  (GitHub Desktop: Commit → Push; si algo se ve raro: Cmd + Shift + R).
- No inventar datos (vistas, cifras, clientes). Preguntar si algo es ambiguo (ej. a qué cliente pertenece un video).
- Antes de editar, revisar si él cambió archivos (git status / git log) para no pisar su trabajo.
- Probar en PC y celular (Playwright) antes de entregar.
