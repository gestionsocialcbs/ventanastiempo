# Calendario de ocupación por fecha y hora

Página interactiva para consultar la disponibilidad de las instalaciones deportivas durante 2027, por fecha y por hora.

## Uso

Abre `index.html` en el navegador o publícalo con GitHub Pages. La página es autocontenida: los datos y los logos van incluidos en el archivo. Las bibliotecas (React, htm y ExcelJS) se cargan desde CDN, por lo que se necesita conexión a internet.

## Funciones

- Filtros en cascada: OOAD, UOPSI e Instalación.
- Vista por mes o del año completo, con horas de 06:00 a 22:00.
- Casillas para mostrar solo las ventanas objetivo o solo las horas programadas.
- Estados por hora: ventanas fijas (de 8:00 a 10:00, de 13:00 a 15:00 y de 19:00 a 21:00, lunes a viernes), ocupada y con disponibilidad.
- Detalle de los grupos programados al pasar el cursor por cada celda.
- Selector «Cuadro»: «Por hora» muestra las 16 horas de cada día; «Por día» muestra los meses en filas y los días en columnas con las horas ocupadas de cada día.
- Tabla «Horas ocupadas por día»: día de la semana, fecha y horas ocupadas por instalación; solo incluye los días y las instalaciones con al menos un grupo programado.
- Al costado de la tabla, «Actividades y grupos programados» lista todos los grupos de la selección en el periodo (actividad, instalación, horario, días y vigencia); al seleccionar una fecha se resaltan los grupos que se imparten ese día.
- Días festivos 2027 marcados con encabezado verde oscuro: 1 ene, 1 feb, 15, 25, 26 y 27 mar, 1 y 10 may, 15 y 16 sep, 15 nov y 25 dic. Se bloquean completos: no cuentan como horas ocupadas, ventanas fijas ni horas con disponibilidad.
- Descarga del reporte en Excel (cuadrícula a colores y lista de grupos programados).

## Fuente

Reportes del Programa Anual de Actividades 2027 del Sistema de Información de Prestaciones Sociales Institucionales. Fecha de consulta: 14 de diciembre de 2026.

## Reporte general en PDF

[Reporte general de ocupación 2027](reporte-general-ocupacion-2027.pdf): resumen general, por OOAD, por UOPSI y una página por instalación, de enero a diciembre de 2027.
