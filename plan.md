# Plan de implementación: AgentHub

## Alcance

Integrar las diez referencias de Stitch en un único `index.html`. La fuente funcional es `specs/AgentHub-dashboard/specs.md`; `agenthub_design_system.md` y los HTML de `stitch_reference` se usan como referencias visuales. Se creará o modificará exclusivamente `index.html` durante la implementación. Este plan no inicia la implementación.

## Tareas

### 1. Estructura HTML y sistema visual

- **Objetivo:** establecer una carcasa semántica compartida y los tokens del sistema visual para las seis secciones.
- **Archivos:** crear `index.html`; consultar sin modificar `specs/AgentHub-dashboard/specs.md`, `agenthub_design_system.md` y los diez HTML de `stitch_reference`.
- **Cambios:** cargar Tailwind exclusivamente vía CDN; configurar una sola vez los tokens de Stitch aprobados; reutilizar tipografía, colores, espaciado, radios, elevación y motion; crear una sidebar, una topbar, un `<main>` y seis contenedores semánticos. No copiar `<style>` ni atributos `style` de Stitch.
- **Dependencias:** ninguna.
- **Aceptación:** una sola sidebar y topbar contienen seis secciones; tokens definidos una vez; ningún framework, CSS personalizado, bloque `<style>` o estilo inline.

### 2. Navegación entre las seis secciones

- **Objetivo:** sustituir rutas externas de Stitch por navegación interna en la misma página.
- **Archivos:** modificar únicamente `index.html`.
- **Cambios:** conectar los seis controles con sus secciones y actualizar el indicador de sección activa; drawer accionado por botón en móvil y sidebar visible en escritorio. Evitar repetir estructuras de navegación.
- **Dependencias:** tarea 1.
- **Aceptación:** las seis secciones se muestran sin recargar; la activa queda resaltada; el drawer se abre/cierra con su botón y se cierra al pulsar el backdrop.

### 3. Contenido y datos de todas las secciones

- **Objetivo:** cumplir los mínimos funcionales con datos hardcodeados y sin ampliar el alcance.
- **Archivos:** modificar únicamente `index.html`.
- **Cambios:** Dashboard con cuatro métricas y marcador; mínimo cinco usuarios, cuatro agentes, cuatro skills, cuatro contrataciones y seis errores. Mantener un conjunto coherente de agentes y los campos/columnas definidos en `specs.md`; no añadir campos solo presentes en Stitch. En Gestión de agentes, las skills comienzan colapsadas y se expanden y contraen con una transición suave.
- **Dependencias:** tareas 1 y 2.
- **Aceptación:** cada sección presenta los campos y mínimos especificados; contratos activos y pasados; tablas sin columnas adicionales; datos presentes para los detalles aprobados; las skills de agentes empiezan colapsadas y se expanden/contraen suavemente.

### 4. Modo claro y oscuro

- **Objetivo:** ofrecer ambos temas en las seis secciones desde un único estado de página.
- **Archivos:** modificar únicamente `index.html`.
- **Cambios:** reutilizar tokens y clases `dark:`; alternar la clase `dark` en la raíz y actualizar icono/etiqueta del toggle. El tema se mantiene al navegar internamente, sin persistencia. Usar Dashboard y Log oscuros como referencias visuales y de comportamiento, no como vistas duplicadas.
- **Dependencias:** tareas 1–3.
- **Aceptación:** el toggle cambia superficies, texto, bordes y estados en las seis secciones; el tema permanece al cambiar de sección; no se usa `sessionStorage` ni otro almacenamiento.

### 5. Diseño responsive Mobile First

- **Objetivo:** adaptar el mismo documento a móvil, tablet y escritorio mediante breakpoints estándar de Tailwind.
- **Archivos:** modificar únicamente `index.html`.
- **Cambios:** métricas apiladas en móvil y dos columnas en pantallas mayores; drawer móvil y sidebar persistente en escritorio; tablas de usuarios y contrataciones con desplazamiento horizontal dentro de sus contenedores; tarjetas y filas que envuelven su contenido; modales limitados por viewport y con scroll vertical. Usar Dashboard móvil y Agentes tablet como referencias, sin generar páginas por dispositivo. Revisar alturas fijas de Stitch para que no impidan ajustarse al viewport.
- **Dependencias:** tareas 1–4.
- **Aceptación:** contenidos y controles accesibles en móvil, tablet y escritorio; el scroll horizontal queda confinado a los contenedores de tabla; drawer y modales caben en el viewport.

