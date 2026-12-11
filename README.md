# Mi Balance — primera versión funcional

## Cómo abrir
- Descomprimí el ZIP.
- Para probar en computadora, abrí `index.html`.
- Para instalar como PWA en Android y habilitar el modo offline, publicá la carpeta en un hosting HTTPS (por ejemplo GitHub Pages) y abrí la URL en Chrome. Elegí "Agregar a pantalla principal" o "Instalar aplicación".
- El service worker requiere HTTPS o localhost. Al abrir el HTML como archivo local, el registro, almacenamiento y exportación funcionan, pero no la instalación PWA/offline cache.

## Cambios v10.6
- En Alimentación se pueden sumar **varias recetas en una misma comida** (por ejemplo Mbeju + Huevo revuelto). Cada receta se elige con un buscador, tiene su cantidad de porciones y se puede quitar. La comida suma las calorías y los macros de todas, junta los ingredientes (escalados por porción) y arma el nombre con "+". Todo se puede seguir editando a mano; si una receta no tiene valores nutricionales, avisa y no la suma.
- Al editar una comida, las recetas elegidas se recuperan y se pueden cambiar. Las comidas viejas con una sola receta siguen funcionando.
- En la pestaña Recetas hay un buscador que filtra por nombre, tipo o ingrediente (ignora mayúsculas y tildes).
- En Entrenamiento → Ocasional, los ejercicios se muestran en pestañas desplegables por grupo muscular, igual que al armar una rutina. La lista de "ejercicio suelto" también está agrupada por grupo muscular.

## Cambios v10.5
- Al armar una receta, los ingredientes de la biblioteca se eligen desde pestañas desplegables por tipo de alimento (Carnes, Verduras, Frutas, etc.). Tocás un ingrediente y se suma a la receta con su unidad habitual; los ya sumados aparecen marcados con ✓ y se abren sus tipos. Sigue existiendo "+ Escribir otro ingrediente" para los que no están en la biblioteca.
- Una receta nueva ya no empieza con una fila de ingrediente vacía.
- La lista de Ingredientes de la biblioteca se muestra agrupada por tipo, en pestañas desplegables con la cantidad de ingredientes de cada una. El buscador filtra dentro de los tipos y abre los que tienen coincidencias.
- Los tipos se ordenan alfabéticamente, con "Otros" y "Sin tipo" al final.

## Cambios v10.4
- Al armar una rutina, los ejercicios se agrupan en pestañas desplegables por grupo muscular (Abdomen, Brazos, Core, Cuerpo completo, Espalda, Glúteos y cadera, Hombros, Movilidad, Pecho, Piernas). Los ejercicios sin grupo muscular van a "Grupo muscular no informado". Si el grupo muscular no coincide con ninguno de esos, se crea un grupo con el primer término que escribiste.
- Cada grupo muestra cuántos ejercicios tiene y cuántos elegiste, y se abre solo si ya hay ejercicios elegidos (por ejemplo, al editar una rutina).
- Cada ejercicio muestra su nivel (si la descripción empieza con "Nivel inicial/intermedio/avanzado") y su grupo muscular completo.

## Correcciones v10.3
- La fecha de hoy usa la hora local del dispositivo (antes usaba UTC y, después de las 21 h en Argentina, registraba en el día siguiente).
- Editar una comida carga también ingredientes, receta y fecha, funciona desde Inicio y tiene botón para cancelar.
- Se pueden eliminar comidas, entrenamientos y mediciones.
- Al elegir una receta se completan sus valores nutricionales. Los ingredientes ya no son obligatorios al registrar una comida.
- Los valores cargados a mano quedan protegidos: el análisis de ChatGPT pregunta antes de sobrescribirlos, y los valores faltantes ya no se convierten en 0.
- La restauración de copias valida el archivo y descarga un respaldo previo de tus datos actuales.
- Si los datos guardados no se pueden leer, se conserva una copia en vez de pisarlos.
- El gráfico de peso muestra las últimas 8 mediciones por fecha y ajusta la escala al rango real.
- Una medición con fecha anterior ya no cambia el peso de referencia del perfil.
- Se escapan más campos antes de mostrarlos para evitar HTML inyectado desde archivos importados.
- Se agregaron íconos para poder instalar la app y se actualizó el nombre de caché.

## Cambios de interfaz v10.2
- Se corrigió la actualización de la PWA: cambia el nombre de caché y el service worker toma la versión publicada de `index.html` antes de recurrir a la copia offline.
- La activación elimina cachés anteriores de Mi Balance y toma control de las pestañas abiertas.

