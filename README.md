# Consulta de microempresas por RUC

Página estática que indica si un RUC figura en el «Listado de microempresas que son fiscalizadas por los gobiernos regionales durante el año fiscal 2027» (periodo julio 2025 a junio 2026, 425 203 registros).

Página independiente, no oficial. No consulta el padrón de la SUNAT.

- `index.html`: la página de búsqueda.
- `datos/`: el listado, ordenado por RUC y dividido en 64 archivos. `indice.js` indica en qué archivo buscar.

No necesita servidor ni instalación: basta con publicar estos archivos juntos, o abrir `index.html`.
