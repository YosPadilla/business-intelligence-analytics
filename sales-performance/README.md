# Sales Performance

**¿Qué clientes y números de parte explican el faltante frente al plan de ventas?**

## El problema

El seguimiento comercial combina ventas mensuales en dólares y un forecast semanal en unidades. Al revisar únicamente un total, un excedente de un cliente o número de parte puede compensar el faltante de otro y ocultar dónde conviene actuar.

## La solución

El informe abre con una comparación mensual de plan y real calculado. Desde ahí se puede filtrar por periodo, cliente y número de parte, revisar el ranking de faltantes y pasar al detalle semanal. La vista de calidad muestra incidencias de captura para contrastar el resultado con el estado de los datos.

![Resumen de ventas con plan, real calculado, cumplimiento y faltantes](images/overview.png)

## Cómo se usa

1. Revisar si la brecha mensual se concentra en un periodo o cliente.
2. Abrir **Clientes y artículos** para localizar los números de parte con mayor faltante.
3. Pasar a **Semanal** para comparar unidades contra el forecast y detectar cuándo apareció la diferencia.
4. Revisar **Calidad** si hay incidencias que puedan afectar la interpretación.

| Indicador | Lectura |
| --- | --- |
| Cumplimiento mensual | Real calculado en USD dividido entre el plan en USD. |
| Brecha neta | Real menos plan. Refleja la compensación entre faltantes y excedentes. |
| Faltante acumulado | Suma las diferencias positivas de plan menos real por registro. Conserva los faltantes aunque haya excedentes en otros registros. |
| Cumplimiento semanal | Unidades reales divididas entre unidades previstas para la semana. |

## Cómo está construido

- Las tablas mensual y semanal comparten dimensiones de año, cliente y artículo. Cada vista mantiene su unidad de medida.
- La proyección usa una tabla separada y distingue periodos con plan disponible, sin captura, en revisión o bloqueados.
- Power Query lee los CSV publicados en SharePoint. La interfaz y las ayudas de indicadores se presentan en español e inglés.

[Medidas DAX seleccionadas](model/measures.dax) · [Preparación y control de archivos](../docs/refresh-and-quality.md)

## Galería

[Clientes y artículos](images/customers.png) · [Seguimiento semanal](images/weekly.png) · [Calidad de datos](images/quality.png) · [Resumen filtrado](images/filtered.png)

> Escenario de demostración con datos sintéticos.

[Volver a los casos de estudio](../README.md)
