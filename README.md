# Pipeline Preventa — Tablero Kanban (`v1.2`)

Herramienta web autocontenida para gestionar el flujo completo de proyectos de preventa e ingeniería (desde recepción de documentos hasta el envío de la oferta al cliente), con seguimiento por subsistemas técnicos, prioridades, bloqueos y bitácora cronológica.

## Descripción

Permite visualizar todos los proyectos en un tablero Kanban de 8 etapas, controlar fechas límite, filtrar rápidamente por prioridad, vencimiento, bloqueos o tecnología (`Audio`, `BMS`, `CCTV`, `Acceso`, `Incendios`, `Redes`), copiar resúmenes ejecutivos de estado en un clic, duplicar proyectos, exportar reportes a Excel/CSV y respaldar datos localmente o mediante Firebase Realtime Database.

## Requisitos e Instalación

- **Dependencias:** Ninguna. Aplicación 100% autocontenida en HTML/CSS/JavaScript puro.
- **Compatibilidad:** Cualquier navegador moderno en escritorio (Chrome, Edge, Firefox, Brave).
- **Instalación:**
  1. Descarga el archivo `index.html`.
  2. Ábrelo directamente haciendo doble clic (o alójalo en GitHub Pages).

## Cómo usar

1. **Primer uso:** Al abrir la herramienta por primera vez sin datos guardados, se generan automáticamente **5 casos de prueba ficticios** con fechas relativas al día actual para demostrar todas las funciones del tablero.
2. **Mover proyectos:** Arrastra y suelta tarjetas entre columnas o usa las flechas rápidas (`←` / `→`) en la parte inferior de cada tarjeta.
3. **Editar, duplicar y agregar bitácora:** Haz clic sobre cualquier tarjeta para modificar datos, marcar bloqueos, actualizar estados de subsistemas (`BOM`, `Cotizando`, `REQ`, `Listo`), registrar notas diarias o usar **📋 Duplicar** para clonar el proyecto hacia `1. Carpeta/Docs`.
4. **Prioridad rápida:** Haz clic sobre la etiqueta de prioridad en la tarjeta (`🔥 Alta`, `🟡 Media`, `⚪ Baja`) para rotarla sin abrir el modal.
5. **Resumen rápido (`📤 Resumen`):** Copia al portapapeles un resumen ordenado de los proyectos activos (prioridad, etapa, vencimiento, bloqueos y última nota) listo para pegar en Teams, WhatsApp o correo.
6. **Ocultar columna Enviadas (`👁️ Ocultar Enviadas`):** Alterna la visibilidad de la columna `8. Enviada` para enfocar el tablero solo en proyectos en curso.
7. **Respaldo y datos de prueba (`💾 Respaldo`):**
   - Descarga o restaura copias en formato `.json`.
   - Usa **🧪 Cargar casos de prueba** para regenerar los ejemplos en cualquier momento o **🗑️ Vaciar tablero** para iniciar desde cero.
8. **Reporte Excel (`📊 Excel`):** Descarga un archivo `.csv` compatible con Microsoft Excel (codificación UTF-8 con BOM).
9. **Sincronización en la nube (`☁️ Local`):** Opcionalmente, ingresa la URL de tu **Firebase Realtime Database** para sincronizar entre dispositivos.

## Historial de Versiones (Changelog)

- **`v1.2`** *(2026-12-08)*
  - Se agregó el botón **📋 Duplicar** en el modal de edición para clonar proyectos hacia `1. Carpeta/Docs`.
  - Se agregó el botón **📤 Resumen** en la barra superior para copiar un resumen ejecutivo de proyectos activos al portapapeles.
  - Se agregó el botón **👁️ Ocultar Enviadas** en la barra de herramientas para ocultar/mostrar la columna `8. Enviada` con ajuste automático de columnas.
- **`v1.1`** *(2026-12-08)*
  - Se eliminaron los proyectos reales precargados y se reemplazaron por un generador dinámico de casos de prueba ficticios (`generateDemoProjects()`) con fechas relativas al día actual.
  - Se agregó el indicador de versión (`v1.1`) en la barra superior y título de la aplicación.
  - Se añadieron las opciones **🧪 Cargar casos de prueba** y **🗑️ Vaciar tablero** dentro del modal de Respaldo.
- **`v1.0`**
  - Versión inicial del tablero Kanban de 8 etapas con arrastrar/soltar, KPIs, filtros por estado y tecnología, bitácora por proyecto, exportación CSV, respaldo JSON y sincronización opcional con Firebase.
