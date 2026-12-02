# Tareas verificables: AgentHub

Alcance de implementación: un único `index.html`. Solo se actualiza `specs.md` para registrar la taxonomía de errores y los colores aprobados; no modificar `agenthub_design_system.md` ni los HTML de Stitch. Las acciones «Eliminar» y «Marcar como resuelto» no mutan datos. No añadir persistencia, API ni backend.

## 1. Estructura HTML y sistema visual

- [x] Existe un único `index.html` con estructura semántica y contenedores para las seis secciones.
- [x] Hay una sola sidebar y una sola topbar compartidas.
- [x] Tailwind se carga exclusivamente vía CDN y los tokens compartidos se configuran una sola vez.
- [x] No hay frameworks, jQuery, herramientas de build, bloques `<style>`, CSS personalizado ni atributos `style`.
- [x] Tipografía, color, espaciado, radios, elevación y motion concuerdan con `agenthub_design_system.md`.

## 2. Navegación

- [x] La navegación permite abrir Dashboard, Usuarios, Agentes, Skills, Contrataciones y Log de errores sin recargar la página.
- [x] La sección actual se resalta en la navegación.
- [x] La sidebar permanece visible en escritorio.
- [x] En móvil, el botón abre y cierra el drawer; hacer clic en el backdrop lo cierra.

## 3. Contenido y datos

- [x] Dashboard muestra cuatro tarjetas con etiqueta, icono, valor hardcodeado y acentos distintos.
- [x] Dashboard muestra el marcador de actividad semanal sin implementar datos o un gráfico real.
- [x] Usuarios incluye al menos cinco registros con nombre, email, plan, estado y badge.
- [x] Agentes incluye al menos cuatro registros con nombre, propietario, estado, prompt y skills asociadas.
- [x] Las skills de cada agente empiezan colapsadas; el control las expande y contrae con transición suave.
- [x] Skills incluye al menos cuatro registros con nombre, descripción y cantidad de agentes habilitados, más la explicación aprobada.
- [x] Contrataciones incluye al menos cuatro registros activos y pasados con cliente, agente, skills, fechas de inicio/fin e importe total.
- [x] Log de errores incluye al menos seis registros con timestamp, agente, tipo/gravedad, badge con código de color y descripción.
- [x] No hay columnas o campos que solo aparezcan en Stitch y no estén aprobados en `specs.md`.
- [x] El contenido de agentes es coherente entre tamaños; no se mezclan variantes con registros diferentes.

## 4. Modo claro y oscuro

- [x] El toggle cambia entre tema claro y oscuro en las seis secciones.
- [x] El cambio actualiza superficies, texto, bordes, badges, icono y etiqueta del toggle.
- [x] El tema elegido se mantiene al navegar por las secciones.
- [x] No se utiliza `sessionStorage`, `localStorage` ni otra persistencia.

## 5. Responsive Mobile First

**Estado:** Completada tras implementar y validar los criterios responsive de modales en la tarea 7.

- [x] Se emplean breakpoints estándar de Tailwind, sin anchos personalizados.
- [x] Las tarjetas del Dashboard se apilan en móvil y se organizan en dos columnas en pantallas mayores.
- [x] Las tablas de Usuarios y Contrataciones conservan todas sus columnas.
- [x] Cuando una tabla no cabe, su propio contenedor permite desplazamiento horizontal.
- [x] El desplazamiento horizontal de tablas no desplaza horizontalmente toda la página.
- [x] Drawer, tarjetas, filas, listas y badges existentes se mantienen visibles y utilizables en móvil, tablet y escritorio.
- [ ] Los modales se mantienen visibles y utilizables en móvil, tablet y escritorio; se validará al implementarlos en la tarea 7.
- [x] Los modales se mantienen visibles y utilizables en móvil, tablet y escritorio.
- [x] Los modales ajustan su anchura al viewport y su contenido admite desplazamiento vertical si no cabe.

## 6. Dropdowns

- [x] Cada usuario ofrece «Ver detalle» y «Eliminar».
- [x] Cada agente ofrece «Configurar» y «Eliminar».
- [x] Cada skill ofrece «Ver detalle» y «Eliminar»; no se presupone comportamiento no especificado para esas acciones.
- [x] Cada contratación ofrece «Ver detalle».
- [x] Cada error ofrece «Ver detalle» y «Marcar como resuelto».
- [x] Cada menú opera sobre el registro correspondiente y se cierra al hacer clic fuera.
- [x] Ningún dropdown queda recortado por el viewport o por ancestros con `overflow`, especialmente los contenedores de tablas.
- [x] «Eliminar» y «Marcar como resuelto» no cambian datos.
- [x] El posicionamiento no recurre a atributos `style` ni asignaciones JavaScript a estilos inline.

## 7. Modales

 [x] «Ver detalle» de Usuario muestra todos los campos del registro.
 [x] «Configurar» de Agente muestra el prompt en un `<textarea>` editable; no guarda cambios.
 [x] «Ver detalle» de Contratación muestra todos los datos del contrato y el precio individual de cada skill.
 [x] «Ver detalle» de Error muestra la traza completa.
 [x] Los modales definidos cierran con su botón y con el backdrop; un clic dentro del contenido no los cierra.
 [x] Los IDs son únicos; no se duplican shells ni listeners de las páginas Stitch.
 [x] No se inventan modal, campos o comportamiento para el detalle de Skills.

## 8. Revisión final

- [x] Se contrastan las seis secciones y cantidades con `specs.md`.
- [x] Se revisan ambos temas en las seis secciones y la navegación entre secciones.
- [ ] Comprobación visual pendiente: revisar las seis secciones en ambos temas en navegador y contrastarlas con `specs.md`.
- [x] Se prueban las interacciones de dropdowns, modales, drawer y skills expandibles.
- [x] Se comprueba que no hay rutas de navegación a páginas Stitch.
- [x] Se comprueba que no hay llamadas a API, backend, persistencia, frameworks, jQuery, build tools, CSS personalizado ni estilos inline.
- [ ] El único archivo del repositorio creado o modificado durante la implementación es `index.html`.

## Decisiones no aprobadas

- La taxonomía y los colores para errores quedaron aprobados y registrados en `specs.md`: «Crítico» usa `error`, «Advertencia» usa `warning` e «Info» usa `tertiary`.
- No añadir campos ni comportamiento a «Ver detalle» de Skills.
- Si los dropdowns no pueden evitar el recorte de contenedores `overflow` respetando la prohibición de estilos inline, documentar el bloqueo antes de proponer una excepción.
