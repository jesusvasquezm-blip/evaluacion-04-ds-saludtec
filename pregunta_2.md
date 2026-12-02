# Pregunta 2: Tipografía, espaciado y componente Button

## 1. Cálculo de escala modular (base 16 px, razón 1.25)

Fórmula aplicada: $\text{tamaño} = 16 \times 1.25^n$ para $n = 1, 2, 3, 4$:

* $n = 1$: $16 \times 1.25^1 = 20\text{ px}$
* $n = 2$: $16 \times 1.25^2 = 25\text{ px} \rightarrow$ se redondea a **24 px** (múltiplo de 4)
* $n = 3$: $16 \times 1.25^3 = 31.25\text{ px} \rightarrow$ se redondea a **32 px** (múltiplo de 4)
* $n = 4$: $16 \times 1.25^4 = 39.0625\text{ px} \rightarrow$ se redondea a **40 px** (múltiplo de 4)[cite: 9]

**Por qué se redondea a 20, 24, 32 y 40 px y el interlineado a múltiplos de 4 px:**
Redondear a enteros y múltiplos de 4 px evita valores decimales/subpíxeles en la renderización, mantiene alineación con una grilla base de 4 px y logra un ritmo vertical predecible entre textos, paddings y márgenes[cite: 9].

### Mapeo de los 8 tamaños del inventario (Pregunta 1)

| Tamaño actual del prototipo | Estilo asignado | Justificación |
| :--- | :--- | :--- |
| 13 px | `Caption` (12 px) o `Body/Small` (14 px) | Se unifica a un tamaño estándar de la escala para eliminar medidas impares sueltas |
| 14 px | `Body/Small` (14 px) | Se conserva para textos secundarios o de apoyo con interlineado múltiplo de 4 px |
| 15 px | `Body/Base` (16 px) o `Label/Button` (16 px / 14 px) | Se ajusta a la base de la escala para evitar discrepancias de 1 px entre pantallas |
| 17 px | `Body/Base` (16 px) o `Heading/H4` (18 px) | Se normaliza a un escalón definido del sistema con ritmo de 4 px |
| 18 px | `Heading/H4` / subtítulo | Se mantiene en un valor par alineado al sistema tipográfico |
| 22 px | `Heading/H3` (20 px) o `Heading/H2` (24 px) | Se ajusta a 20 px ($n=1$) o 24 px ($n=2$) para respetar la progresión modular |
| 26 px | `Heading/H2` (24 px) o `Heading/H1` (32 px) | Se alinea a un escalón de cabecera definido en el sistema |
| 30 px | `Heading/H1` (32 px) | Se redondea a 32 px ($n=3$) como encabezado principal del sistema[cite: 9] |

---

## 2. Text styles, colecciones Spacing y Radius, y Elevation/1

* **8 Text styles:** `Heading/Display` hasta `Caption` (con specimen tipográfico documentado en la página `Fundamentos`)
* **Colección Spacing:** variables desde `space/4` hasta `space/48` (con escala visual en `Fundamentos`)
* **Colección Radius:** `radius/sm`, `radius/md` y `radius/lg`
* **Effect style:** `Elevation/1`[cite: 9]

![Fundamentos — DS-SaludTec](img/figma-fundamentos-p2.png)

---

## 3. Diagnóstico del botón heredado (`"btn azul copia 3"`)

| Problema | Consecuencia para el usuario o el equipo | Corrección en el sistema |
| :--- | :--- | :--- |
| Tamaño fijo (`W 120 Fixed`, `H 32 Fixed`) | El texto largo se corta o desborda al cambiar la etiqueta; altura menor a 44 px | Usar auto layout (`Shift + A`) con `Hug contents` y alto de 44 px (cumple WCAG 2.5.8 $\ge 24 \times 24\text{ px}$) |
| Sin auto layout y posición manual (`X 22 · Y 8`) | Alineación frágil y trabajo manual al cambiar el contenido o el idioma | Configurar auto layout con padding `space/12` / `space/24` y `gap` `space/8` |
| Color sin token (`Fill: #2B7BD6`, texto `#FFFFFF`) | Si cambia la marca o entra modo Dark, no se actualiza de forma centralizada | Vincular relleno, texto y bordes a variables de `Tokens` (alias de `Primitives`) |
| Tamaño de texto fuera de escala (`Inter Medium 15 / Auto`) | Rompe la escala modular y la consistencia tipográfica del sistema | Usar estilos de texto del sistema alineados a la escala modular y múltiplos de 4 px |
| Nombres de capa sueltos y duplicados (`btn azul copia 3`, `btn azul copia`, `btn azul copia 2`, `btn gris`) | Confusión para diseño y desarrollo sobre cuál capa usar o mantener | Reemplazar capas sueltas por un único *component set* `Button` con nomenclatura limpia |
| Estados faltantes (`Default`, `Hover`, `Focus`, `Disabled`) | Falta de retroalimentación interactiva y sin indicador de foco visible (`WCAG 2.4.7`) | Crear las 12 variantes (`Type` × `State`) incluyendo anillo de foco de 2 px en `color/border/focus`[cite: 9] |

---

## 4. Componente `Button` (12 variantes) y prueba de auto layout

### Especificación del componente
* **Auto layout (`Shift + A`):** `Hug contents`, padding `space/12` y `space/24`, `gap` `space/8`, alto `44 px` y radio `radius/md` vinculado a variable[cite: 9].
* **Propiedades:** `Label` (text), `Show icon` (boolean) e `Icon` (instance swap)[cite: 9].
* **Variantes (12 en total):** `Type` (`Primary`, `Secondary`, `Ghost`) $\times$ `State` (`Default`, `Hover`, `Focus`, `Disabled`), con anillo de `2 px` en `color/border/focus` para el estado `Focus` (WCAG 2.4.7)[cite: 9].

### Prueba de auto layout (`"Confirmar reserva de cita médica"`)
* **Botón heredado (`Fixed`):** al insertar un texto largo como *"Confirmar reserva de cita médica"*, su contenedor fijo (`120 × 32`) no se adapta de forma fluida y provoca recorte/desbordamiento.
* **Nuevo `Button` (`Hug contents`):** al cambiar el texto por *"Confirmar reserva de cita médica"*, el botón ajusta su ancho automáticamente manteniendo el padding (`space/12` / `space/24`), el `gap` (`space/8`) y el alto de `44 px` (cumpliendo sobradamente el requisito mínimo de objetivo táctil de `24 × 24 px` de WCAG 2.5.8)[cite: 9].

![Component Set Button 12 Variantes](img/Captura%20de%20pantalla%202026-12-01%20195637.png)

![Prueba Auto Layout Antes y Después](img/Captura%20de%20pantalla%202026-12-01%20200304.png)

![Component Set Button 12 Variantes y Prueba Auto Layout](img/Captura%20de%20pantalla%202026-12-01%20201417.png)

---

## 5. Verificación de pasos y atajos de IA (contra `help.figma.com`)

| Propuesta / paso de la IA | Verificación en Figma / `help.figma.com` | Corrección aplicada |
| :--- | :--- | :--- |
| *[Registrar aquí el paso, menú o atajo indicado por la IA]* | *[Verificar si el nombre del menú, atajo o función existe tal cual en Figma y `help.figma.com`]* | *[Anotar la corrección exacta aplicada en el flujo]* |