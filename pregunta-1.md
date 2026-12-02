## Pregunta 1: Fundamentos visuales – paleta de color y design tokens

### 1. Inventario de interfaz del prototipo

| Categoría | Valores encontrados | N.° de variantes | Valor propuesto para el sistema |
| :--- | :--- | :---: | :--- |
| Azules de marca | `#2B7BD6`, `#1A73E8`, `#3D8BFD` | 3 | Azul principal accesible (`>= 4.5:1` con texto blanco en botones y enlaces) |
| Grises de texto | `#222222`, `#1A1A1A`, `#333333`, `#9E9E9E` | 4 | Escala neutra definida (texto principal oscuro y texto de ayuda con contraste `>= 4.5:1`) |
| Estados / Feedback | `#E53935` (error), `#43A047` (disponible) | 2 | Colores semánticos de estado validados con `>= 4.5:1` en texto y `>= 3:1` en elementos gráficos |
| Bordes de inputs | `#D9D9D9`, `#CCCCCC` (sobre `#FFFFFF`) | 2 | Borde neutro y de foco con contraste `>= 3:1` sobre fondo (WCAG 1.4.11) |
| Tamaños de texto | `13`, `14`, `15`, `17`, `18`, `22`, `26`, `30 px` | 8 | Escala tipográfica unificada basada en escala modular (`16 × 1.25ⁿ`) y estilos definidos |
| Radios de borde | `4`, `6`, `8`, `12 px` | 4 | Tokens de radio estandarizados (`radius/sm`, `radius/md`, `radius/lg`) |

El sistema debe eliminar la duplicidad de azules, grises, radios y tamaños de texto arbitrarios repartidos entre pantallas sin criterio común. Así se evita la inconsistencia visual en la interfaz y se reduce la confusión del equipo de desarrollo sobre qué valor usar en cada componente.

### 2. Verificación inicial de contraste (WebAIM)

| Combinación | Contraste | Umbral exigido | ¿Cumple? |
| :--- | :---: | :---: | :---: |
| `#2B7BD6` sobre `#FFFFFF` (Botón "Reservar") | *(medir en WebAIM)* | `4.5:1` (WCAG 1.4.3) | *(verificar)* |
| `#1A73E8` sobre `#FFFFFF` (Botón "Confirmar") | *(medir en WebAIM)* | `4.5:1` (WCAG 1.4.3) | *(verificar)* |
| `#E53935` sobre `#FFFFFF` (Botón "Cancelar") | *(medir en WebAIM)* | `4.5:1` (WCAG 1.4.3) | *(verificar)* |
| `#43A047` sobre `#FFFFFF` (Badge "Disponible") | *(medir en WebAIM)* | `4.5:1` (WCAG 1.4.3) | *(verificar)* |
| `#222222` / `#1A1A1A` / `#333333` sobre `#FFFFFF` (Títulos) | *(medir en WebAIM)* | `4.5:1` (WCAG 1.4.3) | *(verificar)* |
| `#9E9E9E` sobre `#FFFFFF` (Texto de ayuda) | *(medir en WebAIM)* | `4.5:1` (WCAG 1.4.3) | *(verificar)* |
| `#D9D9D9` / `#CCCCCC` sobre `#FFFFFF` (Borde de inputs) | *(medir en WebAIM)* | `3:1` (WCAG 1.4.11) | *(verificar)* |
| `#3D8BFD` sobre `#FFFFFF` (Enlaces) | *(medir en WebAIM)* | `4.5:1` (WCAG 1.4.3) | *(verificar)* |

### 3. Contraste antes y después (verificado en WebAIM)

