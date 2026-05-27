# Informe meteorológico y climatológico de Bogotá D.C.

**Insumo para el Centro de Modelación del IDIGER**
Fecha de elaboración: mayo de 2026

---

## Resumen ejecutivo

Bogotá no es una ciudad tropical de montaña ordinaria. Es un sistema hidroclimático andino urbano, situado a 2.550 m s.n.m. sobre una sabana de baja pendiente, flanqueado por los Cerros Orientales y por el complejo orográfico de Sumapaz, e influenciado simultáneamente por la Zona de Convergencia Intertropical (ZCIT), por los alisios del este, por el aporte de humedad amazónico-orinoquense y por una urbanización intensiva que ha modificado la hidrología natural de la Sabana.

El riesgo hidrometeorológico de la ciudad no se deriva del volumen anual de lluvia, que es moderado (del orden de 800 a 1.100 mm/año según punto y periodo), sino de la combinación de cinco familias de forzantes:

1. **Forzantes regionales** — ZCIT, alisios, ENSO, MJO, humedad amazónica-orinoquense.
2. **Forzantes orográficos** — Cerros Orientales, Sumapaz, piedemonte llanero, Sabana.
3. **Forzantes urbanos** — impermeabilización, pérdida de humedales, drenaje, isla de calor.
4. **Forzantes operacionales** — hora del día, simultaneidad con horas pico, obstrucción de cauces, capacidad hidráulica.
5. **Cambio climático** — aumento térmico robusto, redistribución estacional de lluvia, posible intensificación de extremos subhorarios.

La tesis central del informe es que el Centro de Modelación debe **pasar de una climatología descriptiva a una meteorología operacional del riesgo urbano andino**, construida sobre una arquitectura multiescala que combine estaciones de superficie (IDEAM/SAB/CAR/EAAB), radar meteorológico, precipitación satelital (GPM IMERG, CHIRPS), reanálisis (ERA5, ERA5-Land), escenarios climáticos (CMIP6/SSP) y datos urbanos del SIRE, con productos diferenciados por UPL, microcuenca, ventana horaria y horizonte temporal.

---

## 1. Marco físico-climático de Bogotá

### 1.1. Posición geográfica y consecuencias climáticas

Bogotá se sitúa sobre la Sabana, a una altitud media de 2.550 m s.n.m., en latitud tropical (~4,6° N). Esta combinación produce un clima de altura tropical caracterizado por:

- ausencia de estaciones térmicas marcadas;
- ciclo diurno de temperatura amplio respecto al ciclo anual;
- temperatura media anual entre 13 y 15 °C según sector;
- presión atmosférica reducida (~752 hPa);
- alta sensibilidad a la radiación solar y a la nubosidad.

La latitud tropical implica que el sol incide casi vertical dos veces al año y que el forzamiento radiativo es elevado, mientras que la altitud impone una temperatura media baja y una atmósfera delgada y seca por arriba de la capa límite.

### 1.2. Influencias atmosféricas regionales

Cuatro sistemas dominan la circulación que afecta a Bogotá:

| Sistema | Escala | Efecto principal sobre Bogotá |
|---|---|---|
| ZCIT | sinóptica | desplazamiento norte–sur que define la bimodalidad de lluvias |
| Alisios del este | sinóptica | ingreso de humedad y nubosidad estratiforme sobre los Cerros |
| Humedad amazónica/orinoquense | regional | recarga de humedad por flujo desde el sureste y este |
| ENSO (El Niño / La Niña) | interanual | modulación fuerte de los volúmenes mensuales de lluvia |

La interacción entre estos sistemas y la orografía andina define un régimen pluviométrico bimodal en la mayor parte de la ciudad y un régimen monomodal en los sectores con mayor influencia orinoquense (sectores orientales y nororientales).

### 1.3. Topografía y microclimas

Bogotá presenta tres unidades geomorfológicas relevantes:

