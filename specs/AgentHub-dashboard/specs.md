# Especificación de AgentHub

## 1. Descripción del producto y objetivos

AgentHub es un panel administrativo para supervisar una plataforma de gestión de agentes de inteligencia artificial. Desde el panel, una persona administradora consulta métricas y gestiona usuarios, agentes, skills, contrataciones y errores de ejecución.

El prototipo ofrece una referencia visual e interactiva para un desarrollo futuro. Sus datos son hardcodeados y no se conectan a servicios externos.

## 2. Stack tecnológico y restricciones

- Un único archivo `index.html`, con HTML5 semántico, Tailwind CSS vía CDN y JavaScript vanilla.
- Sin frameworks, herramientas de build, CSS personalizado ni estilos inline.
- Todos los datos y valores son hardcodeados.
- Sin backend, API, autenticación, persistencia de datos ni acciones reales de eliminación o resolución.
- La navegación y las interacciones ocurren en el cliente, sin recargar la página.
- El modo elegido se conserva al navegar entre secciones durante la sesión. No se requiere conservarlo tras recargar la página.
- El modo oscuro utiliza utilidades `dark:` de Tailwind.
- El diseño sigue un enfoque Mobile First: los estilos base se definen para móvil y se amplían para tablet y escritorio con los breakpoints estándar de Tailwind, sin anchos personalizados.
- En todos los tamaños se conservan las seis secciones, sus datos y sus funcionalidades.

## 3. Especificaciones funcionales

### 3.1 Dashboard

1. Una cuadrícula muestra cuatro tarjetas: ingresos generados durante el mes, pérdidas por descuentos y cupones, agentes activos y agentes que están fallando. Cada tarjeta incluye un icono, una etiqueta y un valor hardcodeado.
2. En móvil, las tarjetas se apilan en una columna; en tablet y escritorio, se organizan en una cuadrícula de dos columnas. Cada tarjeta tiene un color de acento distinto y una sombra sutil.
3. Debajo de las tarjetas, un área de ancho completo con borde discontinuo y una etiqueta centrada representa el gráfico de actividad semanal. Es un marcador visual, no un gráfico funcional.

### 3.2 Gestión de usuarios

1. Una tabla muestra al menos cinco usuarios hardcodeados, con las columnas nombre, email, plan y estado.
2. El estado se muestra mediante un badge visual. Cada fila incluye un dropdown de acciones identificado con `⋮`.
3. El dropdown ofrece «Ver detalle» y «Eliminar». «Ver detalle» abre un modal con todos los campos del registro de usuario; «Eliminar» no ejecuta ninguna acción.
4. En móvil, si la tabla excede el ancho disponible, puede desplazarse horizontalmente dentro de su propio contenedor, sin generar desbordamiento horizontal en la página. Se conservan todas las columnas.
5. El modal adapta su anchura al viewport y permite desplazamiento vertical si el contenido no cabe. Se cierra con su botón de cierre o al hacer clic en el backdrop; hacer clic dentro del contenido no lo cierra.

### 3.3 Gestión de agentes

1. Un listado muestra al menos cuatro agentes hardcodeados. Cada agente presenta nombre, propietario y estado: activo, inactivo o fallando.
2. En móvil, los datos y controles de cada agente pueden distribuirse en varias líneas; en tablet y escritorio se alinean en una fila cuando hay espacio suficiente.
3. Cada agente incluye una lista de skills asociadas, oculta inicialmente. Un control expandible permite mostrarla y ocultarla de nuevo con una transición suave; el contenido expandido no queda recortado en pantallas estrechas.
4. Cada agente incluye un dropdown identificado con `⋮`, con las opciones «Configurar» y «Eliminar». «Eliminar» no ejecuta ninguna acción.
5. «Configurar» abre un modal que muestra el prompt de sistema del agente en un `<textarea>` editable. No se requiere guardar los cambios.
6. El modal adapta su anchura al viewport y permite desplazamiento vertical si el contenido no cabe. Se cierra con su botón o al hacer clic en el backdrop; hacer clic en el contenido no lo cierra.

### 3.4 Skills

1. Un catálogo presenta al menos cuatro skills hardcodeadas. Cada entrada muestra el nombre, una descripción breve y el número de agentes que la tienen habilitada.
2. El panel incluye una explicación breve: una skill es una capacidad que se puede habilitar para un agente y que amplía las tareas que puede realizar en AgentHub.
3. En móvil, el nombre, la descripción, el contador y las acciones pueden distribuirse en varias líneas sin ocultar información; en tablet y escritorio se organizan según el espacio disponible.
4. Cada skill incluye un dropdown identificado con `⋮`, con «Ver detalle» y «Eliminar». «Eliminar» no ejecuta ninguna acción.

