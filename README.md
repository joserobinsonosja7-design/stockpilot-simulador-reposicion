# StockPilot — simulador de reposición

Aplicación web estática para explorar necesidades de reposición con datos ficticios. No necesita instalar dependencias ni configurar un backend.

## Ejecutar

- Abre `index.html` en un navegador moderno; o
- Desde la carpeta del proyecto, ejecuta `python -m http.server 8000` y abre <http://localhost:8000>.

## Probar con los datos de ejemplo

En la aplicación, elige **Cargar datos**, selecciona `data/inventario-ejemplo.csv` e importa el catálogo. También puedes iniciar con el catálogo de demostración que ya aparece al abrir la página.

El CSV usa estas columnas:

| Columna | Obligatoria | Descripción |
|---|---:|---|
| `sku` | Sí | Código único del producto |
| `nombre` | Sí | Nombre del producto |
| `categoria` | No | Categoría |
| `stock` | Sí | Unidades disponibles actualmente |
| `demanda_diaria` | Sí | Unidades promedio vendidas por día |
| `plazo_dias` | Sí | Días que demora la reposición |
| `stock_seguridad` | No | Reserva de seguridad en unidades |
| `costo_unitario` | No | Costo referencial por unidad en PEN |
| `en_camino` | No | Unidades ya solicitadas al proveedor |

## Regla de cálculo

`stock objetivo = demanda diaria × (plazo de entrega + horizonte de cobertura) + stock de seguridad`

`cantidad sugerida = máximo(0, stock objetivo − stock actual − unidades en camino)`

El horizonte inicial es de 14 días y se puede cambiar al ejecutar la simulación. Las estimaciones son orientativas: revisa los datos y las restricciones del proveedor antes de realizar compras reales.

## Funciones

- Revisar indicadores, cobertura por categoría y productos prioritarios.
- Buscar y filtrar por estado y categoría.
- Agregar productos manualmente o importar un catálogo CSV.
- Validar columnas, cantidades y códigos repetidos al importar.
- Exportar el plan calculado como CSV.

La aplicación funciona enteramente en el navegador. Los cambios manuales viven en la sesión actual; no se guardan en un servidor.

## Privacidad y seguridad

Este repositorio no necesita contraseñas ni claves de API. No incluyas datos reales de clientes, proveedores o ventas en el CSV de ejemplo ni en capturas públicas.

## Publicación

El sitio se puede servir con GitHub Pages desde la raíz de la rama `main`. Al habilitar Pages, la URL tendrá el formato `https://<usuario>.github.io/<repositorio>/`.

## Licencia

Sin licencia de redistribución asignada por ahora. Consulta al autor antes de reutilizar el código fuera de esta evaluación.