| Combinación | Contraste | Umbral exigido | ¿Cumple? |
| :--- | :---: | :---: | :---: |
| `#2B7BD6` sobre `#FFFFFF` (Botón "Reservar" - inicial) | `4.17:1` | `4.5:1` (WCAG 1.4.3) | No (parece correcta, pero no llega a 4.5:1) |
| `#1A73E8` sobre `#FFFFFF` (Botón "Confirmar" - inicial) | `4.68:1` | `4.5:1` (WCAG 1.4.3) | Sí |
| `#E53935` sobre `#FFFFFF` (Botón "Cancelar" - inicial) | `3.95:1` | `4.5:1` (WCAG 1.4.3) | No |
| `#43A047` sobre `#FFFFFF` (Badge "Disponible" - inicial) | `3.31:1` | `4.5:1` (WCAG 1.4.3) | No |
| `#222222` sobre `#FFFFFF` (Título) | `15.36:1` | `4.5:1` (WCAG 1.4.3) | Sí |
| `#1A1A1A` sobre `#FFFFFF` (Título) | `17.4:1` | `4.5:1` (WCAG 1.4.3) | Sí |
| `#333333` sobre `#FFFFFF` (Título) | `12.63:1` | `4.5:1` (WCAG 1.4.3) | Sí |
| `#9E9E9E` sobre `#FFFFFF` (Texto de ayuda - inicial) | `2.61:1` | `4.5:1` (WCAG 1.4.3) | No |
| `#D9D9D9` sobre `#FFFFFF` (Borde input - inicial) | `1.39:1` | `3:1` (WCAG 1.4.11) | No |
| `#CCCCCC` sobre `#FFFFFF` (Borde input - inicial) | `1.61:1` | `3:1` (WCAG 1.4.11) | No |
| `#3D8BFD` sobre `#FFFFFF` (Enlaces - inicial) | `3.23:1` | `4.5:1` (WCAG 1.4.3) | No |
| `#1565C0` sobre `#FFFFFF` (`color/bg/primary` / `blue/700` corregido) | `6.37:1` | `4.5:1` (WCAG 1.4.3) | Sí |
| `#C62828` sobre `#FFFFFF` (`color/feedback/error` / `red/700` corregido) | `5.62:1` | `4.5:1` (WCAG 1.4.3) | Sí |
| `#2E7D32` sobre `#FFFFFF` (`color/feedback/success` / `green/800` corregido) | `5.13:1` | `4.5:1` (WCAG 1.4.3) | Sí |
| `#616161` sobre `#FFFFFF` (`color/text/muted` / `neutral/600` corregido) | `6.19:1` | `4.5:1` (WCAG 1.4.3) | Sí |
| `#8C8C8C` sobre `#FFFFFF` (`color/border/default` / `neutral/400` corregido) | `3.36:1` | `3:1` (WCAG 1.4.11) | Sí |

* **Color que "parece correcta" pero no llega al umbral:** `#2B7BD6` sobre `#FFFFFF` (`4.17:1`) parece azul con buen contraste a simple vista, pero no alcanza el mínimo de `4.5:1` exigido por WCAG 1.4.3 para texto normal.
* **Otros valores que fallan:** `#E53935` (`3.95:1`), `#43A047` (`3.31:1`), `#9E9E9E` (`2.61:1`) y `#3D8BFD` (`3.23:1`) no llegan a `4.5:1`; `#D9D9D9` (`1.39:1`) y `#CCCCCC` (`1.61:1`) tampoco alcanzan `3:1` para bordes según WCAG 1.4.11.

### 4. Justificación: `color/bg/primary` vs. `blue/700` vs. hexadecimal directo

* **Por qué usar `color/bg/primary`:** desacopla el rol funcional del componente respecto a un tono o tema concreto, permitiendo mantener coherencia semántica y accesibilidad en todo el sistema.
* **Si cambia el color de marca de SaludTec:**
  * *Hexadecimal directo:* obliga a buscar y reemplazar cada valor manual pantalla por pantalla o capa por capa, con alto riesgo de olvidar alguno o romper contrastes.
  * *Primitivo (`blue/700`):* si se edita `blue/700` actualiza lo que apunte a él, pero el nombre pierde sentido si la marca pasa a otro color o tono, y mezcla intención de diseño con escala cromática.
  * *Token semántico (`color/bg/primary`):* basta reasignar su alias al nuevo primitivo accesible y todos los botones/elementos primarios se actualizan de forma centralizada.
