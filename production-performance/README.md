# Production Performance

**¿Qué modelos quedaron por debajo del plan y qué tan confiable es el registro que sustenta la comparación?**

## El problema

Una diferencia entre producción planificada y reportada puede venir de la operación o de la captura. Un acumulado junto con el detalle diario, una fecha repetida o una cantidad inválida puede alterar el indicador y cambiar la prioridad de revisión.

## La solución

El informe compara el plan con lo reportado y permite seguir la brecha por fecha, semana ISO, cliente, proceso, línea y modelo. La vista de calidad conserva los registros por revisar y los excluidos, mientras los KPI operativos se calculan con los registros clasificados como utilizables.

![Resumen de producción con plan, real reportado y desviaciones por modelo](images/overview.png)

## Cómo se usa

1. Detectar un periodo con caída de cumplimiento en el resumen o en la tendencia semanal.
2. Abrir **Clientes y modelos** para encontrar los modelos con mayor faltante y acotar la revisión por línea o proceso.
3. Revisar **Calidad** para identificar el motivo y consultar las referencias de captura disponibles antes de interpretar una desviación.

| Indicador | Lectura |
| --- | --- |
| Cumplimiento | Cantidad reportada dividida entre cantidad planificada de registros utilizables. |
| Brecha neta | Producción reportada menos planificada, en unidades. |
| Faltante y sobreproducción | Diferencias en cada dirección, acumuladas por separado. |
| Porcentaje utilizable | Registros utilizables divididos entre registros procesados en la selección. |

## Cómo está construido

- Una tabla de hechos de producción se relaciona con dimensiones de fecha, modelo y alcance operativo.
- Las medidas operativas filtran la clasificación `LAB_USABLE`. La página de auditoría distingue los registros utilizables, en revisión y excluidos.
- El informe cuenta con páginas de ayuda e interfaz en español e inglés.

[Medidas DAX seleccionadas](model/measures.dax) · [Preparación y control de archivos](../docs/refresh-and-quality.md)

## Galería

[Clientes y modelos](images/models.png) · [Seguimiento semanal](images/weekly.png) · [Calidad de datos](images/quality.png) · [Resumen filtrado](images/filtered.png)

> Escenario de demostración con datos sintéticos.

[Volver a los casos de estudio](../README.md)
