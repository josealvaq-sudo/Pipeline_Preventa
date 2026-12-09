# Pipeline Preventa — Kanban (`v1.3`)

## Descripción
Herramienta web autocontenida para escritorio enfocada en el seguimiento visual de proyectos de preventa y entrenamientos técnicos a lo largo de 8 etapas en formato Kanban. Permite gestionar prioridades, fechas límite, subsistemas tecnológicos (`Audio`, `BMS`, `CCTV`, `Acceso`, `Incendios`, `Redes`), bloqueos con proveedores y bitácora cronológica, con persistencia local y sincronización opcional con Firebase Realtime Database.

## Requisitos e Instalación
- **Requisitos:** Navegador web moderno en escritorio (Chrome, Edge, Firefox o Safari). No requiere Python, servidores ni librerías externas.
- **Instalación:** Descarga el archivo `index.html` o clona el repositorio y ábrelo directamente haciendo doble clic.

## Cómo usar
1. **Crear elementos:**
   - Haz clic en **`+ Nuevo Proyecto`** para registrar una oportunidad o proyecto regular.
   - Haz clic en **`🎓 + Entrenamiento`** para agregar entrenamientos (se muestran en color violeta y con etiqueta distintiva en el tablero).
2. **Mover tarjetas:** Arrastra y suelta tarjetas entre las 8 columnas o usa las flechas `←` / `→` en la parte inferior de cada tarjeta.
3. **Editar y bitácora:** Haz clic en cualquier tarjeta para editar su tipo (`Proyecto` / `Entrenamiento`), subsistemas, estado de bloqueo o agregar notas rápidas en la bitácora.
4. **Filtrar y buscar:** Usa el buscador, los filtros rápidos (`🔥 Alta Prioridad`, `⏰ Vencen ≤3d`, `⛔ Detenidos`, `🎓 Entrenamientos`), los filtros por tecnología o el botón `👁️ Ocultar Enviadas`.
5. **Respaldar y reportar:**
   - **`📤 Resumen`:** Copia al portapapeles un resumen ejecutivo listo para enviar por correo o chat.
   - **`📊 Excel`:** Exporta un archivo `.csv` compatible con Excel.
   - **`💾 Respaldo`:** Exporta/importa un archivo `.json` o carga casos de prueba.
   - **`☁️ Local / 🟢 Nube`:** Configura una URL de Firebase Realtime Database para sincronizar entre dispositivos.

## Historial de Versiones (Changelog)
- **`v1.3` (2026-12-09):**
  - Se agregó el botón **`🎓 + Entrenamiento`** en la barra superior y selector de tipo (`Proyecto` / `Entrenamiento`) dentro del modal.
  - Se añadió diferenciación visual en color violeta y etiqueta `🎓 Entrenamiento` para tarjetas de entrenamiento.
  - Se incorporó el indicador `🎓 Entren.` en la barra de KPIs, filtro rápido `🎓 Entrenamientos`, identificación en el resumen ejecutivo y columna `Tipo` en la exportación CSV.
- **`v1.2`:**
  - Tablero Kanban de 8 etapas con prioridades, subsistemas por tecnología, bloqueos, bitácora cronológica, resumen ejecutivo, exportación CSV/JSON, casos de prueba y sincronización opcional con Firebase.