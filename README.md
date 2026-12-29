# TriRoute · Simulador GPX para Triatlón

PWA *local-first* para analizar recorridos `.gpx` de ciclismo y carrera a pie, detectar puertos y cuestas automáticamente y estimar tiempos reales de competición sin servidores ni suscripciones.

## Características principales

* **Análisis de GPX ciclista:**
  * Lectura directa en el navegador (`DOMParser`) con suavizado de elevación para eliminar el ruido GPS.
  * Perfil altimétrico interactivo coloreado por porcentaje de pendiente (`<4%`, `4–6%`, `6–8%`, `>8%`).
  * Detección automática de puertos y repechos con distancia, desnivel ($D+$), pendiente media, rampa máxima, tiempo estimado y cadencia mínima según tu desarrollo.
  * Simulación física basada en peso total (ciclista + bici), potencia media objetivo ($W$ y $W/\text{kg}$), postura aerodinámica ($C_d A$) y viento aparente.
* **Análisis de GPX de carrera a pie (GAP):**
  * Cálculo de ritmo ajustado a pendiente (*Grade Adjusted Pace*) mediante modelo metabólico de coste energético en subida y bajada.
  * Factor de penalización por fatiga post-bici (T2), detección de cuestas y tabla de parciales kilómetro a kilómetro.
* **Resumen de competición y avituallamiento:**
  * Cálculo combinado de **Sector Bici + T2 + Carrera a pie**, gasto energético ($\text{kJ}$) y marcas visuales sobre el perfil con los minutos/kilómetros recomendados para tomas de gel o bidón.
* **Rutas de ejemplo y respaldo local:**
  * Botones de **Ruta ejemplo** en bici y carrera para probar simulaciones al instante.
  * Almacenamiento local en `localStorage` (`triroute_state_v1`) con exportación e importación en formato JSON.
* **Soporte offline:** Service Worker (`sw.js`) con estrategia *network-first*.

## Estructura del repositorio

* `index.html` — Aplicación completa (interfaz oscura tipo ciclocomputador, motor de cálculo físico/GAP, gráficas SVG y persistencia).
* `sw.js` — Service Worker (`triroute-v1-clean`) para funcionamiento sin conexión.
* `README.md` — Documentación del proyecto.

## Despliegue en GitHub Pages

1. Sube `index.html`, `sw.js` y `README.md` a la rama `main` del repositorio `triroute`.
2. Ve a **Settings → Pages**.
3. En **Source**, selecciona **Deploy from a branch**, elige `main` y `/ (root)`, y pulsa **Save**.
4. Abre `https://TU_USUARIO.github.io/triroute/` y añádela a la pantalla de inicio de tu móvil.

## Uso y copias de seguridad

* Exporta tus archivos `.gpx` desde Garmin Connect, Strava o Wikiloc y cárgalos desde **📂 Subir .GPX** en las pestañas **GPX Bici** y **GPX Carrera**.
* Guarda tus simulaciones de prueba en la pestaña **Rutas** y usa **Exportar JSON** para conservar respaldo entre dispositivos.
