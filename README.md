### 👋 Hola, soy Loreana Mavares

Desarrolladora **Fullstack** especializada en:

- **WordPress Core & WPO (Web Performance Optimization)**
- **Bots, scraping y automatización (Python / Node.js)**
- **SEO técnico e IA aplicada a rendimiento y conversión**
- **Automatizacion y Scrapeos Desde IG Y X**

---

### 🧩 Stack principal

- **Backend:** PHP (WordPress Core), Node.js (Express), Python (Requests, aiohttp, FastAPI/Flask)
- **Frontend:** HTML5, CSS3, JavaScript, UIs dark mode optimizadas para UX y rendimiento
- **WordPress:** Desarrollo de plugins core, temas a medida, hooks avanzados, optimización de assets
- **Bots & Automatización:** Telegram, scraping (BeautifulSoup, Selenium/Playwright), automatización para redes sociales (X / Instagram)
- **Dev & Data:** SQLite, pandas, logging profesional, Rich (CLI), Puppeteer
- **IA:** Integración con **OpenRouter**  para diagnósticos y sugerencias técnicas

---

### 🚀 Proyectos destacados

#### 🔹 OptiImg Pro – Optimización automática de imágenes para WordPress  
`WordPress · PHP · GD/Imagick · AJAX`  
Repositorio: [`WebCoredev/compresor-imagen`](https://github.com/WebCoredev/compresor-imagen)

- Plugin para **compresión de imágenes** y conversión automática a **WebP**.
- Optimización en **subida** y en **lote**, con barra de progreso en tiempo real.
- Arquitectura modular (`includes`, `admin`, `assets`) y UI en **dark mode** (carbón + neón) estilo plugin premium.

---

#### 🔹 TurboAssets Core – WPO para CSS y JS en WordPress  
`WordPress · WPO · CSS/JS · Caché`  
Repositorio: [`WebCoredev/turboassets-core`](https://github.com/WebCoredev/turboassets-core)

- Plugin de **optimización de activos** que acelera la carga sin romper dependencias:
  - Mover CSS al footer, **preload** de estilos críticos.
  - Minificación de CSS con **regex en PHP** y caché propia.
  - `defer`/`async` controlados para JS, con **jQuery excluido por defecto**.
- Enfoque **seguro** frente a plugins de caché agresivos (no combina todo ni altera el orden de carga).

---

#### 🔹 PriceGuardian Bot – Monitor de precios con alertas por Telegram  
`Python · Scraping · SQLite · Telegram Bot`  
Repositorio: [`WebCoredev/priceguardian-bot`](https://github.com/WebCoredev/priceguardian-bot)

- Bot para **monitorear precios y stock** de productos (ej: Amazon / eBay).
- Scraping con **Requests + BeautifulSoup** y **User-Agent rotativo**.
- Historial en **SQLite** y alertas cuando:
  - Baja el precio respecto al último registrado.
  - El stock pasa de **“Agotado” → “Disponible”**.
- Notificaciones en **Telegram**, tabla en consola con **Rich** y logging estructurado.

---

#### 🔹 SEO Guardian AI – Auditoría SEO técnico + IA  
`Python · aiohttp · SEO técnico · OpenRouter · Excel`  
Repositorio: [`WebCoredev/seo_guardian`](https://github.com/WebCoredev/seo_guardian)

- Rastreo completo de un sitio para:
  - Enlaces rotos (404), redirecciones (301/302).
  - **Imágenes sin ALT**, títulos duplicados o faltantes.
- Crawler asíncrono (**aiohttp + BeautifulSoup**), solo mismo dominio.
- IA con **OpenRouter** para:
  - Sugerir **ALT descriptivos** para imágenes.
  - Proponer rutas de **redirección 301** para URLs 404.
- Reporte Excel con pestañas de **Resumen**, **Enlaces Rotos** e **Imágenes sin ALT (con IA)**.

---

#### 🔹 AI Performance Guardian – Core Web Vitals + diagnóstico IA  
`Node.js · Puppeteer · Core Web Vitals · Socket.io · OpenRouter`  
Repositorio: [`WebCoredev/ai-performance-guardian`](https://github.com/WebCoredev/ai-performance-guardian)

- Analiza una URL con **Puppeteer** y extrae:
  - **LCP, CLS, FID**, número de peticiones, tamaño total y scripts bloqueantes.
- Integra IA (`arcee-ai/trinity-large-preview:free`) para:
  - Generar un **resumen de rendimiento**.
  - Proponer **3 acciones técnicas prioritarias** en JSON.
- Dashboard **dark & neon**, estilo terminal futurista:
  - Métricas con colores tipo Google (verde/ámbar/rojo) y barras de estado.
  - Bloque de “Consejo de la IA” con scroll y progreso en tiempo real vía Socket.io.

---

### 💼 Qué tipo de trabajo me gusta hacer

#### 🧱 Desarrollo Web & WordPress Core

- **Plugins a medida**  
  - CPTs, taxonomías personalizadas.
  - Lógica interna avanzada (cron, metaboxes, integraciones externas).
- **Temas optimizados para Core Web Vitals**  
  - Maquetación limpia, carga diferida de assets, lazy loading, estructura SEO-friendly.
- **Optimización y refactor de proyectos existentes**  
  - Limpieza de código, reducción de consultas pesadas, mejora del TTFB y métricas de carga.

#### 🤖 Bots, Scraping y Automatización (incluyendo X e Instagram)

- **Bots para Telegram/Discord**  
  Gestión de comunidades, automatización de tareas, integraciones con pagos (ej. USDT/Stars) o sistemas de niveles.

- **Scraping avanzado (web y redes sociales)**  
  - Extracción de datos con **BeautifulSoup, Selenium, Playwright**.  
  - **IG e X (Twitter)**: scrapers para perfiles, publicaciones, métricas básicas y monitoreo (bajo responsabilidad del cliente, sin API oficial).  
  - Entrega de datos en **JSON, CSV o bases de datos** (SQL/NoSQL).

- **Automatización de procesos y redes sociales (sin API oficial)**  
  - Scripts para tareas repetitivas y workflows internos.  
  - Automatizaciones para **X e Instagram**: autoposteado, gestión de interacciones, seguimiento de cuentas, etc., diseñadas para ser eficientes en recursos y fáciles de mantener.

- **Backend & Microservicios**  
  Arquitecturas ligeras y escalables en **Node.js (Express)** y **Python (FastAPI/Flask)** para exponer APIs internas, servicios de scraping o motores de automatización.

---

### 🔍 Filosofía de trabajo

- **Arquitectura primero:** diseño modular y orientado a objetos cuando aporta claridad.
- **Rendimiento real:** foco en Core Web Vitals, tiempos de respuesta y consumo de recursos.
- **Código que otro dev puede mantener:** legible, documentado y coherente en estilo.
- **Traducción técnica → negocio:** uso IA cuando tiene sentido para convertir métricas técnicas en lenguaje que un cliente no técnico entienda.

---

### 📬 ¿Colaboramos?

Si te interesa:

- Revisar el código de alguno de estos proyectos para una posición técnica.
- Proponer una colaboración en plugins, automatización o herramientas SEO.
- Plantear una idea de herramienta / bot / plugin que quieras llevar a producción.

Repos de portafolio:

- `OptiImg Pro` – [`WebCoredev/compresor-imagen`](https://github.com/WebCoredev/compresor-imagen)  
- `TurboAssets Core` – [`WebCoredev/turboassets-core`](https://github.com/WebCoredev/turboassets-core)  
- `PriceGuardian Bot` – [`WebCoredev/priceguardian-bot`](https://github.com/WebCoredev/priceguardian-bot)  
- `SEO Guardian AI` – [`WebCoredev/seo_guardian`](https://github.com/WebCoredev/seo_guardian)  
- `AI Performance Guardian` – [`WebCoredev/ai-performance-guardian`](https://github.com/WebCoredev/ai-performance-guardian)  