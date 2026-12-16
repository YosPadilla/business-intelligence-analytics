# Actualización y calidad de datos

Sales Performance y Production Performance convierten insumos operativos en archivos que Power BI puede leer y validar. El informe puede mostrar el desempeño junto con las excepciones que requieren revisión.

## Flujo de trabajo

| Etapa | Ventas | Producción |
| --- | --- | --- |
| Captura | Planeación comercial y resultados semanales en Excel. | Cantidades planificadas y reportadas en Excel. |
| Preparación | Python valida la estructura e identifica incidencias. Las salidas mantienen separadas las cifras mensuales, semanales y de proyección. | Python concilia el detalle diario y clasifica registros utilizables, en revisión y excluidos. |
| Entrega a Power BI | Power Query localiza los CSV esperados en SharePoint, valida su presencia única y asigna tipos de datos. | Power Query carga la salida clasificada para mantener el detalle de auditoría y los indicadores operativos en el modelo. |
| Revisión | La página de calidad permite ubicar incidencias por periodo, cliente y tipo. | La página de calidad indica qué registros requieren revisión y documenta motivos como fechas repetidas o cantidades inválidas. |

## Ejemplo de validación en Power Query

Esta adaptación de la comprobación de archivos aplica a una tabla de SharePoint que contenga las columnas `Folder Path`, `Name` y `Content`. Las variables representan los valores del entorno donde se use.

```powerquery
let
    Archivos = SharePoint.Files(Sitio, [ApiVersion = 15]),
    Coincidencias = Table.SelectRows(
        Archivos,
        each [Folder Path] = Carpeta and [Name] = NombreCSV
    ),
    Contenido =
        if Table.RowCount(Coincidencias) = 1 then
            Coincidencias{0}[Content]
        else
            error "Se esperaba exactamente un CSV en la carpeta de salida.",
    Datos = Csv.Document(Contenido, [Delimiter = ",", Encoding = 65001]),
    Encabezados = Table.PromoteHeaders(Datos, [PromoteAllScalars = true])
in
    Encabezados
```

La comprobación hace visible una salida ausente o ambigua antes de actualizar los indicadores. En el informe de producción, las medidas de plan y real agregan únicamente los registros utilizables. La vista de calidad presenta el universo procesado junto con su clasificación.

[Volver a los casos de estudio](../README.md)
