# Mi Balance — primera versión funcional

## Cómo abrir
- Descomprimí el ZIP.
- Para probar en computadora, abrí `index.html`.
- Para instalar como PWA en Android y habilitar el modo offline, publicá la carpeta en un hosting HTTPS (por ejemplo GitHub Pages) y abrí la URL en Chrome. Elegí "Agregar a pantalla principal" o "Instalar aplicación".
- El service worker requiere HTTPS o localhost. Al abrir el HTML como archivo local, el registro, almacenamiento y exportación funcionan, pero no la instalación PWA/offline cache.

## Funcionalidades incluidas
- Registro diario de comidas por categoría, horario, descripción y macros.
- Biblioteca de recetas con ingredientes, preparación, porciones y valores opcionales.
- Registro de fuerza, bicicleta, rollers, caminata y otras actividades; ejercicios y rutinas personalizadas.
- Perfil editable con los datos iniciales solicitados.
- Balance diario estimado, historial de peso y mediciones.
- Exportación JSON diaria, copia al portapapeles y backup completo.
- Importación de análisis ChatGPT por ID, sin asociar IDs desconocidos y conservando datos originales.
- Importación incremental de recetas, ejercicios y rutinas, sin borrar elementos no incluidos.
- Persistencia local en el navegador.

## Esquema de importación de análisis esperado
{
  "schemaVersion":"1.0.0",
  "exportType":"daily_report_analysis",
  "date":"2026-12-01",
  "source":"ChatGPT",
  "meals":[{"id":"ID_ORIGINAL","calories":450,"protein":25,"carbs":40,"fat":15,"confidence":"media","notes":"..."}],
  "activities":[{"id":"ID_ORIGINAL","caloriesBurned":300,"confidence":"media","notes":"..."}]
}

## Limitaciones de esta versión
- Los datos se guardan en el almacenamiento local del navegador/dispositivo; no hay sincronización entre dispositivos ni cifrado de extremo a extremo.
- El gasto energético es una aproximación general (Mifflin-St Jeor con factor fijo 1,35 más actividad registrada); no es una medición fisiológica.
- El informe diario exporta el registro con estructura `daily_log`; ChatGPT debe devolver el formato `daily_report_analysis` documentado arriba.
- La gestión avanzada de versiones, comparativas semanales/mensuales, editor completo de rutinas con series/repeticiones por ejercicio y conflictos de sincronización quedan preparados conceptualmente, pero necesitan una iteración posterior.
- Para preservar datos, realizá backups periódicos desde Mi perfil.

No usar estimaciones como diagnóstico ni como sustituto de asesoramiento médico/nutricional profesional.
