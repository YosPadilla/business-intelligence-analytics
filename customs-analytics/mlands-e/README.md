# mlandsE Analytics

**¿Qué guías aduanales requieren atención y dónde se concentra el volumen operativo?**

## El problema

El equipo puede tener guías abiertas, en proceso de despacho y pendientes de que un comprador las tome. Revisar el listado completo para ubicar esas situaciones hace difícil distinguir la carga por aduana, cliente o transportista.

## La solución

La vista de Power BI reúne los estados operativos en tarjetas y coloca el volumen en contexto con un mapa y rankings por aduana, cliente y transportista. Se puede filtrar por periodo y aduana para enfocar la revisión.

![Vista de mlandsE con tarjetas de estado, mapa y distribución de guías](images/overview.png)

## Cómo se usa

1. Revisar cuántas guías están abiertas, en despacho o pendientes por tomar.
2. Seleccionar la aduana y el periodo de interés.
3. Consultar la concentración por cliente o transportista para orientar el seguimiento.

| Indicador | Lectura |
| --- | --- |
| Total de guías | Conteo de registros de la tabla de guías en la selección. |
| Guías abiertas | Guías con estado distinto de cerrado, recibido o cancelado. |
| En despacho | Guías registradas con un estado de proceso de despacho. |
| Pendientes por tomar | Guías con estado de carga pendiente de comprador. |

## Cómo está construido

Power Query normaliza estados y campos de la lista de guías en SharePoint. La clave de aduana vincula las guías con un catálogo geográfico. El modelo también incluye una medida para identificar guías con clave de aduana que no tiene un estado asignado en el catálogo.

[Medidas DAX seleccionadas](model/measures.dax) · [Vista filtrada por aduana](images/filtered.png) · [Proyecto mlandsE](https://github.com/YosPadilla/mlandsE)

> Escenario de demostración con datos sintéticos.

[Volver a los casos de estudio](../../README.md)
