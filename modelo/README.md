# Metro de Medellín: pasajeros perdidos en 2020

Libro de Excel: `Metro_pasajeros_perdidos_2020.xlsx`

## Objetivo

Estimar cuántos pasajeros perdió la **Línea A** del Metro de Medellín en 2020. Para eso se usa la tendencia de 2011 a 2019 como modelo de lo que *debería* haber pasado si no hubiera ocurrido nada, y se compara con el total real de 2020.

## Datos de origen

- **Archivo:** `metro_pasajeros_mensual.csv` (1.283 filas, de enero de 2011 a diciembre de 2020)
- **Columnas:** `fecha`, `anio`, `mes`, `linea`, `tipo`, `pasajeros`
- **Líneas incluidas (14):** Línea A, B, H, J, K, L (Arví), Tranvía de Ayacucho, Líneas 1 y 2 de buses y Cuencas 3, 5, 6, 7 y 9.

## Hojas del libro

| Hoja | Contenido |
|---|---|
| **Tabla dinámica** | Total de pasajeros por año (2011–2020) filtrado por línea, con una verificación del total de 2019. |
| **Modelo** | Totales de 2011 a 2019, pronóstico de 2020 con `TENDENCIA`, total real de 2020, pasajeros perdidos y gráfico de columnas con línea de tendencia. |
| **Mensual 2019 vs 2020** | Pasajeros por mes en 2019 y 2020, % de cambio de cada mes y cálculo automático del peor mes. |
| **Datos** | El CSV completo, con filtros y la primera fila fija. |

## Cómo usarlo

- **Cambiar de línea:** escribe otro nombre de línea en `Tabla dinámica!B1` (por ejemplo, `Línea B`). Todo el libro se recalcula, incluido el análisis mensual. El nombre debe ser exactamente igual al de la columna `linea` de la hoja **Datos**.
- **Celdas clave:** están resaltadas en amarillo claro.
- **Colores de texto:** azul para valores escritos a mano, verde para enlaces a otra hoja y negro para fórmulas.

## Metodología

1. **Agregación:** `SUMIFS` sobre la hoja **Datos** por año y línea.
2. **Verificación:** el total de 2019 de la Línea A debe ser 165.708.995.
3. **Modelo:** regresión lineal sobre los totales anuales de 2011 a 2019:
   `=TENDENCIA(B2:B10;A2:A10;A11)`. En Excel en inglés aparece como `TREND`.
4. **Pasajeros perdidos:** `=Esperado − Real` (`=C11-D11`).
5. **Cambio mensual:** `=(2020−2019)/2019` para cada mes.

## Resultados (Línea A)

| Indicador | Valor |
|---|---|
| Total 2019 (verificación) | 165.708.995 ✔ |
| Esperado 2020 (tendencia) | 183.768.552 |
| Real 2020 | 87.497.406 |
| **Pasajeros perdidos** | **96.271.146** |
| Caída frente a lo esperado | 52,4 % |
| Caída frente a 2019 | −47,2 % |
| **Peor mes** | **Abril: −84,7 %** (1.971.885 contra 12.871.922) |

**Lectura:** enero (+4,5 %) y febrero (+7,0 %) de 2020 todavía superaban a 2019. La caída empieza en marzo (−34,1 %) y toca fondo en abril, cuando empezó la cuarentena por COVID-19. Después la demanda se recupera poco a poco, y en diciembre todavía estaba 16,9 % por debajo de 2019.