- **Cerros Orientales** — barrera orográfica que fuerza ascenso de masas de aire del este, produciendo lluvias orográficas, nubosidad persistente y temperaturas más bajas.
- **Sabana** — planicie de baja pendiente, alta capacidad de retención de agua en condiciones naturales, hoy fuertemente impermeabilizada.
- **Sumapaz y piedemonte sur** — sistema de páramo que controla el balance hídrico regional y aporta a la regulación de caudales.

Estas tres unidades generan **gradientes de precipitación muy fuertes**: el rango espacial de lluvia anual en el Distrito va de ~600 mm en sectores secos del occidente y suroccidente a ~1.500 mm en piedemontes y sectores orientales. Esta heterogeneidad invalida cualquier análisis basado en una sola estación representativa.

---

## 2. Climatología observada

### 2.1. Precipitación

**Volumen anual.** Los valores reportados por IDIGER e IDEAM convergen en un rango de 800 a 1.100 mm/año para Bogotá en promedio distrital, con punto de referencia frecuente cercano a 824–1.000 mm/año según la estación. Esta cifra es moderada en el contexto colombiano y muy inferior al piedemonte llanero o al Pacífico.

**Régimen estacional.** Predomina el régimen bimodal: dos máximos (abril–mayo y octubre–noviembre) y dos mínimos (diciembre–febrero y junio–agosto). Aproximadamente el 77 % de las estaciones del Distrito muestran este patrón. El 23 % restante, principalmente en sectores con influencia orinoquense, presenta un régimen monomodal con máximo en junio–julio.

**Heterogeneidad espacial.** Como consecuencia del gradiente orográfico, la lluvia varía hasta en un factor 2 a 2,5 dentro del Distrito.

**Días con lluvia.** Bogotá tiene un alto número de días con lluvia (>150 al año en muchos sectores), aunque la mayoría son eventos de baja intensidad. El daño hidráulico está asociado a una fracción minoritaria de eventos intensos.

### 2.2. Temperatura

La temperatura media anual se sitúa entre 13 y 15 °C, con un ciclo diurno típico de 10 a 14 °C de amplitud, muy superior al ciclo anual (~2 °C). Las mínimas pueden descender por debajo de 5 °C en sectores rurales y en madrugadas despejadas de la temporada seca; las máximas raramente superan los 22–24 °C.

La **isla de calor urbana** modifica este patrón en sectores densos: estudios urbanos para Bogotá documentan intensidades de hasta varios grados centígrados de diferencia entre el núcleo urbano y la periferia, con dependencia fuerte de la densidad poblacional, la morfología urbana y la cobertura vegetal.

### 2.3. Humedad relativa, viento y radiación

- **Humedad relativa.** Valores medios anuales del orden de 75–80 %, con ciclo diurno marcado (máximos en madrugada, mínimos en la tarde).
- **Viento.** En El Dorado, las direcciones predominantes son del cuadrante este (E/NE/SE: ~41 % de las observaciones), seguido del oeste (~24 %) y del norte (~14 %). En temporada lluviosa, el cambio a componente oeste después del mediodía suele preceder eventos convectivos.
- **Radiación.** Alta por latitud, atenuada por nubosidad sistemática; el ciclo diurno solar es el motor principal de la convección de tarde.

### 2.4. Granizo y descargas eléctricas

Bogotá presenta una frecuencia significativa de eventos de granizo concentrados en las temporadas de transición, asociados a tormentas convectivas profundas sobre los Cerros y sectores orientales. La actividad eléctrica también está concentrada en estos eventos. Ambos fenómenos justifican la incorporación sistemática de radar y de detectores de rayos en la arquitectura de monitoreo.

---

## 3. Ciclo horario y meteorología convectiva

### 3.1. Hechos observados

El ciclo diurno de precipitación en Bogotá se caracteriza por:

| Ventana horaria | Proceso dominante | Estado del riesgo |
|---|---|---|
| 06:00–10:00 | calentamiento incipiente, nubosidad baja | bajo |
| 10:00–12:00 | desarrollo de cumulus, aumento de humedad | precondición |
| 12:00–14:00 | inicio de convección profunda | inicio de lluvia |
| 14:00–18:00 | máxima actividad convectiva, granizo, rayos | crítico |
| 18:00–20:00 | acumulación pluvial, simultaneidad con hora pico | crítico operativo |
| 20:00–06:00 | lluvia estratiforme residual, suelos saturados | riesgo diferido (movimientos en masa) |

