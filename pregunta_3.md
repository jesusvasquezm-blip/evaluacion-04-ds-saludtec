# Pregunta 3 — Componentes `Input` y `Card`, Selection Colors y Criterios de Modelado

## 1. Componente `Input` (Estados y Anatomía)
En **DS-SaludTec**, el componente `Input` se define con estructura fluida (`w-full`), alto mínimo de `44 px`, radio `radius/md`, etiqueta visible, placeholder o valor, icono/ayuda contextual y cumplimiento de accesibilidad (`WCAG 2.2 AA`):

* **Default (`Paciente`):** etiqueta visible, campo limpio y guía de formato para el dato del usuario.
* **Focus (`Fecha`):** borde o anillo visible de `2 px` en `#1565C0` (`color/border/focus`) con soporte de icono (`Show icon: true`) y formato claro (`DD/MM/AAAA`).
* **Error (`DNI`):** estado de validación con borde/alerta en rojo `#C62828` (`color/feedback/error`) y mensaje descriptivo de error debajo del campo.
* **Disabled (`Sede asignada`):** estado de solo lectura bloqueado automáticamente con indicación clara para el usuario.

![Especificación y Auditoría: Input y Card](img/Captura%20de%20pantalla%202026-12-01%20202608.png)

## 2. Componente `Card` (Tarjeta de Profesional / Cita Médica)
El componente `Card` utiliza superficie `color/bg/surface`, radio `radius/lg` (`16 px`), sombra `Elevation/1` e instancias internas de `Button` y tokens semánticos:

* **Card sin seleccionar (`Default` — `Dr. Quispe - Pediatría`):** muestra horario, acciones `Elegir` y `Ver perfil`, y mantiene apariencia base limpia.
* **Card seleccionada (`Activa` — `Dra. Rojas - Cardiología`):** destaca el estado activo con borde de `2 px` en `#1565C0`, indicador de selección y actualización visual de la acción principal.

## 3. Auditoría de `Selection Colors` y Criterio de Modelado
* **Tokens semánticos y contraste:** se auditan y verifican `color/bg/primary` / `color/border/focus` (`#1565C0`), `color/feedback/error` (`#C62828`), `color/border/default` (`#8C8C8C`) y `color/text/muted` (`#616161`), garantizando cero colores sueltos sin token en la vista auditada y cumplimiento de contraste `WCAG 2.2 AA`.
* **`Variante` vs. `Boolean`:** conviene usar **`Boolean`** para encender o apagar elementos opcionales (como `Show icon` en `Button` o `Input`, reduciendo duplicación de variantes) y **`Variante`** cuando cambian estados o estructuras de diseño (como `Default`, `Focus`, `Error`, `Disabled` o `Selected`, o cuando varía la dirección del Auto Layout).
* **Impacto de `Detach instance`:** desacoplar una instancia rompe la herencia con el componente principal, impide que lleguen actualizaciones automáticas de estilos/tokens y puede generar inconsistencias o deuda visual en el sistema.

## 4. Verificación de pasos y atajos de IA (contra `help.figma.com`)
| Paso / Atajo sugerido por IA | Comportamiento real en Figma / `help.figma.com` | Ajuste realizado |
| :--- | :--- | :--- |
| Usar variantes para cada combinación de icono visible/oculto y `Detach instance` para ajustes puntuales | `Boolean` evita inflar variantes por visibilidad y `Detach instance` desconecta el vínculo con el componente maestro | Se priorizó propiedad `Boolean` para visibilidad y se evitó `Detach instance` salvo caso justificado |