### 3.5 Contrataciones de agentes

1. Una tabla muestra al menos cuatro contratos hardcodeados, incluyendo contratos activos y pasados.
2. Cada fila presenta cliente, agente alquilado, skills contratadas, fechas de inicio y fin, e importe total pagado.
3. En móvil, si la tabla excede el ancho disponible, puede desplazarse horizontalmente dentro de su propio contenedor, sin generar desbordamiento horizontal en la página. Se conservan todas las columnas.
4. Cada contrato incluye un dropdown identificado con `⋮` y la opción «Ver detalle».
5. «Ver detalle» abre un modal con el registro del contrato, incluyendo cliente, agente, fechas, importe total y la lista de skills contratadas con su precio individual.
6. El modal adapta su anchura al viewport y permite desplazamiento vertical si el contenido no cabe. Se cierra con su botón o al hacer clic en el backdrop; hacer clic en el contenido no lo cierra.

### 3.6 Log de errores

1. El registro muestra al menos seis errores hardcodeados. Cada entrada presenta timestamp, nombre del agente, tipo de error o nivel de gravedad y una descripción breve.
2. Los errores se categorizan como «Crítico», «Advertencia» o «Info». Cada categoría se muestra en un badge con código de color: «Crítico» usa el color semántico `error`, «Advertencia» usa `warning` e «Info» usa `tertiary`, con sus tokens equivalentes en modo claro y oscuro.
3. En móvil, timestamp, agente, badge y descripción pueden distribuirse en varias líneas; en pantallas mayores se organizan según el espacio disponible.
4. Cada entrada incluye un dropdown identificado con `⋮`, con «Ver detalle» y «Marcar como resuelto». Esta última opción no ejecuta ninguna acción.
5. «Ver detalle» abre un modal que muestra la traza completa del error. El modal adapta su anchura al viewport y permite desplazamiento vertical si el contenido no cabe. Se cierra con su botón o al hacer clic en el backdrop; hacer clic en el contenido no lo cierra.

## 4. Inventario de componentes reutilizables

- **Sidebar de navegación:** permanece visible en escritorio. En móvil se presenta como un menú lateral tipo drawer, que se abre y cierra mediante un botón. Permite acceder a las seis secciones y resalta visualmente la sección activa.
- **Tarjeta de métrica:** presenta icono, etiqueta, valor y acento de color. Se utiliza en el Dashboard; se apila en móvil y se organiza en dos columnas en tablet y escritorio.
- **Contenedor de tabla responsive:** contiene las tablas de usuarios y contrataciones. En móvil permite desplazamiento horizontal dentro del contenedor cuando las columnas no caben, sin desbordar horizontalmente la página.
- **Dropdown de acciones:** presenta las opciones disponibles para el registro asociado, se cierra al hacer clic fuera y no queda recortado por los límites del viewport. Se utiliza en usuarios, agentes, skills, contrataciones y errores.
- **Modal:** presenta el contenido de detalle o configuración, adapta su anchura al viewport y permite desplazamiento vertical si el contenido no cabe. Se cierra con su botón o haciendo clic en el backdrop. Se utiliza en usuarios, agentes, contrataciones y errores.
- **Badge de estado o gravedad:** representa visualmente estados de usuario y agente, y el tipo o nivel de gravedad de un error. En errores, «Crítico» usa `error`, «Advertencia» usa `warning` e «Info» usa `tertiary`, con los tokens correspondientes al tema activo.
- **Lista de skills colapsable:** muestra u oculta las skills asociadas a un agente con una transición suave. Se utiliza en Gestión de agentes.
- **Toggle de modo oscuro:** alterna entre los modos claro y oscuro usando utilidades `dark:` de Tailwind. Conserva el modo elegido al navegar entre secciones y se presenta en la barra superior.

## 5. Criterios de aceptación