El máximo operativo de lluvia se ubica entre el mediodía y las 19:00, con máxima criticidad entre 14:00 y 19:00. Este patrón es consistente con la literatura sobre ciclo diurno de precipitación en los Andes tropicales, en la que el calentamiento diurno, la convergencia local y el forzamiento orográfico explican la concentración vespertina de la convección.

### 3.2. Consecuencias operativas

La concentración vespertina del riesgo de lluvia coincide con:

- la hora pico de movilidad (16:00–19:00);
- la salida escolar y laboral;
- la mayor exposición de población en vía pública;
- la mayor demanda eléctrica;
- la operación de obras y servicios.

El modelo de riesgo, por tanto, debe operar en **ventanas horarias**, no solo en días. Un mismo acumulado diario produce impactos muy distintos si cae entre 03:00 y 06:00 o entre 16:00 y 19:00.

---

## 4. Variabilidad interanual: ENSO y otros moduladores

### 4.1. ENSO

El fenómeno El Niño–Oscilación del Sur es el principal modulador interanual de la lluvia en Bogotá:

- **La Niña** tiende a incrementar la precipitación, con aumentos mensuales que pueden superar el 40 % bajo eventos moderados o fuertes.
- **El Niño** tiende a reducir la precipitación y a elevar la temperatura, con consecuencias sobre disponibilidad hídrica, incendios y sequía agrícola.

La literatura sobre la cuenca alta del río Bogotá confirma que ENSO explica una fracción importante de la varianza interanual de precipitación, pero con heterogeneidad espacial y estacional: no todas las estaciones responden con la misma intensidad ni con el mismo signo en todos los meses.

### 4.2. Otros moduladores

- **MJO (Oscilación de Madden–Julian)** — modula la actividad convectiva en escalas de 30 a 60 días.
- **Anomalías del Atlántico tropical** — afectan el transporte de humedad amazónica.
- **Variabilidad decadal del Pacífico** — modula la frecuencia y la intensidad de los eventos ENSO.

### 4.3. Implicación para modelación

ENSO debe entrar en el modelo de riesgo como **condicionante probabilístico**, no como predictor único. El esquema operativo recomendado:

> **Riesgo de lluvia = climatología local + estado ENSO + humedad amazónica/orinoquense + posición de la ZCIT + fase MJO + radar/IMERG + lluvia antecedente + condición urbana**

---

## 5. Riesgos hidrometeorológicos en Bogotá

### 5.1. Inundación urbana y encharcamiento

**Causas físicas:**

- lluvia intensa subhoraria (10–60 min);
- impermeabilización elevada del suelo urbano;
- baja pendiente en el occidente;
- drenaje pluvial con capacidad superada;
- pérdida y degradación de humedales;
- ocupación de zonas bajas y ronda hídrica;
- obstrucción de sumideros y canales;
- simultaneidad con hora pico.

**Variables críticas de modelación:**

- intensidad 5, 10, 30 min;
- acumulado 1 h y 3 h;
- distribución espacial sub-UPL;
- estado del drenaje (capacidad, obstrucción);
- nivel previo de humedad de suelo.

### 5.2. Avenidas torrenciales

Asociadas a quebradas de los Cerros Orientales y a microcuencas con fuerte pendiente. Variables críticas:

- intensidad de lluvia 10–60 min sobre la microcuenca;
- pendiente y tiempo de concentración;
- carga sólida y depósitos disponibles;
- obstrucción de cauces;
- urbanización en ronda;
- cobertura vegetal residual.

La combinación de radar, IMERG, estaciones SAB e hidráulica 2D es indispensable.

### 5.3. Movimientos en masa

Variables críticas:

- lluvia acumulada 3, 7, 15 y 30 días;
- intensidad pico del evento detonante;
- geología y pendiente;
- cobertura y cortes antrópicos;
- humedad de suelo;
- inventario histórico de eventos.

