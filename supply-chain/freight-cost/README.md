# Freight Cost

**¿Qué clientes, transportistas y conceptos explican el gasto logístico de un periodo?**

## El problema

Un total mensual de gasto indica cuánto se registró. Para investigar la variación se necesita el detalle de cliente, cuenta de gasto, tipo de operación y transportista. También conviene distinguir el gasto total de la parte clasificada como entrada o salida.

## La solución

El informe conecta una tendencia mensual con vistas por cliente, tipo de gasto y transportista. Los filtros de mes, cuenta y operación permiten aislar un segmento y revisar de qué se compone su gasto.

![Resumen de gasto con tendencia mensual y cortes por cliente, concepto y transportista](images/overview.png)

## Cómo se usa

1. Localizar un cambio en la tendencia mensual.
2. Acotar la selección por mes, operación o cuenta de gasto.
3. Comparar la concentración por cliente y transportista, y revisar cuánto del flujo corresponde a entradas y salidas.

| Indicador | Lectura |
| --- | --- |
| Gasto total | Suma del importe en moneda local de las transacciones filtradas. |
| Entrada y salida | Sumas de los importes clasificados en cada flujo. |
| Participación de entrada o salida | Importe de ese flujo dividido entre la suma de ambos flujos. |
| Transacciones | Conteo de registros que conforman la selección. |

## Cómo está construido

- Power Query limpia los campos de Excel y genera una tabla de conceptos mediante la transformación de columnas de gasto a filas.
- `FactProductionCost` conserva el detalle de transacciones y se relaciona con fecha, cliente, cuenta y tipo de operación. La tabla de conceptos se vincula al detalle por identificador de fila.
- El cálculo de gasto total se realiza sobre la tabla de transacciones. El desglose por concepto usa la tabla de conceptos en su propio nivel de detalle.

[Medidas DAX seleccionadas](model/measures.dax) · [Vista filtrada por periodo y operación](images/filtered.png)

> Escenario de demostración con datos sintéticos.

[Volver a los casos de estudio](../../README.md)
