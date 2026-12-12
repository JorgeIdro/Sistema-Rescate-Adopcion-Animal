# Sistema de Control de Rescate y Adopción Animal

Proyecto académico de la asignatura **Desarrollo de Sistemas Informáticos** (Tecnologías de la Información en Línea, Quinto Semestre, Universidad Técnica de Manabí). Periodo septiembre 2026 - enero 2027.

**Autor:** Jorge Idrovo

## Descripción

Sistema web y de gestión para administrar los casos de un refugio animal: registrar rescates de perros, gatos y fauna silvestre, asignar voluntarios o veterinarios, dar seguimiento al estado clínico de cada expediente (*Rescatado*, *En Tratamiento*, *Adopción*, *Adoptado*) y gestionar las solicitudes de adopción.

El repositorio se desarrolla de forma progresiva e incremental a lo largo de las unidades de la asignatura.

## Actores

* **Ciudadano / Reportante:** reporta animales en situación de riesgo.
* **Voluntario / Veterinario:** atiende los casos y registra el historial médico.
* **Administrador del Refugio:** asigna voluntarios, aprueba adopciones y genera reportes.
* **Adoptante:** solicita la adopción de un animal disponible.

## Patrones de Diseño Aplicados

| Patrón | Clases | Propósito |
| :--- | :--- | :--- |
| **Singleton** | `GestorCasos` | Garantizar una única instancia que centraliza la gestión de casos. |
| **Observer** | `Sujeto`, `Observador`, `Voluntario` | Notificar automáticamente a los voluntarios ante un nuevo rescate. |
| **Factory Method** | `ExpedienteFactory` y sus subclases | Instanciar el expediente adecuado según la especie del animal. |
| **MVC** | Controladores, modelo y vista | Separar la interfaz de usuario, el control y la lógica de negocio. |

## Estructura del Repositorio

```text
Sistema-Rescate-Adopcion-Animal/
├── assets/
│   └── img/            # Recursos gráficos y logotipo institucional
├── docs/               # Diagramas UML (casos de uso, clases, secuencia) e informes PDF
├── src/                # Código fuente Java de los patrones de diseño y lógica core
├── index.html          # Catálogo de demostración del Design System (UI Kit)
├── style.css           # Hoja de estilos principal en CSS3 puro (variables y componentes)
├── reportar.html       # Formulario estructural HTML5 para reporte de rescates
├── rescates.html       # Tabla estructural HTML5 de expedientes registrados
└── README.md           # Documentación general y guía de uso del Design System
```
## Guía de Uso del Design System (Actividad 5)

La librería visual del sistema se encuentra definida en `style.css` utilizando variables CSS3 puras (`:root`) y clases modulares reutilizables:

1. **Vinculación:** Incluir `<link rel="stylesheet" href="style.css">` dentro del `<head>` del documento HTML.
2. **Botones:** Combinar la clase base `.btn` con su variante semántica:
   - `.btn.btn-primary` (acciones principales)
   - `.btn.btn-secondary` (acciones auxiliares)
   - `.btn.btn-danger` (eliminación o cancelación)
3. **Formularios:** Envolver cada campo en `<div class="form-group">`, usar `.form-label` en la etiqueta y aplicar `.form-control` sobre `<input>`, `<select>` o `<textarea>`.
4. **Badges de Urgencia:** Utilizar `.badge` junto a `.badge-alta`, `.badge-media` o `.badge-baja`.
5. **Tarjetas (Cards):** Estructurar contenedores con `.card` subdivididos en `.card-header`, `.card-body` y `.card-footer`.