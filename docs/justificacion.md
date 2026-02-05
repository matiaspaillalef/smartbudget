# SmartBudget — Justificación Técnica

## Metodología CSS
Se utilizó BEM (Block Element Modifier) para estructurar las clases de manera
escalable, legible y compatible con frameworks modernos como Bootstrap 5.

## Uso de SASS
Se implementó SASS bajo el patrón 7–1, separando responsabilidades entre
abstracts, base, layout, components, pages y themes. Se utilizaron variables,
mixins y anidamiento moderado.

## Layout y Responsividad
Se utilizó Flexbox y el sistema de grillas de Bootstrap 5 para garantizar una
correcta visualización en dispositivos móviles, tablets y desktop.

## Bootstrap
Bootstrap 5.3 fue integrado mediante CDN, usando:
- Navbar responsive
- Cards
- Modal
- Botones
- Sistema de grillas

Se evitó sobreescribir estilos base innecesarios.

## Organización
El proyecto mantiene separación clara entre HTML, SASS y CSS compilado,
siguiendo buenas prácticas de mantenibilidad, escalabilidad y legibilidad.
