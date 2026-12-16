# Pedimentos Control

**¿Cuánto se pagó por los pedimentos de un proyecto y qué conceptos explican el importe?**

## El problema

El monto pagado por pedimentos mezcla conceptos como IVA, DTA, IGI y otros cargos. Cuando aparece un pago alto en un día, el equipo necesita ubicar el pedimento y revisar de qué se compone el total.

## La solución

El dashboard presenta el total pagado, su tendencia diaria y la distribución por concepto y proyecto. La tabla de pedimentos permite enlazar la lectura agregada con el detalle visible. La segmentación por el campo **Requerido SAT** refleja la clasificación registrada en los datos.

![Vista de pagos aduanales con tendencia diaria, desglose y detalle por pedimento](images/overview.png)

## Cómo se usa

1. Seleccionar el rango de fechas de pago y el proyecto que se quiere revisar.
2. Ubicar el día de mayor importe y comparar el IVA con el resto de los cargos.
3. Consultar los importes de los pedimentos dentro de esa selección y revisar la clasificación **Requerido SAT** cuando corresponda.

| Indicador | Lectura |
| --- | --- |
| Total pagado | Suma del campo de pago total en los registros filtrados. |
| Pedimentos | Conteo distinto del identificador de pedimento. |
| Promedio pagado | Total pagado dividido entre el número de pedimentos distintos. |
| Otros cargos | Suma de DTA, IGI, prevalidación, IVA de prevalidación, recargos y multas. |

## Cómo está construido

Power Query limpia el reporte de Excel y genera un desglose con una fila por concepto. El modelo usa tablas de pagos y de conceptos, vinculadas por separado a las dimensiones de fecha y proyecto. Esta estructura permite comparar montos agregados sin sumar dos veces el total de un pedimento al desglosar sus cargos.

[Medidas DAX seleccionadas](model/measures.dax) · [Vista filtrada por fecha y proyecto](images/filtered.png)

> Escenario de demostración con datos sintéticos.

[Volver a los casos de estudio](../../README.md)
