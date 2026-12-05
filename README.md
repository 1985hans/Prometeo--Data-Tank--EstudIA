# 🦈 [PROMETEO] · Data Tank Medellín

> ✏️ **Instrucciones:** este README es la cara de su proyecto. Reemplacen todo lo que está entre [corchetes]. Para editar: clic en el lápiz ✏️ arriba a la derecha › escriban › **Commit changes**. Borren este recuadro cuando terminen.

**Encargo:** [Metro]
**Equipo:** [@Anderaguilar (Capitán del repo) · @Anderaguilar (Domador de la IA) · @Potes29 (Analista) · @AlejandroMO14 (Anfitrión)]
**Taller:** Data Tank · EstudIA · Universidad EAFIT · 5 de diciembre de 2026



## ❓ La pregunta

# Metro de Medellín: respuestas a las tres preguntas

**Fuente:** `metro_pasajeros_mensual.csv` (enero de 2011 a diciembre de 2020, 14 líneas, 5 tipos de transporte). Los cálculos se hicieron por línea y por tipo.

---

## 1. ¿Cómo cayó la demanda por la pandemia y cuánto se había recuperado a noviembre de 2020?

El sistema pasó de **23,4 millones** de pasajeros en febrero a **3,6 millones** en abril, una caída de **−85 %**. En noviembre iba en **13,1 millones**, que es el **56 %** de febrero y el **55 %** de noviembre de 2019. En otras palabras, llegó más o menos a la mitad.

La caída fue casi igual en todos los modos (entre −81 % y −86 %). Lo que cambió fue la recuperación:

| Modo | Caída feb → abr | Nov 2020 como % de feb |
|---|---|---|
| Buses integrados | −82 % | **65 %** |
| Metroplús | −82 % | 54 % |
| Tranvía | −84 % | 54 % |
| Metro | **−86 %** | 56 % |
| Metrocable | −81 % | **38 %** |

- **Buses integrados:** fue el modo que más se recuperó. Cuenca 6 llegó al 73 % de febrero.
- **Metro:** fue el que más cayó. La Línea B bajó −88 % y solo volvió al 52 %.
- **Metrocable:** quedó último, pero con una salvedad. En octubre iba en 61 % y en noviembre las líneas J y K cayeron a la mitad de un mes a otro. Puede ser un cierre o mantenimiento, o un problema en los datos.
- **Línea L (Arví):** tuvo **cero pasajeros** en abril, así que estuvo cerrada.

---

## 2. ¿Qué líneas o modos crecieron más entre 2011 y 2019?

Hay que tener cuidado con el primer año de cada línea, porque casi siempre es un año de arranque. Por ejemplo, la Línea 1 de buses solo tuvo 146.000 pasajeros en 2011. Por eso se usa 2012 como base para las líneas antiguas.

**Líneas que existían desde 2011 (crecimiento de 2012 a 2019):**

| Línea | Crecimiento |
|---|---|
| Línea 1 de buses (Metroplús) | **+145 %** |
| Línea J (Metrocable) | +58 % |
| Línea K (Metrocable) | +27 % |
| Línea A (Metro) | +20 % |
| Línea B (Metro) | +12 % |
| Línea L (Arví) | +8 % |

**Todas las líneas en un periodo común (2017 a 2019):** las que llegaron después son las que más crecieron. El Tranvía subió **+39 %**, la Línea H **+27 %** y la Cuenca 6 **+26 %**. En cambio, la **Línea A (−6 %) y la Línea B (−14 %) ya estaban bajando**: las dos tocaron su máximo en 2017.

Lo más importante es cómo cambió el reparto del sistema. Entre 2011 y 2019 el total creció **+67 %** (de 170 a 283 millones de pasajeros al año), pero el Metro solo creció +21 %. Por eso su participación bajó del **94 % al 68 %**. El crecimiento vino de los buses integrados, que pasaron de 0 a 37 millones, del Metroplús, que llegó a 29 millones, y del Tranvía, con 10 millones.

---

## 3. ¿Hay estacionalidad?

Sí hay estacionalidad, pero es suave: más o menos ±7 % alrededor del promedio. Para medirla se usaron 2017 a 2019, que son los años en que todas las líneas operaron los 12 meses.

- **Enero es el mes más bajo** en todo el sistema (8 % menos que el promedio) y en todos los años. En la Línea A se repite cada año desde 2011.
- **Junio es el segundo más bajo** (−6 %).
- **Agosto y octubre son los más altos** (+6 % a +7 %).
- **Febrero** parece bajo, pero es porque tiene menos días. Si se mide por pasajeros al día, queda por encima del promedio.

El patrón **sí cambia según el tipo de línea**, sobre todo en diciembre:

| Modo | Enero | Diciembre |
|---|---|---|
| Buses integrados | −15 % | −4 % |
| Tranvía | −16 % | +7 % |
| Metro | −7 % | +4 % |
| Metrocable | +4 % | **+13 %** |
| **Línea L (Arví)** | **+55 %** | **+35 %** |

- **Buses de alimentación y Metroplús:** pierden pasajeros en vacaciones porque dependen de los viajes al trabajo y al estudio.
- **Metro y Metrocable:** suben en diciembre, probablemente por los paseos de fin de año, como los alumbrados.
- **Arví:** tiene el patrón al revés, de turismo. Sube en enero, diciembre y en las vacaciones de mitad de año, y es más bajo en febrero, mayo y septiembre.

---

## Alertas en los datos

