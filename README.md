# Evaluación 04 — Sistema de Diseño Clínico (`DS-SaludTec`)

* **Figma (`DS-Vasquez-Eval03`):** https://www.figma.com/design/zdHEniVNJ563OQci1XyfIw/DS-Vasquez-Eval03?node-id=1-3&t=PChFGX4jmnXwKU3B-1

## Tabla de contenidos
1. [Diagrama del sistema](#diagrama-del-sistema)
2. [Archivos del proyecto](#archivos-del-proyecto)
3. [Bitácora de trabajo](#bitácora-de-trabajo)
4. [Conclusión](#conclusión)

## Diagrama del sistema

~~~mermaid
flowchart TD
    A["Fundamentos y Tokens (DS-SaludTec)"] --> B["Button"]
    A --> C["Input"]
    A --> D["Card"]
    B --> E["Validación WCAG 2.2 AA"]
    C --> E
    D --> E
~~~

## Archivos del proyecto
* [Pregunta 1](pregunta-1.md)
* [Pregunta 2](pregunta_2.md)
* [Pregunta 3](pregunta_3.md)
* [Pregunta 4](pregunta_04.md)

## Bitácora de trabajo
| Etapa | Actividad | Ajuste / Nota |
| :--- | :--- | :--- |
| Figma | Estructura de `Fundamentos` y `Pantalla de prueba` (`#1565C0`, `#C62828`, `#8C8C8C`, `#616161`) | Adaptado al plan gratuito de Figma |
| Componentes | Revisión de `Button`, `Input` y `Card` con `WCAG 2.2 AA` | `Auto Layout`, foco `2 px`, selección y variantes |
| GitHub | Subida de archivos `.md` y capturas del proyecto | Verificación final de entrega |

## Conclusión
El sistema **DS-SaludTec** queda documentado y enlazado con su prototipo en Figma bajo criterios de accesibilidad `WCAG 2.2 AA`.