1. El panel presenta las seis secciones: Dashboard, Gestión de usuarios, Gestión de agentes, Skills, Contrataciones de agentes y Log de errores.
2. En escritorio, la sidebar permanece visible. En móvil, el botón abre y cierra el drawer; las seis secciones son accesibles y la activa permanece resaltada.
3. El Dashboard muestra cuatro tarjetas: ingresos mensuales, pérdidas por descuentos y cupones, agentes activos y agentes que están fallando.
4. Cada tarjeta incluye icono, etiqueta, valor hardcodeado y un acento visual distinto.
5. El Dashboard muestra bajo las tarjetas un marcador de actividad semanal de ancho completo, sin datos ni visualización real de gráfico.
6. Gestión de usuarios contiene al menos cinco registros, con nombre, email, plan y estado.
7. Gestión de agentes contiene al menos cuatro agentes, cada uno con nombre, propietario, estado y lista de skills asociadas. No incluye una tabla duplicada de usuarios.
8. Skills contiene al menos cuatro registros con nombre, descripción breve y número de agentes que las tienen habilitadas.
9. Contrataciones contiene al menos cuatro registros activos y pasados, con cliente, agente, skills, fechas de inicio y fin, e importe total.
10. El log de errores contiene al menos seis registros con timestamp, agente, tipo o nivel de gravedad y descripción breve.
11. Cada dropdown de usuario ofrece «Ver detalle» y «Eliminar»; cada dropdown de agente, «Configurar» y «Eliminar»; cada dropdown de skill, «Ver detalle» y «Eliminar»; cada dropdown de contrato, «Ver detalle»; y cada dropdown de error, «Ver detalle» y «Marcar como resuelto».
12. Al hacer clic fuera de un dropdown abierto, este se cierra.
13. Los modales se cierran con su botón de cierre o al hacer clic en el backdrop; hacer clic dentro de su contenido no los cierra.
14. «Ver detalle» de un usuario muestra todos los campos incluidos en su registro hardcodeado.
15. «Configurar» de un agente muestra su prompt de sistema en un `<textarea>` editable.
16. La lista de skills de cada agente está oculta al cargar la sección; el control la expande y vuelve a contraer con una transición suave.
17. El detalle de un contrato muestra cada skill contratada con su precio individual y el importe total.
18. Cada error presenta un badge según su categoría: «Crítico» con color semántico `error`, «Advertencia» con `warning` e «Info» con `tertiary`; el badge usa los tokens del tema activo.
19. El toggle cambia entre modo claro y oscuro usando utilidades `dark:` de Tailwind.
20. Al cambiar de sección, el modo visual elegido se conserva durante la sesión.
21. La implementación se limita a un único `index.html`, HTML semántico, Tailwind CSS vía CDN y JavaScript vanilla; no requiere framework, herramienta de build, CSS personalizado, estilos inline, API, backend ni persistencia.
22. «Eliminar» y «Marcar como resuelto» están presentes donde corresponde, pero no modifican datos.
23. En los tamaños móvil, tablet y escritorio correspondientes a los breakpoints estándar de Tailwind, las seis secciones y sus funcionalidades siguen accesibles.
24. En móvil, las tablas de usuarios y contrataciones conservan todas sus columnas y permiten desplazamiento horizontal dentro de sus contenedores cuando sea necesario.
25. El desplazamiento horizontal de una tabla no provoca desplazamiento horizontal de toda la página.
26. Las cuatro tarjetas del Dashboard se muestran en una columna en móvil y en dos columnas en tablet y escritorio.
27. Los campos, badges, dropdowns y controles de agentes, skills y errores permanecen visibles y utilizables en pantallas estrechas; el contenido de skills expandidas no queda recortado.
28. Los dropdowns abiertos no quedan recortados por los límites del viewport.
29. Los modales ajustan su anchura al viewport y permiten desplazamiento vertical cuando su contenido excede la altura disponible.
30. En móvil, tablet y escritorio se puede expandir y contraer la lista de skills y editar el prompt en su `<textarea>`.

## 6. Estructura propuesta de `index.html`

1. **`<head>`:** metadatos y carga de Tailwind CSS vía CDN.
2. **`<body>`:** contenedor de la aplicación con clases de Tailwind que admitan los modos claro y oscuro.
3. **Sidebar:** navegación entre las seis secciones con una indicación visual para la sección activa; permanece visible en escritorio y dispone de un botón para abrir y cerrar el drawer en móvil.
4. **Área principal:** barra superior con el toggle de tema y seis contenedores de sección; solo se muestra el contenedor activo.
5. **Contenido de secciones:** tarjetas y marcador del Dashboard; tabla de usuarios; listado de agentes con skills colapsables; catálogo de skills; tabla de contrataciones; y registro de errores. Las tablas se colocan en contenedores con desplazamiento horizontal propio cuando sea necesario.
6. **Elementos interactivos:** dropdowns asociados a sus registros y modales usados por usuarios, agentes, contrataciones y errores.
7. **JavaScript al final del documento:** datos hardcodeados, navegación, apertura y cierre del drawer móvil, cambio de tema, apertura y cierre de dropdowns y modales, y expansión y contracción de las skills. Sin llamadas de red ni almacenamiento persistente.