Los boletines diarios del IDEAM sobre amenaza por deslizamientos deben incorporarse como serie histórica para calibrar umbrales lluvia–deslizamiento específicos para Bogotá y por microcuenca.

### 5.4. Incendios de cobertura vegetal

Variables críticas:

- temperatura máxima;
- humedad relativa mínima;
- viento;
- radiación;
- precipitación antecedente;
- índices de sequedad (FFMC, KBDI o equivalentes);
- combustible vegetal y presión antrópica.

Los Cerros Orientales y el sur de Bogotá son los sectores de mayor exposición.

### 5.5. Sequía y abastecimiento

El abastecimiento de Bogotá depende críticamente del sistema Chingaza y de sus cuencas abastecedoras, externas al Distrito. La sequía no puede modelarse solo con datos intra-urbanos: requiere integrar precipitación regional, niveles de embalses, operación EAAB y estado ENSO.

### 5.6. Estrés térmico urbano

La isla de calor amplifica el calentamiento regional. La **temperatura mínima** es tan crítica como la máxima: una mínima nocturna elevada reduce la recuperación fisiológica, aumenta el estrés térmico en población vulnerable y modifica la demanda de agua y energía. La planificación verde y la cobertura arbórea son palancas urbanas de mitigación con efecto físico medible.

---

## 6. Cambio climático: lectura crítica

### 6.1. Lo robusto

Los ejercicios CMIP6/SSP existentes para Bogotá usan referencia 1991–2020, 25 modelos globales, periodos decadales 2021–2100, resolución de 10 × 10 km para precipitación, temperatura y humedad, y 25 × 25 km para radiación y viento, con reducción de escala estadística. Las señales robustas son:

- **aumento de la temperatura media** hasta +3 a +5 °C al final del siglo bajo SSP5-8.5;
- **aumento de la temperatura mínima** hasta +6 °C bajo escenarios altos;
- **redistribución estacional de lluvia**, con cambios porcentuales mes a mes mayores que los cambios en el total anual.

### 6.2. Lo insuficiente

| Limitación | Consecuencia |
|---|---|
| Resolución de 10 × 10 km | un píxel mezcla Cerros, ciudad densa, humedales, Sabana y zonas rurales |
| Precipitación proyectada mensual/anual | no captura extremos subhorarios, que son los que dañan el drenaje urbano |
| CMIP6 no resuelve isla de calor | subestima el calentamiento urbano local |
| Pocas estaciones válidas para temperatura/humedad | de 67 revisadas, solo 7 cumplen criterios de control de calidad, debilitando la interpolación urbana fina |
| Lectura porcentual | un +40 % en enero puede ser pocos milímetros; un +20 % en abril puede ser hidráulicamente crítico |

### 6.3. Recomendaciones

- complementar CMIP6 con **downscaling dinámico** regional (WRF, RegCM) sobre dominio Sabana–Cerros;
- construir **IDF futuras** (intensidad–duración–frecuencia) a partir de un esquema híbrido (estadístico + dinámico);
- modelar la isla de calor con productos satelitales (Landsat, Sentinel) e información de cobertura/morfología urbana;
- traducir todas las señales porcentuales a milímetros, intensidades, umbrales y población expuesta.

---

## 7. Datos y modelos a movilizar

### 7.1. Datos observacionales oficiales

**IDEAM — DHIME.** Portal de descarga oficial. Variables: precipitación diaria y subdiaria, temperatura mínima/media/máxima, humedad, viento, presión. Necesario para construir climatología de referencia y para control de calidad.

**SAB / IDIGER.** Red distrital de estaciones hidrometeorológicas, radar, acumulados horarios y diarios, catálogo de estaciones con metadatos (latitud, longitud, elevación, localidad, fechas de inicio de variables, estado en tiempo real). Base operativa de monitoreo.

**IDEAM — Informe Técnico Diario.** Actualización diaria al mediodía sobre condiciones hidrometeorológicas, alertas hidrológicas, alertas por deslizamientos, alertas por incendios de cobertura vegetal y pronóstico 24 h. Debe explotarse como serie histórica para calibrar umbrales.

