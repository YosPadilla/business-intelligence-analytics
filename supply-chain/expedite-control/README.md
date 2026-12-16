# Expedite Control

**¿Dónde se concentra el costo de los fletes extraordinarios y qué embarques requieren seguimiento?**

## El problema

En un flete urgente importa conocer el costo y también saber si se cuenta con un número de rastreo y si se registró la factura. Sin una vista común, logística y finanzas pueden revisar el mismo embarque con criterios distintos.

## La solución

El dashboard reúne tres elementos para la misma selección de mes y proyecto. Muestra el gasto por semana y transportista, el estado de facturación y la disponibilidad de rastreo. Presenta montos USD y MXN en tarjetas separadas.

![Vista general de fletes extraordinarios con costos, facturación y rastreo](images/overview.png)

## Cómo se usa

1. Seleccionar un mes y un proyecto.
2. Identificar la semana y el transportista con mayor costo en USD.
3. Revisar el porcentaje sin facturar y los registros sin rastreo para decidir si el siguiente paso es validar documentación con finanzas o confirmar el seguimiento con logística.

| Indicador | Lectura |
| --- | --- |
| Total de expedites | Conteo de registros en la selección. |
| Costo en USD y MXN | Importes filtrados por moneda de origen. |
| Porcentaje sin facturar | Registros clasificados como `NOT INVOICED` sobre el total de expedites. |
| Rastreo faltante | Registros clasificados como `MISSING TRACKING`. |

## Cómo está construido

Power Query extrae la tabla de Excel, limpia encabezados y normaliza campos de fecha, importe y moneda. El modelo usa DAX para aplicar los filtros de facturación y rastreo sobre el mismo conteo base.

El indicador de costo promedio equivalente utiliza una tasa fija en el modelo de demostración. Sirve para ilustrar una comparación y requeriría una tasa por fecha para una aplicación financiera.

[Medidas DAX seleccionadas](model/measures.dax) · [Vista filtrada por mes y proyecto](images/filtered.png)

> Escenario de demostración con datos sintéticos.

[Volver a los casos de estudio](../../README.md)
