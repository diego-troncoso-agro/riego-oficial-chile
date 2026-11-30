# Riego Oficial Chile — v2 (GitHub Pages)

Página estática, autocontenida, sin backend ni dependencias externas.
Archivo principal: `index.html` (45 KB, móvil primero, en español).

## Publicarla en GitHub Pages

1. Crear un repositorio en GitHub (por ejemplo `riego-oficial-chile`).
2. Subir esta carpeta `v2/` (al menos `index.html`) a la rama `main`.
3. En el repositorio: **Settings → Pages → Build and deployment → Deploy from a branch → rama `main`, carpeta `/ (root)`** (o `/docs` si se sube ahí).
4. La app queda en `https://<usuario>.github.io/<repositorio>/`.

Los datos de campo se guardan solo en el navegador de cada usuario
(`localStorage`); nada se envía a ningún servidor.

## Qué incluye

1. **Demanda hídrica** — ETC = ETo × Kc, DBC = ETC ÷ eficiencia,
   superficie máxima = DHP × 8,64 ÷ DBC. Kc y ETo editables por cultivo;
   el selector carga solo ejemplos de los ejercicios, siempre editables.
2. **Suelo** — tabla Da/CC/PMP por textura (CLASE_1 p. 15), LN y FR.
   Ps, Pd y Cr no están definidos en las láminas: se piden como datos
   editables y se explica. AFA: sin dato verificado, dato de campo.
3. **Frecuencia y tiempo** — pp equipo, TRD, nº de sectores,
   superficie/sector y caudal/sector. Ejemplos Equipo Rocket y DMSR 1.5.
4. **Pérdidas de carga y cabezal** — tabla limpio/sucio, Hazen-Williams
   (C = 150 PVC), Christiansen, presión de cabezal y ADT. Ejemplo
   trabajado 31,5 m.c.a. / ADT 34,5 m.c.a.
5. **Selección de bombas** — filtro por rango de placa Pedrollo
   (CP 160A, CP 210B, F 50/160B, F 50/250A, F 32/250B, F 65/160A),
   potencia y NPSH con margen elegible (0,5 / 0,6 / 1,0 m).
   Las curvas son lectura visual aproximada: verificar en fichas
   oficiales Koslan antes de comprar.
6. **Datos de campo** — guardar por cultivo/parcela en el navegador
   y exportar a JSON.

Fuente: `../inventario-contenido.md` (16 archivos del ramo DSR0010,
Duoc UC, 30 nov 2026). Corrección de Diego: los datos de tomate y
frutales son parámetros por cultivo, nunca valores generales; los
datos reales entran desde el campo.