**CAR Cundinamarca.** Series regionales para la cuenca del río Bogotá y la Sabana, indispensables para análisis hidrológico extra-distrital.

**Observatorio Ambiental de Bogotá.** Indicadores consolidados (precipitación anual, calidad del aire, etc.).

**SIRE / IDIGER.** Inventario histórico de emergencias, capas de riesgo, alertas distritales.

**EAAB.** Niveles de embalses, operación del sistema Chingaza, consumo, indispensable para análisis de sequía y abastecimiento.

### 7.2. Datos satelitales y reanálisis

| Producto | Resolución / aporte | Uso recomendado | Limitación |
|---|---|---|---|
| GPM IMERG | 0,1°, 30 min | ciclo horario, eventos convectivos | sesgo orográfico, requiere calibración |
| CHIRPS | 0,05°, diario, 1981–presente | tendencia, sequía, acumulados | no captura extremos subhorarios |
| ERA5 | horario, ~31 km | atmósfera, viento, radiación | resolución gruesa para microclima urbano |
| ERA5-Land | horario, ~9 km | variables terrestres, balance hídrico | aún limitado para cañones urbanos |
| NASA POWER | diario, multivariable | chequeo rápido, radiación, energía | no sustituye estaciones |
| Landsat / Sentinel | 30 m / 10–20 m | temperatura superficial, cobertura, vegetación | frecuencia temporal, nubosidad |

### 7.3. Escenarios climáticos

- **CMIP6 / NASA-GDDP / World Bank CCKP** — escenarios SSP1-2.6, SSP2-4.5, SSP3-7.0, SSP5-8.5 para 2021–2100.
- **Downscaling estadístico** existente del IDEAM para Colombia.
- **Downscaling dinámico** recomendado para la Sabana en futuras versiones.

### 7.4. Literatura prioritaria

- Poveda et al. (2005), ciclo diurno de precipitación en los Andes tropicales.
- Anselm et al. (2020), variabilidad espaciotemporal de precipitación y ENSO en la cuenca alta del río Bogotá.
- Mesa et al. (2021), intensificación hidroclimática en Colombia.
- Ramírez-Aguilar y Lucas Souza (2019), isla de calor urbana en Bogotá.
- Ortega et al. (2023) y Park et al. (2025), drenaje urbano y SUDS en Bogotá.
- Literatura sobre humedales, urbanización y regulación hídrica en la Sabana.

---

## 8. Arquitectura propuesta para el Centro de Modelación

### 8.1. Principio rector

El Centro de Modelación debe operar como **sistema multiescala** que articula tres horizontes:

| Horizonte | Escala temporal | Producto |
|---|---|---|
| Operativo | minutos a horas | nowcasting de lluvia, alertas tempranas |
| Táctico | días a meses | pronóstico estacional, monitoreo ENSO |
| Estratégico | años a décadas | escenarios climáticos, planeación |

### 8.2. Componentes técnicos

1. **Núcleo de datos** — base unificada de estaciones (IDEAM, SAB, CAR, EAAB), radar, satélite y reanálisis, con control de calidad versionado.
2. **Motor de nowcasting** — fusión de radar e IMERG, modelos de extrapolación de eco, alertas por microcuenca.
3. **Motor hidrológico-hidráulico** — modelos lluvia-escorrentía por microcuenca, simulación 2D del drenaje urbano.
4. **Motor de umbrales** — umbrales lluvia–deslizamiento, lluvia–inundación, lluvia–avenida, calibrados con SIRE.
5. **Motor de escenarios** — CMIP6 + downscaling, IDF futuras, escenarios por UPL.
6. **Capa de productos** — boletines, mapas, alertas, dashboards diferenciados por usuario (operativo, planeación, ciudadanía).

### 8.3. Indicadores mínimos por UPL y microcuenca

- precipitación 5, 10, 30, 60 min y 3, 6, 24 h;
- acumulados antecedentes 3, 7, 15, 30 días;
- temperatura máxima, mínima, media;
- humedad relativa mínima;
- viento máximo y dirección dominante;
- índice de sequedad;
- nivel y caudal en quebradas instrumentadas;
- estado del drenaje;
- exposición poblacional y de infraestructura.

