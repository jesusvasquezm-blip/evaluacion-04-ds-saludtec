# DS-SaludTec — Sistema de Diseño y Documentación (Evaluación 04)

[![Figma](https://img.shields.io/badge/Figma-DS--Vasquez--Eval03-F24E1E?logo=figma&logoColor=white)](https://www.figma.com/design/zdHEniVNJ563OQci1XyfIw/DS-Vasquez-Eval03?node-id=1-3&t=PChFGX4jmnXwKU3B-1)
[![WCAG](https://img.shields.io/badge/Accesibilidad-WCAG%202.2%20AA-2E7D32)](https://webaim.org/resources/contrastchecker/)
[![Tokens](https://img.shields.io/badge/Tokens-DTCG%202025.10-1565C0)](./tokens/tokens.json)
[![Estado](https://img.shields.io/badge/Estado-En%20Revisi%C3%B3n-0D47A1)](#)

Sistema de diseño **DS-SaludTec** construido para unificar la interfaz de reserva de citas médicas de SaludTec bajo criterios de accesibilidad **WCAG 2.2 AA**, jerarquía de design tokens con alias (especificación **DTCG 2025.10**), escala modular tipográfica, variables de espaciado/radio y componentes reutilizables en Figma.

## Tabla de contenidos
- [Enlaces del proyecto](#enlaces-del-proyecto)
- [Jerarquía del sistema (Mermaid)](#jerarquía-del-sistema-mermaid)
- [Especificación DTCG 2025.10 y tokens](#especificación-dtcg-202510-y-tokens)
- [Evidencias clave del sistema](#evidencias-clave-del-sistema)
- [Bitácora de uso de IA](#bitácora-de-uso-de-ia)
- [Checklist de verificación (8 criterios)](#checklist-de-verificación-8-criterios)
- [Conclusión](#conclusión)

## Enlaces del proyecto
- **Archivo en Figma (`can view`):** [DS-Vasquez-Eval03](https://www.figma.com/design/zdHEniVNJ563OQci1XyfIw/DS-Vasquez-Eval03?node-id=1-3&t=PChFGX4jmnXwKU3B-1)
- **Repositorio en GitHub:** [evaluacion-04-ds-saludtec](https://github.com/jesusvasquezm-blip/evaluacion-04-ds-saludtec)
- **Archivo de tokens:** [tokens/tokens.json](./tokens/tokens.json)

## Jerarquía del sistema (Mermaid)

```mermaid
flowchart LR
    P["Primitives<br/>(Colores base, Escala, Espacios, Radios)"] --> T["Tokens semánticos<br/>(color/bg/primary, color/text/muted,<br/>color/border/focus, color/feedback/error)"]
    T --> BTN["Button<br/>(12 variantes · Auto Layout)"]
    T --> INP["Input<br/>(5 estados · Error accesible)"]
    T --> CRD["Card<br/>(Vertical / Horizontal)"]
    CRD --> BTN
    BTN --> SCR["Pantalla Reservar cita<br/>(390 × 844)"]
    INP --> SCR
    CRD --> SCR
