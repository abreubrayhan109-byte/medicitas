# Componentes repetidos del prototipo MediCitas

Se analizaron las 15 pantallas de `prototipo/`. Se excluyen `plantilla.html` y `galeria.html`. «Todas» significa esas 15 pantallas. Se incluyen componentes con dos o más apariciones.

| Componente | Elemento HTML semántico | Clase CSS | Pantallas donde aparece |
|------------|-------------------------|-----------|-------------------------|
| Cabecera con marca | `<header>`, `<strong>`, `<div>` | `.cabecera`, `.cabecera-contenedor`, `.marca` | Todas (15) |
| Barra de navegación | `<nav>`, `<a>` | `.barra-nav`, `.enlace-nav` | Todas (15) |
| Contenedor principal | `<main>`, `<div>` | `.contenedor`, `.principal` | Todas (15) |
| Panel de contenido | `<section>` | `.panel` | Todas (15) |
| Título principal | `<h1>` | `.titulo` | Todas (15) |
| Subtítulo | `<p>` | `.subtitulo` | Todas salvo `confirmacion-cita.html` (14) |
| Formulario | `<form>` | `.formulario` | `login.html`, `registro.html`, `recuperar.html`, `agendar-cita.html`, `mis-citas.html`, `reprogramar-cita.html`, `agenda-medico.html`, `citas-secretaria.html`, `registrar-cita.html`, `reportes.html`, `perfil.html` |
| Campo etiquetado | `<div>`, `<label>`, `<input>`, `<select>` | `.fila-formulario`, `.etiqueta`, `.campo` | Las mismas 11 pantallas con formulario |
| Botón principal | `<button>`, `<a>` | `.boton` | `login.html`, `registro.html`, `recuperar.html`, `agendar-cita.html`, `mis-citas.html`, `reprogramar-cita.html`, `agenda-medico.html`, `citas-secretaria.html`, `registrar-cita.html`, `reportes.html`, `perfil.html`, `cancelar-cita.html`, `confirmacion-cita.html`, `inicio-paciente.html` |
| Botón secundario | `<a>` | `.boton`, `.boton-claro` | Todas salvo `login.html` (14) |
| Grupo de acciones | `<div>` | `.acciones` | Todas (15) |
| Enlace de texto | `<a>` | `.enlace` | `login.html`, `mis-citas.html`, `agenda-medico.html` |
| Tabla de datos | `<div>`, `<table>`, `<thead>`, `<tbody>` | `.tabla-contenedor`, `.tabla` | `confirmacion-cita.html`, `mis-citas.html`, `cancelar-cita.html`, `agenda-medico.html`, `historial-clinico.html`, `citas-secretaria.html`, `reportes.html` |
| Etiqueta de estado | `<span>` | `.etiqueta-estado` | `confirmacion-cita.html`, `mis-citas.html`, `agenda-medico.html`, `citas-secretaria.html` |
| Mensaje informativo | `<p>` | `.mensaje`, `.mensaje-confirmacion` | `recuperar.html`, `confirmacion-cita.html`, `cancelar-cita.html`, `reprogramar-cita.html`, `historial-clinico.html`, `citas-secretaria.html`, `registrar-cita.html`, `perfil.html` |
| Mensaje de error | `<p>` | `.mensaje`, `.mensaje-error` | `agendar-cita.html`, `registro.html` |
| Tarjeta de menú | `<div>`, `<article>`, `<h2>`, `<p>`, `<a>` | `.rejilla`, `.tarjeta`, `.tarjeta-titulo` | `inicio-paciente.html` (3 veces) |
| Pie de página | `<footer>`, `<div>` | `.pie` | Todas (15) |