### 8.4. Productos diferenciados

- **Operativo (IDIGER, EAAB, Movilidad, Salud).** Boletines horarios, alertas por microcuenca, ventanas de criticidad.
- **Planeación (SDP, SDA, IDU).** Mapas de riesgo proyectado, IDF futuras, escenarios climáticos por UPL.
- **Ciudadanía.** Productos simplificados, georreferenciados, accesibles, accionables.

---

## 9. Vacíos críticos y agenda de investigación

1. **Densificación de la red urbana** de estaciones, especialmente en sectores con baja densidad de medición (suroccidente, sur, periferia rural).
2. **Calibración local de IMERG y CHIRPS** sobre Bogotá y la Sabana.
3. **Construcción de IDF actuales y futuras** por UPL.
4. **Modelación dinámica de la isla de calor urbana** con cobertura y morfología.
5. **Calibración de umbrales lluvia–deslizamiento y lluvia–inundación** con SIRE.
6. **Acoplamiento con el sistema regional de abastecimiento** (Chingaza, cuencas).
7. **Integración con vulnerabilidad social** para producir mapas de riesgo, no solo de amenaza.

---

## 10. Conclusión

Bogotá enfrenta un riesgo hidrometeorológico que no se explica por su volumen anual de lluvia, sino por la **simultaneidad** de lluvia convectiva de tarde, extremos subhorarios, modulación ENSO, microcuencas con fuerte pendiente, urbanización impermeable, pérdida de humedales, obstrucción de drenajes, isla de calor y exposición social. El cambio climático actúa como amplificador, no como causa única.

El Centro de Modelación debe construirse como un **sistema multiescala** que integre estaciones, radar, satélite, reanálisis, escenarios climáticos y datos urbanos, con productos diferenciados por **UPL, microcuenca, ventana horaria y horizonte temporal**. Solo así se puede pasar de una climatología descriptiva a una meteorología operacional del riesgo urbano andino, capaz de informar decisiones de emergencia, planeación y adaptación.

---

## Anexo A — Fuentes y enlaces

| Fuente | URL base | Tipo |
|---|---|---|
| IDEAM DHIME | dhime.ideam.gov.co | datos hidrometeorológicos |
| IDEAM ITD | ideam.gov.co (Sala de prensa, Boletines) | boletines diarios |
| SAB IDIGER | datosabiertos.bogota.gov.co | catálogo estaciones |
| IDIGER | idiger.gov.co | escenarios de riesgo |
| Observatorio Ambiental Bogotá | oab.ambientebogota.gov.co | indicadores |
| CAR Cundinamarca | car.gov.co | series regionales |
| ERA5 | cds.climate.copernicus.eu | reanálisis horario |
| GPM IMERG | gpm.nasa.gov/data/imerg | lluvia satelital 30 min |
| CHIRPS | chc.ucsb.edu/data/chirps | lluvia satelital diaria |
| NASA POWER | power.larc.nasa.gov | meteorología y solar |
| CMIP6 / CCKP | climateknowledgeportal.worldbank.org | escenarios |

---

## Anexo B — Tabla resumen de variables por riesgo

| Riesgo | Variables clave | Fuente principal | Resolución temporal |
|---|---|---|---|
| Inundación urbana | I 5–60 min, acumulado 1–3 h, drenaje | SAB, radar, IMERG | sub-horaria |
| Avenida torrencial | I 10–60 min, pendiente, microcuenca | radar, SAB | sub-horaria |
| Movimiento en masa | acumulado 3–30 días, intensidad pico, geología | IDEAM, SAB, SIRE | diaria |
| Incendio cobertura | T máx, HR mín, viento, P antecedente, sequedad | IDEAM, ERA5 | diaria/horaria |
| Sequía / abastecimiento | P regional, embalses, ENSO | IDEAM, CAR, EAAB | mensual |
| Estrés térmico urbano | T mín, T máx, isla de calor | IDEAM, satélite | diaria/horaria |
