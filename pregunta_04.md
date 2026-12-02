# Pregunta 4 — Validación, Pruebas de Adaptabilidad y Cierre del Sistema de Diseño (`DS-SaludTec`)

## 1. Validación de Componentes y Tokens (`Button`, `Input`, `Card` y `Fundamentos`)
En **DS-SaludTec** se valida la coherencia entre primitivos, tokens semánticos, escala tipográfica (`1.25`), espaciados modulares (`space/4` a `space/48`), radios (`4 / 8 / 16 px`) y elevación (`Elevation/1`), garantizando cumplimiento de accesibilidad **`WCAG 2.2 AA`**:

* **Tokens semánticos auditados:** `color/bg/primary` (`#1565C0`), `color/feedback/error` (`#C62828`), `color/border/default` (`#8C8C8C`) y `color/text/muted` (`#616161`).
* **Cobertura del sistema:** `Fundamentos` (9 tokens + escala 1.25), `Button` (12 variantes), `Input` (5 estados) y `Card` (2 layouts: vertical y horizontal con `Button` anidado).

![Validación y Cierre del Sistema de Diseño](img/Captura%20de%20pantalla%202026-12-01%20204748.png)

## 2. Pruebas de Adaptabilidad y Estados (`Auto Layout`, `Focus` y Selección)
* **Crecimiento sin recortes:** el botón `Confirmar reserva` adapta ancho y espaciados (`space/12` y `space/24`) conservando su altura mínima (`44 px`) sin desbordamientos.
* **Foco visible:** el anillo de enfoque de `2 px` en `#1565C0` (`María Elena Torres`) mantiene contraste claro y visibilidad en navegación por teclado (`WCAG 2.4.7`).
* **Selección activa:** la tarjeta seleccionada (`Dra. Rojas - Cardiología`) comunica su estado con borde e indicador activo sin perder jerarquía ni legibilidad.

## 3. Checklist de Calidad y Cierre
* **Ausencia de colores sin token:** rellenos, textos y bordes vinculados a tokens semánticos verificados (`WCAG 2.2 AA`).
* **Criterio `Variante` vs. `Boolean`:** uso de propiedad `Boolean` para visibilidad/encendido (`Show icon`) y `Variante` para estados y estructuras (`Default`, `Focus`, `Error`, `Disabled`, `Selected` y layouts).
* **Integridad de instancias:** instancias vinculadas a sus componentes maestros (`Button`, `Input`, `Card`) sin `Detach instance` injustificado para preservar actualizaciones y consistencia.

## 4. Verificación de pasos y atajos de IA (contra `help.figma.com`)
| Paso / Atajo sugerido por IA | Comportamiento real en Figma / `help.figma.com` | Ajuste realizado |
| :--- | :--- | :--- |
| Crear páginas nuevas en Figma para separar cada validación y pegar directo desde el portapapeles | En el plan gratuito de Figma hay límite de páginas y el pegado directo puede salir vacío si el contenido es pesado | Se colocó la validación en `Pantalla de prueba`, se importó la captura en `img/` y se verificó en el lienzo |