## Cambios de interfaz v10.1
- En Recetas, Ingredientes, Ejercicios y Rutinas, el formulario de alta queda dentro de un desplegable al comienzo de la sección.
- Cada elemento de biblioteca se muestra en una lista compacta con un botón de ojo para desplegar toda su información.
- Las acciones Editar y Eliminar están dentro del menú de tres puntos.
- Al entrar en modo edición, el formulario se abre automáticamente.
- Se conserva el almacenamiento local `mibalance-db` para mantener los datos existentes.

## Funcionalidades incluidas
- Registro diario de comidas por categoría, horario, descripción y macros.
- Biblioteca de recetas con ingredientes, preparación, porciones y valores opcionales.
- Registro de entrenamiento mediante rutinas guardadas o ejercicios sueltos. Las rutinas admiten tipos personalizados que quedan guardados, modalidad de medición (fuerza S/R/P, km/tiempo o lúdico), edición de rutinas y configuración de series, repeticiones por serie y peso opcional para cada ejercicio. Al registrar rutinas de km/tiempo aparecen campos separados para kilómetros y minutos. Los ejercicios nuevos pueden guardarse en la biblioteca desde el registro de entrenamiento.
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
- La gestión avanzada de versiones, comparativas semanales/mensuales, Las rutinas guardan la prescripción de series, repeticiones y carga por ejercicio; el registro de la sesión conserva esos parámetros planificados junto con los datos de la actividad.
- Para preservar datos, realizá backups periódicos desde Mi perfil.

No usar estimaciones como diagnóstico ni como sustituto de asesoramiento médico/nutricional profesional.


## Versión 5.0
En Entrenamiento > Entrenamiento, el selector de rutina incluye ahora **Ocasional (sin guardar rutina)**. Al elegirlo se puede seleccionar un tipo y una medición. Para Km/tiempo aparecen los campos de distancia y duración; para Fuerza aparecen los ejercicios de la biblioteca con series, repeticiones y peso realizado; para Lúdico se utiliza la descripción. La actividad ocasional queda guardada en el historial sin crear una rutina permanente.


## Versión 9.0 — Intercambio de bibliotecas con ChatGPT
- Desde Mi perfil > Intercambio de bibliotecas con ChatGPT se puede exportar solo ejercicios, solo ingredientes, recetas con ingredientes, rutinas con ejercicios o toda la biblioteca.
- El botón Copiar instrucción para ChatGPT copia una consigna junto con el inventario actual para comparar y evitar duplicados.
- La importación es incremental: agrega elementos nuevos y solicita confirmación antes de actualizar coincidencias por ID o nombre normalizado. No reemplaza comidas ni actividades históricas.
- La copia de seguridad completa incluye también perfil, registros diarios, mediciones e historial; restaurarla reemplaza los datos locales previa confirmación.
- Los JSON de biblioteca usan schemaVersion 2.0.0 y exportType específico.


## Versión 10.0 — Intercambio independiente por sección
- Ingredientes, recetas, ejercicios y rutinas tienen botones propios para copiar, descargar, copiar instrucción e importar.
- JSON de biblioteca con `fileType: mi_balance_library`, `libraryType` específico y `schemaVersion: 3.0.0`.
- Nombres: `MB_INGREDIENTES_BIBLIOTECA_v10.json`, `MB_RECETAS_BIBLIOTECA_v10.json`, `MB_EJERCICIOS_BIBLIOTECA_v10.json`, `MB_RUTINAS_BIBLIOTECA_v10.json`.
- Importación validada por sección; rechaza informes diarios y bibliotecas de otro tipo.
- Ingredientes admiten valores nutricionales por base declarada (g, ml o unidad), fuente y calidad del dato.
- Recetas incluyen ingredientes; rutinas incluyen ejercicios para preservar vínculos.
- La importación incremental conserva registros históricos y pide confirmación antes de actualizar coincidencias.
- Se mantiene `mibalance-db` en localStorage.


## Instalación v10.2 (actualización desde una versión anterior)
- Reemplazá en la raíz del repositorio los tres archivos: `index.html`, `sw.js` y `manifest.webmanifest`.
- No borres el almacenamiento del sitio ni los datos de Chrome: la biblioteca sigue guardada en `localStorage` bajo `mibalance-db`.
- Después de publicar, cerrá completamente la PWA y abrí la URL de GitHub Pages en Chrome. Recargá una vez y luego volvé a abrir la aplicación instalada.