### 6. Dropdowns y sus comportamientos

- **Objetivo:** unificar el patrón de acciones y asegurar su acceso en todas las secciones.
- **Archivos:** modificar únicamente `index.html`.
- **Cambios:** usar un patrón compartido asociado al registro seleccionado, con opciones específicas aprobadas y cierre al hacer clic fuera. En Skills cada menú muestra «Ver detalle» y «Eliminar», sin definir comportamientos no especificados. «Eliminar» y «Marcar como resuelto» no mutan datos. No copiar la asignación de `element.style.top/right` de Stitch; respetar la prohibición de estilos inline.
- **Dependencias:** tareas 1–3 y 5.
- **Aceptación:** cada dropdown muestra las opciones aprobadas y opera sobre el registro correspondiente; los de Skills muestran «Ver detalle» y «Eliminar» sin acción inventada; se cierran al hacer clic fuera y ninguno queda recortado por el viewport ni por contenedores con `overflow`, especialmente los wrappers de las tablas; las acciones sin implementación no cambian datos; no se usan estilos inline.

### 7. Modales y sus comportamientos

- **Objetivo:** unificar el shell del modal y mostrar únicamente los detalles definidos.
- **Archivos:** modificar únicamente `index.html`.
- **Cambios:** contenido para el registro completo del usuario, configuración del agente con `<textarea>` editable, desglose del contrato con precio individual de skills y traza completa del error. Cierre por botón y backdrop; clic en el contenido no cierra. Evitar IDs duplicados. Para Skills, conservar «Ver detalle» en el dropdown pero no inventar campos, modal ni comportamiento no especificados.
- **Dependencias:** tareas 3, 5 y 6.
- **Aceptación:** cada modal con comportamiento definido muestra los datos correctos; se cierra por ambos mecanismos; el prompt se edita; el contrato detalla los precios; «Ver detalle» de Skills no introduce campos ni interacción no aprobados; no hay IDs duplicados.

### 8. Revisión final de requisitos, interacciones y restricciones

- **Objetivo:** contrastar el documento integrado con la especificación, el sistema visual y las restricciones.
- **Archivos:** revisar únicamente `index.html` y los documentos/referencias como lectura; no crear archivos de prueba.
- **Cambios:** corregir omisiones dentro de `index.html`; revisar enlaces, IDs, eventos, conteos, paridad de tema, responsive, accesibilidad semántica y dependencias externas.
- **Dependencias:** tareas 1–7.
- **Aceptación:** se cumplen los criterios de `specs.md`; no quedan rutas de página Stitch, IDs duplicados, CSS personalizado, estilos inline, frameworks, jQuery, herramientas de build, API/backend, persistencia ni datos por debajo del mínimo; se verifica manualmente la navegación e interacciones en las seis secciones y ambos temas.

## Decisiones visuales y riesgos

- **Errores:** respetar `specs.md`: cada entrada muestra tipo de error o nivel de gravedad en un badge con código de color, pero no se fijan categorías ni correspondencias de color como requisitos. Las etiquetas y colores de Stitch son propuestas visuales, pendientes de aprobación; no convertirlas en datos obligatorios.
- **Skills:** «Ver detalle» está aprobado como opción del dropdown, pero no están definidos campos ni comportamiento de detalle. No incorporar el modal de Stitch ni sus campos ID, versión o categoría sin aprobación.
- **Dropdowns y overflow:** verificar que los menús no queden recortados por wrappers `overflow-x-auto` u otros contenedores con `overflow`. Las asignaciones `style.top/right` de Stitch violan la restricción; si no se encuentra una solución compatible con Tailwind y sin estilos inline, registrar el bloqueo antes de introducir una excepción.
- **Datos de agentes:** los diseños escritorio y tablet difieren en los registros. Elegir un solo conjunto hardcodeado que cumpla el mínimo y usarlo en todos los tamaños.

## Restricciones de alcance

- Un único `index.html`; no modificar especificaciones ni referencias Stitch.
- No añadir columnas, campos, categorías de error, correspondencias cromáticas obligatorias, persistencia, acciones reales de eliminación/resolución, guardado de prompts, API ni backend.
- Las referencias oscuras son guías para las seis secciones; la apariencia oscura de las otras cuatro secciones se deriva de las clases y tokens existentes, sin añadir contenido funcional.