* **Si se agrega un modo Dark:**
  * *Hexadecimal directo:* no responde al cambio de tema y deja fondos o textos fijos con bajo contraste o inversión incorrecta.
  * *Primitivo (`blue/700`):* un tono oscuro o saturado pensado para fondo claro puede perder contraste o verse pesado sobre superficies oscuras si no se adapta por contexto.
  * *Token semántico (`color/bg/primary`):* permite definir qué primitivo corresponde al modo *Light* y cuál al modo *Dark* sin tocar la estructura de los componentes.

### 5. Prueba de escalabilidad (cambio de primitivo de marca)

1. Se modifica temporalmente el valor del primitivo de marca en Figma por otro color y se captura la vista actualizada de `Fundamentos`.
2. Se verifica en WebAIM si el nuevo color cumple `>= 4.5:1` frente a `color/text/on-primary`; si no cumple, se ajusta el tono del primitivo hasta alcanzar el umbral exigido.
3. Al finalizar la prueba, se restaura el primitivo de marca a su valor original del sistema.

### 6. Auditoría de paleta propuesta por IA

| Color / Combinación propuesta por IA | Contraste reportado por IA | Contraste real en WebAIM | Decisión (`Aceptó` / `Corrigió` / `Rechazó`) | Motivo y verificación |
| :--- | :---: | :---: | :---: | :--- |
| *(completar con tu prueba)* | *(valor IA)* | *(medir en WebAIM)* | *(Corrigió / Rechazó / Aceptó)* | *(explicar qué comprobaste en WebAIM)* |

### 6. Auditoría de paleta propuesta por IA

| Color / Combinación propuesta por IA | Contraste reportado por IA | Contraste real en WebAIM | Decisión (`Aceptó` / `Corrigió` / `Rechazó`) | Motivo y verificación |
| :--- | :---: | :---: | :---: | :--- |
| `#3B82F6` sobre `#FFFFFF` (Botón principal) | `4.60:1` | `3.67:1` | `Corrigió` | La IA infló el contraste; no alcanza `4.5:1` en WCAG 1.4.3. Se ajustó a un azul más oscuro (`#1565C0` / `#2563EB`) que supera `4.5:1`. |
| `#64748B` sobre `#FFFFFF` (Texto secundario / muted) | `4.70:1` | `4.74:1` | `Aceptó` | Al medir en WebAIM se confirmó que supera el umbral de `4.5:1` para texto normal sobre fondo blanco. |
| `#CBD5E1` sobre `#FFFFFF` (Borde de input) | `3.20:1` | `1.50:1` | `Rechazó` | Valor erróneo de la IA; queda muy por debajo del mínimo de `3:1` exigido por WCAG 1.4.11 para elementos no textuales. |
![Evidencia 1](img/Captura%20de%20pantalla%202026-12-01%20185313.png)

![Evidencia 2](img/Captura%20de%20pantalla%202026-12-01%20185512.png)

![Evidencia 3](img/Captura%20de%20pantalla%202026-12-01%20185612.png)

![Evidencia 4](img/Captura%20de%20pantalla%202026-12-01%20185702.png)

![Evidencia 5](img/Captura%20de%20pantalla%202026-12-01%20185731.png)

![Evidencia 6](img/Captura%20de%20pantalla%202026-12-01%20185800.png)

![Evidencia 7](img/Captura%20de%20pantalla%202026-12-01%20185819.png)

![Figma Variables y Tokens](img/Captura%20de%20pantalla%202026-12-01%20192544.png)

![Figma Prueba de Escalabilidad](img/Captura%20de%20pantalla%202026-12-01%20193501.png)