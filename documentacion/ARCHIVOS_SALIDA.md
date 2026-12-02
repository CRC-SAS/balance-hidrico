# Archivos de salida: descripción de cada columna

Este documento describe los archivos que escriben los scripts
`scripts/simular.R` (un escenario) y `scripts/simular_batch.R` (un lote), columna
por columna. Cómo correr los scripts está en la
[guía de uso desde R](GUIA_USO_R.md); las ecuaciones de cada cálculo, en el
[manual técnico](MANUAL_TECNICO.md).

**Índice**

1. [Resumen y convenciones](#1-resumen-y-convenciones)
2. [Hitos fenológicos: `*_hitos.csv`](#2-hitos-fenológicos-_hitoscsv)
3. [Serie diaria del cultivo: `*_serie_diaria.csv`](#3-serie-diaria-del-cultivo-_serie_diariacsv)
4. [Balance hídrico diario: `*_balance_diario.csv`](#4-balance-hídrico-diario-_balance_diariocsv)
5. [Salidas del método: `*_salidas.csv`](#5-salidas-del-método-_salidascsv)
6. [Columnas identificatorias del lote](#6-columnas-identificatorias-del-lote)
7. [Errores del lote: `*_errores.csv`](#7-errores-del-lote-_errorescsv)

---

## 1. Resumen y convenciones

| Archivo | Se genera en | Una fila por | Contenido |
|---|---|---|---|
| `*_hitos.csv` | escenario y lote | simulación | Fechas de los hitos fenológicos (Paso 1) |
| `*_serie_diaria.csv` | escenario y lote | día, desde la emergencia | Desarrollo del cultivo: tiempo térmico, raíz potencial y Kcb (Pasos 1–3) |
| `*_balance_diario.csv` | escenario y lote | día, desde el inicio del balance | Agua en el suelo, horizonte por horizonte (Paso 4) |
| `*_salidas.csv` | escenario y lote | simulación | Las variables de decisión del método (Paso 5) |
| `*_errores.csv` | solo lote | simulación que falló | Qué falló y por qué |

El `*` es el prefijo de los archivos (`salida.prefix` en el YAML). Por defecto es
`<cultivo>_<estacion>_<siembra>` en un escenario y `batch` en un lote.

**Convenciones**

- Archivos CSV con **coma** como separador de columnas y **punto** como
  separador decimal. Si Excel está configurado en español, usá *Datos → Desde
  texto/CSV* e indicá esos separadores.
- Fechas en formato `AAAA-MM-DD`.
- `NA` indica un dato que no existe o no se pudo calcular.
- Los números se escriben sin redondear. Pueden aparecer valores como
  `100.00000000000001`, que son 100 con el error propio de la aritmética
  decimal de la computadora.
- **mm** son milímetros de lámina de agua; en las columnas diarias, mm
  acumulados en ese día.
- En las columnas con sufijo `_i` (`ch_1`, `ch_2`, …), `i` es el **horizonte de
  suelo**, numerado desde la superficie (1) hacia abajo. Hay una columna por cada
  horizonte del suelo.
- En un lote, los cuatro primeros archivos tienen además las
  [columnas identificatorias](#6-columnas-identificatorias-del-lote) al comienzo.

## 2. Hitos fenológicos: `*_hitos.csv`

| Columna | Tipo | Descripción |
|---|---|---|
| `siembra` | fecha | Fecha de siembra del escenario |
| `emergencia` | fecha | Emergencia del cultivo |
| `fin_kcb_inicial` | fecha | Último tramo de Kcb inicial: a partir de aquí el Kcb empieza a subir |
| `inicio_kcb_maximo` | fecha | El Kcb alcanza su valor máximo |
| `hito1` | fecha | Primer hito reproductivo (ver tabla siguiente) |
| `nombre_hito1` | texto | Nombre de ese hito: `ET`, `R2` o `R1` |
| `hito2` | fecha | Cuaje de granos. Desde esta fecha la raíz deja de profundizar |
| `nombre_hito2` | texto | Nombre de ese hito: `Z71`, `R2` o `R5` |
| `inicio_periodo_critico` | fecha | Primer día del período crítico |
| `fin_periodo_critico` | fecha | Último día del período crítico |
| `madurez_fisiologica` | fecha | Madurez fisiológica (fin del ciclo) |

| Cultivo | `hito1` | `hito2` |
|---|---|---|
| Trigo | `ET`: espiguilla terminal | `Z71`: cuaje de granos (escala de Zadoks) |
| Maíz | `R2`: cuaje de granos | `R2`: el mismo hito (las dos fechas coinciden) |
| Soja | `R1`: inicio de floración | `R5`: inicio del llenado de granos |

El orden de las fechas depende del cultivo y del año: por ejemplo, en trigo
`inicio_kcb_maximo` puede caer antes o después de `hito1`.

Una fecha posterior a la emergencia aparece como `NA` si el archivo de clima
termina antes de que el cultivo llegue a ese hito.

## 3. Serie diaria del cultivo: `*_serie_diaria.csv`

Una fila por día **desde la emergencia**. En un escenario individual se extiende
hasta el último día del archivo de clima; en un lote, hasta la madurez
fisiológica.

| Columna | Unidad | Descripción |
|---|---|---|
| `date` | fecha | Día |
| `doy` | 1–366 | Día del año |
| `tm` | °C | Temperatura media del día |
| `fp` | horas | Fotoperíodo (duración del día), calculado con la latitud de la estación |
| `ut_simple_acum` | °C·día | Unidades térmicas acumuladas desde la emergencia (inclusive), **sin** ajuste por fotoperíodo. Es la serie que define la curva de Kcb |
| `profundidad_radical_m` | m | Profundidad **potencial** de la raíz, es decir sin limitación por falta de agua. Crece hasta `hito2` y no supera la profundidad máxima del suelo. La profundidad efectiva es `pre_m`, en el balance |
| `kcb` | – | Coeficiente basal de cultivo del día |

## 4. Balance hídrico diario: `*_balance_diario.csv`

Una fila por día **desde `fecha_inicio_balance`**, que puede ser anterior a la
siembra. En un escenario individual se extiende hasta el último día del archivo
de clima; en un lote, hasta la madurez fisiológica. Los días posteriores a la
madurez se siguen calculando con el Kcb máximo, por lo que no representan un
cultivo en senescencia.

El archivo no repite la lluvia (`pp`) ni la evapotranspiración de referencia
(`eto`): están en el clima de entrada y se pueden unir por fecha.

Con un suelo de 8 horizontes son 79 columnas (23 generales más 7 por horizonte).

**Momento del día al que corresponde cada valor.** `ch_i`, las columnas de agua
útil (`au_*`) y `sandwich_seco` describen el suelo **al comenzar el día**. Las
columnas `chv_i`, `chf_i` y `me_i` describen lo que ocurre después, durante ese
mismo día.

### 4.1 Fecha, lluvia y drenaje

| Columna | Unidad | Descripción |
|---|---|---|
| `date` | fecha | Día |
| `absi` | – | Coeficiente de abstracción inicial del día (0 con el horizonte superficial saturado, hasta 0,15 con el horizonte en punto de marchitez) |
| `esc` | mm | Escorrentía: lluvia que se pierde sin entrar al suelo |
| `inf` | mm | Infiltración: lluvia que entra al suelo (`pp − esc`) |
| `drenaje_profundo` | mm | Agua que sale por debajo del último horizonte y se pierde del perfil |

### 4.2 Demanda de agua

| Columna | Unidad | Descripción |
|---|---|---|
| `demt` | mm | Demanda transpirativa del cultivo (`eto · kcb`). Es 0 antes de la emergencia |
| `deme` | mm | Demanda evaporativa del suelo, reducida según la cobertura de rastrojo |

### 4.3 Estado del suelo

| Columna | Unidad | Descripción |
|---|---|---|
| `au_mm_m1` | mm | Agua útil (agua por encima del punto de marchitez) del primer metro: horizontes 1 a 4 |
| `au_mm_m2` | mm | Agua útil del segundo metro: horizontes 5 a 8, o los que existan |
| `au_mm_total` | mm | Suma de las dos anteriores |
| `au_pct_m1` | fracción | Agua útil del primer metro respecto de la máxima a capacidad de campo. Pese al `pct` del nombre, es una **fracción**: 0,9 significa 90 % |
| `au_pct_m2` | fracción | Ídem, segundo metro. Es `NaN` en un suelo de 4 horizontes o menos, que no tiene segundo metro |
| `au_pct_total` | fracción | Ídem, todo el perfil |
| `sandwich_seco` | `Si`/`No` | `Si` cuando el horizonte 4 tiene menos del 30 % de su agua útil |

La fracción de agua útil puede ser mayor que 1 (el suelo tiene más agua que a
capacidad de campo) o menor que 0 (por debajo del punto de marchitez).

### 4.4 Raíz

| Columna | Unidad | Descripción |
|---|---|---|
| `prp_incremento` | m | Cuánto avanzaría la raíz ese día sin limitación por agua |
| `lhpr` | 0–1 | Limitación hídrica a la profundización: 1 = sin restricción; 0 = la raíz no avanza (horizonte seco o fin del suelo) |
| `pre_m` | m | Profundidad radical **efectiva**: la que determina de dónde puede extraer agua el cultivo. Desde el inicio del balance y hasta la emergencia vale 0,2 m |

### 4.5 Transpiración

| Columna | Unidad | Descripción |
|---|---|---|
| `at_i` | mm | Agua transpirable del horizonte `i`: la que las raíces pueden extraer ese día. Es 0 en horizontes que la raíz no alcanzó |
| `at` | mm | Agua transpirable total (suma de `at_i`) |
| `trr` | mm | Transpiración real: el menor valor entre la demanda (`demt`) y el agua disponible (`at + inf`) |
| `trrr` | mm | Parte de `trr` que se extrae de las reservas del suelo, después de usar la infiltración del día |
| `tr_i` | mm | Cuánto de `trrr` se extrae del horizonte `i`. La suma de los `tr_i` es `trrr`, no `trr` |

Antes de la emergencia puede haber valores de `at_i` mayores que 0, porque
`pre_m` vale 0,2 m; no hay transpiración, ya que `demt` es 0.

### 4.6 Evaporación del suelo

| Columna | Unidad | Descripción |
|---|---|---|
| `aef` | mm | Evaporación de la primera etapa (agua evaporable fácilmente) |
| `aer` | mm | Demanda evaporativa que queda para la segunda etapa (`deme − aef`). Es una demanda, no necesariamente agua evaporada |
| `er` | mm | Evaporación real total del día, incluida `aef`. Se descuenta del horizonte 1 |

### 4.7 Agua por horizonte

| Columna | Unidad | Descripción |
|---|---|---|
| `ch_i` | mm | Contenido hídrico del horizonte `i` al comenzar el día. Es toda el agua del horizonte, incluida la que está por debajo del punto de marchitez |
| `chv_i` | mm | Contenido después de descontar la transpiración (y, en el horizonte 1, la evaporación) |
| `drenaje_horizonte_i` | mm | Agua que drena desde el horizonte `i` hacia abajo por superar la capacidad de campo |
| `chf_i` | mm | Contenido al final del día, sumados la infiltración o el agua que llega desde arriba. Puede superar la saturación |
| `me_i` | mm | Exceso de `chf_i` sobre la saturación |

El `ch_i` de un día es el `chf_i` del día anterior, limitado a la saturación.

En un lote con suelos de distinta cantidad de horizontes, el archivo tiene las
columnas del suelo más profundo, y las que no corresponden a un suelo quedan en
`NA`. Conviene seleccionar las columnas por nombre y no por posición.

## 5. Salidas del método: `*_salidas.csv`

| Columna | Unidad | Descripción |
|---|---|---|
| `eventos_lluvia_10mm_14a_7d_siembra` | días | Cantidad de días con 10 mm o más de lluvia entre 14 días antes y 7 días después de la siembra |
| `au_pct_m1` | % (0–100) | Agua útil del primer metro el día de la siembra |
| `au_pct_m2` | % (0–100) | Agua útil del segundo metro el día de la siembra |
| `au_pct_total` | % (0–100) | Agua útil de todo el perfil el día de la siembra |
| `sandwich_seco` | `Si`/`No` | Presencia de capa seca en el horizonte 4 el día de la siembra |
| `confort_hidrico` | % (0–100) | Parte de la demanda transpirativa cubierta durante el período crítico: `100 · Σ trr / Σ demt`. `NA` si no hubo demanda |

> **Atención con las unidades:** las columnas `au_pct_*` están en **porcentaje
> (0–100)** en este archivo y en **fracción (0–1)** en `*_balance_diario.csv`.

## 6. Columnas identificatorias del lote

En un lote, los resultados de todas las simulaciones se apilan en un mismo
archivo. Para distinguirlas, `batch_hitos.csv`, `batch_serie_diaria.csv`,
`batch_balance_diario.csv`, `batch_salidas.csv` y `batch_errores.csv` comienzan
con estas columnas:

| Columna | Descripción |
|---|---|
| `id_simulacion` | Identificador único: número de escenario y año de siembra (`esc01_1991`) |
| `escenario` | Número del escenario (hoja `escenarios` del xlsx) |
| `cultivo` | `trigo`, `maiz` o `soja` |
| `cultivar` | Cultivar |
| `estacion` | Identificador de la estación meteorológica |
| `suelo` | Identificador del suelo |
| `siembra` | Fecha de siembra de la simulación |
| `fecha_inicio_balance` | Primer día del balance (monitoreo) |
| `rastrojo_clase` | `Baja`, `Moderada` o `Muy_Alta` |
| `humedad_inicial_clase_m1` | Humedad inicial del primer metro: `Se`, `mS`, `mH` o `Hu` |
| `humedad_inicial_clase_m2` | Humedad inicial del segundo metro |
| `sandwich_seco_inicial` | `TRUE`/`FALSE`: si se impuso una capa seca como condición inicial. No confundir con `sandwich_seco`, que se calcula durante la simulación |

En `batch_hitos.csv` la columna `siembra` aparece una sola vez, entre las
identificatorias.

## 7. Errores del lote: `*_errores.csv`

Una fila por simulación que no pudo completarse; esas simulaciones **no figuran**
en los otros cuatro archivos. Si no hubo errores, el archivo contiene solo los
nombres de las columnas.

| Columna | Descripción |
|---|---|
| Columnas identificatorias | Las de la [sección 6](#6-columnas-identificatorias-del-lote) |
| `mensaje_error` | Descripción del problema. Ver [errores frecuentes](GUIA_USO_R.md#11-errores-frecuentes) |
