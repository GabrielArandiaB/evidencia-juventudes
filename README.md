# Plataforma de evidencia sobre juventudes (prototipo)

Página estática que muestra estudios sobre la juventud en Bolivia, clasificados con los temas del Observatorio de la Juventud.

- `index.html`: la página. Lee los datos de `evidencia.json`.
- `evidencia.json`: los estudios y los indicadores complementarios. Cada estudio tiene su estado: `publicado` aparece en la página; `revision` aparece en la cola de revisión. La lista `complementarios` guarda los indicadores que salen de estudios y no existen en el observatorio (códigos E01, E02…), cada valor con el estudio de donde sale.
- `construir_datos.py`: script que arma `evidencia.json`. Calcula el número de indicadores por tema a partir de una copia local del observatorio.

Para publicarla en GitHub Pages, sube estos archivos a un repositorio y activa Pages en la rama principal. Si abres `index.html` directo desde la computadora, los datos no cargan; hay que servirla desde un servidor web (por ejemplo `python3 -m http.server`).

El rastreo automático todavía no está implementado.

## Logo animado

La carpeta `assets/` tiene el logo de la Dirección separado en capas vectoriales SVG (arcos, cabezas, guiones y textos) para la animación de la portada, más `logo-oscuro.svg` para la barra de navegación y el pie. La animación está hecha con CSS dentro de `index.html`; quien tenga activada la opción de reducir el movimiento ve el logo fijo.
