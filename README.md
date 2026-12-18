# Aguaruta

Prototipo funcional de una aplicación web para gestionar el abastecimiento de agua potable con camiones cisterna, bajo un modelo de pedido con pago adelantado.

- **Poblador:** solicita litros de agua y, opcionalmente, limpieza del cilindro; marca su vivienda en el mapa de cobertura, paga por adelantado y consulta si su pedido fue aceptado y cuándo llega.
- **Distribuidor:** configura tarifas, valida pedidos, programa entregas, ordena la ruta por cercanía y descarga reportes en PDF.

Es un solo archivo estático (`index.html`), sin build. Los datos se guardan en el navegador (localStorage).

## Publicar

- **GitHub Pages:** Settings, Pages, Deploy from a branch, rama `main`, carpeta `/ (root)`.
- **Vercel:** Add New Project, importar este repositorio, Framework Preset `Other`, Deploy.