- **Diciembre de 2020 solo tiene la Línea A.** Las demás líneas no tienen datos de ese mes. Por eso el "total" de diciembre (12,7 millones) no sirve para comparar.
- **La Línea A en diciembre de 2020 parece rara.** Sube de 7,8 a 12,7 millones en un solo mes, lo que la deja apenas 17 % por debajo de diciembre de 2019. Vale la pena revisar ese dato, porque también entra en el total real de 2020 del libro de Excel. Si fuera un error, los pasajeros perdidos serían más.
- **Metrocable en noviembre de 2020:** las líneas J y K cayeron cerca de 50 % frente a octubre, algo que no se ve en los demás modos.



## 💡 El hallazgo

La pandemia golpeó por igual a todo el sistema, pero no le pasó lo mismo a cada parte.

En abril de 2020 la demanda cayó alrededor de 85 % en todos los modos. Para noviembre el sistema solo había recuperado la mitad (56 % de lo que movía en febrero). Esa caída llegó encima de un cambio que ya venía de antes: el Metro tradicional (Líneas A y B) llegó a su máximo en 2017 y desde ahí estaba perdiendo pasajeros. Mientras tanto, el crecimiento se movía a los buses integrados, el Metroplús y el Tranvía, y la participación del Metro en el sistema bajó del 94 % al 68 % entre 2011 y 2019. Con la pandemia se mantuvo esa tendencia: los buses integrados fueron los que mejor se recuperaron (65 %).

En resumen, la columna vertebral del sistema ya estaba estancada antes de 2020, y la red alimentadora es la que más crece y la que mejor resistió. Por eso el modelo de tendencia de la Línea A probablemente exagera lo que "debería" haber pasado en 2020.

![Hallazgo general Metro](modelo/Hallazgo_general_Metro.png)


## 🤖 El modelo
- **Ruta:** 🌱 Semilla (Sheets)
- **Qué predice:** Cuántos pasajeros *debería* haber tenido la Línea A del Metro en 2020 si no hubiera llegado la pandemia (≈ 183,8 millones). Al restarle el total real (87,5 millones) se obtienen los pasajeros perdidos: ≈ 96,3 millones (−52 %).
- **Con qué pistas:** El total anual de pasajeros de la Línea A entre 2011 y 2019 (9 años), con el año como única variable. Es una regresión lineal hecha con `=TENDENCIA()`.
- **Qué tan bien funciona:** Su R² es **0,68** y se equivoca en promedio **±7,2 millones de pasajeros al año (≈ 4,5 %)** con los años que usó para aprender. En una prueba hacia atrás (entrenar con 2011–2018 y predecir 2019) sobreestimó 2019 en **+21,4 millones (+13 %)**, porque desde 2017 la Línea A va bajando y una línea recta no capta ese cambio.
- **Archivos:** [Metro_pasajeros_perdidos_2020.xlsx](modelo/Metro_pasajeros_perdidos_2020.xlsx), en las hojas "Modelo" y "Tabla dinámica".

## ✅ IA y verificación
- **Lo que hizo Claude:** Leyó el CSV de pasajeros mensuales (2011–2020), armó el libro de Excel (resumen por año con `SUMIFS`, modelo con `TENDENCIA`, gráfico con línea de tendencia y comparación mensual 2019 vs. 2020) y calculó los pasajeros perdidos en 2020 (≈ 96,3 millones). También respondió las tres preguntas de análisis (caída y recuperación por modo, crecimiento por línea, estacionalidad), calculó las métricas del modelo (R², error promedio y prueba hacia atrás) y redactó el README. Además, señaló posibles problemas en los datos: diciembre de 2020 solo tiene la Línea A y ese mes muestra un salto sospechoso.
- **Lo que verificamos nosotros:** El total de pasajeros de la Línea A en 2019. Hicimos nuestra propia tabla dinámica en Google Sheets (Filas: `anio`, Valores: SUMA de `pasajeros`, Filtro: Línea A) y nos dio **165.708.995**, la misma cifra del enunciado y del Excel de Claude. Además, escribimos `=TENDENCIA()` a mano en nuestra hoja y obtuvimos el mismo esperado para 2020 (≈ 183,8 millones).

## 📣 Nuestra recomendación
La ciudad debería **invertir primero en la red alimentadora** (buses integrados, Metroplús, Tranvía y Metrocables) en lugar de dar por hecho que el Metro volverá a crecer como antes. Desde 2017 la demanda viene pasando del tren a esa red, y los buses integrados fueron los que mejor resistieron la pandemia (65 % de recuperación en noviembre de 2020, frente a 56 % del Metro).

Proponemos tres acciones concretas:
1. **Planear con escenarios, no con la tendencia vieja.** Las proyecciones de la Línea A deben partir del estancamiento que empezó en 2017, no de la recta 2011–2019, porque esa recta sobreestimó 2019 en 13 %.
2. **Ajustar la oferta a la estacionalidad.** Reducir frecuencias en enero y junio, que son los meses más bajos, y reforzar Metro y Metrocable en diciembre, que es cuando más suben.
3. **Mejorar la calidad de los datos.** Completar diciembre de 2020 para todas las líneas y revisar los saltos raros (Línea A en diciembre, Metrocables J y K en noviembre) antes de usar estas cifras para decisiones de inversión.

## 🧠 Lo que aprendimos
Un modelo sencillo como `TENDENCIA` sirve para medir el tamaño de un impacto, pero solo si se revisan los supuestos que hay detrás: la línea recta no vio que el Metro ya venía bajando desde 2017, y por eso los pasajeros perdidos son un máximo y no una cifra exacta. También aprendimos que antes de concluir hay que revisar los datos, porque un mes incompleto puede cambiar el resultado.

---
**Datos:** ver [`datos/README.md`](datos/README.md) para las fuentes y licencias.
