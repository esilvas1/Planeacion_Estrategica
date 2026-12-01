<div align="center">

![](img/Logo_Pontificia_Javeriana.png){width=55%}

<br><br>

# Taller: Perfil de cargo y entrevista

### Módulo 3: Equipo humano de los proyectos de ciencias de datos

### Unidad 4 de 5

### Caso: Centrales Eléctricas del Norte de Santander (CENS) – Grupo EPM

### Proyecto: Detección y priorización de pérdidas de energía no técnicas

<br><br>

**Integrantes:**

Catherine Salazar Pupiales

Edwin Silva Salas

Edwin Henao Ochoa
<br>

**Profesora:**

Mónica Rodríguez

<br><br>

**Gerencia en proyectos de ciencia de datos**

20262 – B · Unidad 4

Maestría en Ciencia de Datos

Pontificia Universidad Javeriana Cali

<br>

Santiago de Cali, noviembre de 2026

</div>

<div style="page-break-after: always;"></div>

---

## 1. Cargos del equipo de trabajo

Pensado para un caso de uso de doce meses en CENS: científico de datos, modelador de datos, arquitecto de datos, analista de negocio, gestor de productos y asesor analítico, con apoyo de un especialista GIS y de los enlaces de Distribución y Comercial.

El mismo producto, la priorización de pérdidas de energía no técnicas, se despliega en las filiales de distribución del Grupo EPM en Colombia y en Centroamérica (Panamá, El Salvador y Guatemala). Esa envergadura pide dos niveles de personal. El nivel directivo fija la meta, el orden de entrada de las filiales y el estándar común. El nivel operativo construye el producto, integra los datos de cada país y convierte el ranking en visitas y en normalización.

CENS sigue siendo el primer despliegue. Las demás filiales entran cuando el núcleo tenga un MVP estable y la filial tenga datos accesibles y una célula operativa nombrada.

### 1.1 Personal directivo

| Cargo | Qué decide en el despliegue multi-país |
|---|---|
| Director del programa de priorización de pérdidas | Meta del programa (kWh recuperados por visita, aporte al índice y cobertura de zonas críticas), presupuesto y orden de entrada de las filiales. |
| Gerente de producto analítico | Backlog regional y alcance del MVP por país. Acepta o rechaza funciones que no cambian la decisión operativa. |
| Asesor analítico | Valor para la dirección del grupo, prioridad entre filiales y relación entre la métrica del modelo y el resultado de negocio. |
| Líder de arquitectura de datos | Visión de producción común para datos, modelos y tableros, de modo que cada filial no arme una plataforma distinta. |
| Líder de cumplimiento y protección de datos | Reglas de acceso y de uso del score en cada país, a partir de la Ley 1581 en Colombia y de la norma local equivalente. |
| Director de gestión de pérdidas del grupo | Adopción del ranking en la operación de distribución y criterio de éxito de negocio del programa. |

### 1.2 Personal operativo del núcleo regional

Este núcleo es uno solo y sirve a todas las filiales. Separa el diseño de la plataforma, la ingeniería de datos y la operación del modelo en producción.

| Cargo | Qué hace |
|---|---|
| Científico de datos | Mantiene el backlog de experimentos, el score de riesgo y la comparación contra la línea base de visitas. |
| Modelador de datos | Define el modelo de datos común para cruzar comercial, red y medidas, con las variantes de cada filial. |
| Arquitecto de datos | Diseña la integración, el rendimiento y los entornos en Azure del estándar regional. |
| Ingeniero de datos | Construye los canales, valida la entrada y deja listos los cruces para el modelo. |
| Ingeniero de machine learning en producción | Pruebas automatizadas, seguimiento de la calidad del score en operación y reentrenamiento cuando cambia la red o el hurto. |
| Analista de negocio | Traduce inspección, ranking y normalización a requisitos de las listas. |
| Gestor de productos | Opera el backlog con las filiales, registra cambios de alcance y prepara el seguimiento. |
| Especialista GIS | Cruce geográfico, mapas de riesgo y zonas de acceso restringido. |
| Líder de adopción | Acompaña a Distribución y Comercial para que el ranking se use, y recoge por qué una lista no se ejecuta. |

### 1.3 Personal operativo por filial

No se duplica el núcleo en cada país. Cada filial aporta una célula que conoce sus sistemas, su norma y su operación de campo.

| Cargo | Qué hace en la filial |
|---|---|
| Analista local de pérdidas | Línea base de la filial, meta local y lectura de los resultados del ranking. |
| Ingeniero de integración local | Acceso y cruce de los sistemas comerciales, de red y de medidas de esa filial, con el estándar del núcleo. |
| Enlace de Distribución | Programación de cuadrillas y registro del resultado de la visita. |
| Enlace Comercial | Normalización sobre los usuarios priorizados. |
| Supervisor de campo | Uso de la lista, factibilidad de la ruta y reporte de falsos positivos. |

### 1.4 Lectura de la lista

El director del programa, el gerente de producto, el asesor analítico, el líder de arquitectura, el líder de cumplimiento y el director de gestión de pérdidas fijan meta, alcance, estándar técnico y límites de uso. El núcleo regional construye y sostiene el producto. La célula de cada filial lo conecta con los datos locales y con la operación que recupera la energía. Sin esa célula, el modelo del grupo no tiene de dónde leer el resultado de la visita ni quién lo ejecute.

## 2. Competencias organizacionales

Las tres competencias que debe tener cualquier integrante del equipo de la sección 1, sea directivo, del núcleo regional o de la célula de una filial, son confiabilidad, comunicación e iniciativa. No cambian con el cargo.

### 2.1 Confiabilidad

En este programa, confiabilidad significa que la persona cumple el compromiso que adquirió y reserva la información que el cargo le confía. Un acceso a SAC, GTECH o SCADA, una fecha de entrega de la lista y el registro del resultado de una visita se cumplen en el plazo acordado. Los datos de usuarios, la ubicación de la red y los acuerdos entre filiales no se comentan fuera del canal de la operación. El score se usa como apoyo a la decisión, con el mismo cuidado en CENS y en una filial de Centroamérica, conforme a la Ley 1581 y a la norma local de protección de datos.

### 2.2 Comunicación

En este programa, comunicación significa que la meta, la lista y el límite del modelo se entienden igual en la dirección, en el equipo analítico, en Comercial y en la cuadrilla. La persona explica en concreto los kWh recuperados por visita, el aporte al índice y la cobertura de zonas críticas, escucha a la filial antes de cerrar un cambio de alcance y ajusta el lenguaje al interlocutor sin cambiar el contenido de la decisión. Esa claridad es la que permite que el negocio juzgue el sistema por el resultado operativo y no por la complejidad del modelo (Dubovikov, 2019).

### 2.3 Iniciativa

En este programa, iniciativa significa anticiparse al requerimiento del cliente interno y mover la meta sin esperar una instrucción por cada excepción. La persona detecta a tiempo que una filial no tiene el dato, que una zona crítica no se puede visitar o que una lista no se está ejecutando, y propone una alternativa que sostenga la recuperación de energía. El riesgo que asume es el que tiene un resultado esperado favorable para la operación. El experimento, el cambio de alcance y la excepción quedan registrados para no perder el hilo del programa.

## 3. Perfiles de cargo

Se describen dos cargos de la sección 1: el directivo, que es el director del programa de priorización de pérdidas, y el operativo, que es el científico de datos del núcleo regional. Cada perfil incluye descripción y objetivo, requerimientos, funciones, responsabilidad y autoridad, junto con tres competencias y cinco descriptores comportamentales por competencia, distribuidos en tres niveles de actuación.

### 3.1 Cargo directivo: Director del programa de priorización de pérdidas

**Descripción general**

| Campo | Contenido |
|---|---|
| Nombre del cargo | Director del programa de priorización de pérdidas |
| Jefe inmediato | Vicepresidencia de Distribución del Grupo EPM |
| Área | Programa regional de priorización de pérdidas no técnicas |
| Objetivo del cargo | Lograr que las filiales de distribución recuperen más energía con el mismo cupo de cuadrillas, mediante un producto común de priorización, con metas medibles y con reglas de uso del score válidas en cada país. |

**Requerimientos**

| Requisito | Contenido |
|---|---|
| Educación | Profesional en ingeniería, economía, administración o afín. Posgrado en gerencia de proyectos, energía o analítica. |
| Formación | Indicadores de pérdidas de energía, gestión de programas con varias áreas y nociones de protección de datos. |
| Experiencia | Ocho años en distribución de energía o en programas de varias dependencias, con al menos tres años a cargo de equipos o de un presupuesto. |
| Competencias del cargo | Pensamiento estratégico, influencia y liderazgo. |

**Funciones**

1. Fijar y revisar, con la dirección de gestión de pérdidas, las metas del programa: kWh recuperados por visita, aporte al índice de pérdidas y cobertura de zonas críticas.
2. Decidir el orden en que entran las filiales de Colombia y de Centroamérica.
3. Aprobar el alcance del producto mínimo de cada filial y los cambios que mueven el plazo o el presupuesto.
4. Asignar el presupuesto del núcleo regional y condicionar la entrada de una filial a que tenga datos accesibles y célula operativa nombrada.
5. Acordar con cumplimiento y con cada filial las reglas de acceso a los datos y de uso del score.
6. Presentar a la dirección del grupo el avance en las métricas de negocio.
7. Decidir, con el director de gestión de pérdidas, el paso del piloto de CENS a la operación en otra filial.
8. Escalar los riesgos de datos, de acceso territorial y de adopción que el núcleo no puede cerrar.

**Responsabilidad.** Responde por el resultado del programa frente a las tres metas, por el presupuesto y por que el score se use como apoyo a la decisión en todos los países del despliegue.

**Autoridad.** Aprueba alcance, prioridad entre filiales y continuidad del producto. La construcción del score, la programación de cuadrillas y cualquier consecuencia sobre un usuario quedan en los cargos operativos y en la filial.

**Riesgos ocupacionales.** El cargo concentra carga de decisión, coordinación entre países y jornadas de seguimiento. La exposición principal es psicosocial. La exposición física de campo es baja, porque el cargo no ejecuta visitas.

**Competencias y descriptores comportamentales**

Cada competencia tiene cinco descriptores ordenados por nivel de actuación: básico, intermedio y avanzado.

**Pensamiento estratégico**

| Nivel | Descriptor comportamental |
|---|---|
| Básico | Define los indicadores de gestión del programa: kWh recuperados por visita, aporte al índice y cobertura de zonas críticas. |
| Básico | Define las metas en términos concretos de la relación costo beneficio, con línea base y fecha de cumplimiento. |
| Intermedio | Identifica oportunidades, amenazas, debilidades y fortalezas de los procesos de pérdidas en cada filial. |
| Avanzado | Establece criterios claves de evaluación para decidir el orden de entrada de las filiales. |
| Avanzado | Prevé las tendencias del medio, como cambios regulatorios o de sistemas, y ajusta el plan antes de que afecten las metas. |

**Influencia**

| Nivel | Descriptor comportamental |
|---|---|
| Básico | Describe los resultados positivos de sus propuestas con cifras de kWh recuperados por visita. |
| Básico | Identifica a las personas que toman decisiones en cada filial y prepara una propuesta distinta para cada una. |
| Intermedio | Utiliza estrategias de influencia interpersonal al presentar el avance a la dirección del grupo, con datos y no solo con cargos. |
| Avanzado | Hace uso del sentido de urgencia para convencer cuando una filial posterga la entrega de datos, con fecha y consecuencia explícitas. |
| Avanzado | Comprende su propio impacto sobre los demás y ajusta su mensaje después de una reunión con Distribución o Comercial. |

**Liderazgo**

| Nivel | Descriptor comportamental |
|---|---|
| Básico | Reconoce personas clave en tareas o proyectos, con nombre y responsabilidad en cada filial. |
| Básico | Utiliza el feedback como herramienta permanente en el seguimiento quincenal. |
| Intermedio | Delega responsabilidades con fecha, criterio de éxito y un dueño definido. |
| Avanzado | Reconoce las fortalezas y los errores de las personas con el mismo criterio, en público y en privado. |
| Avanzado | Se concibe como capacitador o facilitador: forma a un líder de filial para que conduzca su propio seguimiento. |

### 3.2 Cargo operativo: Científico de datos

**Descripción general**

| Campo | Contenido |
|---|---|
| Nombre del cargo | Científico de datos |
| Jefe inmediato | Director del programa de priorización de pérdidas |
| Área | Núcleo analítico regional |
| Objetivo del cargo | Entregar un score de riesgo y un ranking que ordenen las visitas y las normalizaciones, medidos contra la línea base de energía recuperada por visita, con experimentos acotados y con el límite del modelo explícito. |

**Requerimientos**

| Requisito | Contenido |
|---|---|
| Educación | Profesional en estadística, matemáticas, ingeniería, ciencia de datos o afín. |
| Formación | Modelos de clasificación y scoring, evaluación contra una línea base, Python y registro de experimentos. Deseable: datos de energía, fraude o red. |
| Experiencia | Tres años construyendo modelos de puntuación o de clasificación, con al menos un modelo usado por un área de negocio. |
| Competencias del cargo | Iniciativa, comunicación y autoconcepto sólido. |

**Funciones**

1. Mantener el backlog de experimentos del score, cada uno con alcance y con un resultado comparable.
2. Construir la línea base de visitas y medir el cambio en kWh recuperados por visita.
3. Entrenar y evaluar el ranking de riesgo con las señales comerciales, de red y de medidas definidas por el modelador de datos.
4. Registrar experimentos, decisiones y los casos en los que el modelo no mejora la meta.
5. Entregar al gestor de productos el ranking y los criterios con los que se arman las listas de campo y de normalización.
6. Revisar con el ingeniero de machine learning en producción la caída de calidad del score y proponer el reentrenamiento.
7. Dejar escrito el límite del modelo: el score apoya la decisión y no prueba hurto.
8. Ajustar el score a las fuentes de una filial nueva dentro del estándar regional, sin abrir un modelo distinto por país cuando el estándar alcanza.

**Responsabilidad.** Responde por la calidad del ranking, por la trazabilidad de los experimentos y por la comparación del score contra la meta de energía recuperada. No responde por la ejecución de la visita ni por la normalización comercial.

**Autoridad.** Define el diseño del experimento y la técnica de modelado dentro del alcance que aprueba el director del programa. La meta de negocio, el orden de las filiales y la orden de visita quedan fuera de su autoridad.

**Riesgos ocupacionales.** El cargo se desempeña sobre pantalla, con alta concentración y plazos de entrega del ranking. La exposición principal es ergonómica y psicosocial. No incluye trabajo en red eléctrica ni ingreso a predios.

**Competencias y descriptores comportamentales**

Cada competencia tiene cinco descriptores ordenados por nivel de actuación: básico, intermedio y avanzado.

**Iniciativa**

| Nivel | Descriptor comportamental |
|---|---|
| Básico | Se anticipa a los requerimientos de los clientes internos, por ejemplo, avisa a Comercial cuando una lista no tiene el dato necesario. |
| Básico | Incorpora conocimientos nuevos a su trabajo, como un método de evaluación de modelos en producción. |
| Intermedio | Actúa personal y directamente para alcanzar una meta, como adelantar la prueba de cruce antes de un cambio de datos. |
| Avanzado | Genera ideas y explora alternativas más eficaces cuando un experimento no mejora los kWh por visita. |
| Avanzado | Asume riesgos cuando prevé resultados positivos y los registra en el backlog con criterio de salida. |

**Comunicación**

| Nivel | Descriptor comportamental |
|---|---|
| Básico | Mantiene una comunicación clara y precisa, ajustándose a la situación: presenta el ranking con cifras de kWh y sin jerga del modelo. |
| Básico | Escucha el punto de vista de los demás antes de responder, como el reparo de la cuadrilla sobre la ruta. |
| Intermedio | Explica las causas y plantea los fundamentos de sus decisiones y actos, con la línea base que usó. |
| Avanzado | Ante diferencias de ideas mantiene la objetividad y actúa preguntando, escuchando y asimilando la información. |
| Avanzado | Emplea la metáfora, el ejemplo y las analogías para que una cuadrilla entienda el score. |

**Autoconcepto sólido**

| Nivel | Descriptor comportamental |
|---|---|
| Básico | Reconoce las capacidades y límites propios, como el alcance del score. |
| Básico | Acepta la responsabilidad por los fracasos cuando una lista no sale a tiempo. |
| Intermedio | Realiza un manejo adecuado de sus emociones, expresándolas en función de la situación, cuando un experimento no mejora la meta. |
| Avanzado | Presenta baja ansiedad al rechazo y sostiene una recomendación técnica impopular ante Comercial. |
| Avanzado | Verbaliza acerca de sí mismo de forma congruente con lo que dicen de él sus compañeros, en la revisión de resultados. |

En este cargo, el autoconcepto sólido se observa cuando el científico reconoce el límite del score y acepta el experimento que no mejora los kWh recuperados por visita, sin forzar un resultado para sostener el modelo.

## 4. Entrevista para el cargo de científico de datos

La entrevista corresponde al cargo de científico de datos (sección 3.2). Evalúa requisitos técnicos del perfil, competencias del cargo e incidentes laborales en formato STAR (situación, tarea, acción y resultado), y se califica con una rejilla de 1 a 5.

### 4.1 Guía de preguntas

| Bloque | Pregunta | Qué se contrasta |
|---|---|---|
| Académico | ¿Qué lo llevó a la carrera y qué formación tuvo después del grado? | Educación y formación del perfil. |
| Académico | ¿Dónde hizo la práctica y qué aprendizaje le quedó para un modelo que usa un área de negocio? | Experiencia aplicada, no solo cursos. |
| Laboral | Describa los dos últimos cargos: funciones, logros, dificultades y motivo del cambio. | Tres años de scoring y al menos un modelo usado por negocio. |
| Laboral | ¿Qué funciones de un cargo anterior no repetiría, y qué decisión no le corresponde a este cargo? | Límite del rol: no programa visitas ni decide sanciones. |
| Técnica | ¿Cómo construye la línea base de kWh por visita y cómo decide si un score es mejor que esa línea? | Función 2 del cargo. |
| Técnica | Si el AUC sube y los kWh recuperados por visita no, ¿qué hace con ese experimento? | Registro de experimentos y autoconcepto sólido. |
| Técnica | Una filial nueva tiene otros sistemas. ¿Cuándo adapta el score al estándar y cuándo abre un modelo distinto? | Función 8 del cargo. |
| Competencia | Cuente un caso en el que un área no técnica tenía que usar su resultado. ¿Cómo lo explicó? | Comunicación. |
| STAR | Describa una situación en la que le encargaron una tarea para la que no estaba preparado. ¿Cuál era la situación y cuál era su tarea? ¿Qué acción tomó y qué resultado obtuvo? | Iniciativa. |
| STAR | Describa una situación laboral que considere injusta. ¿Cuál era la situación y cuál era su tarea? ¿Qué hizo y qué resultado obtuvo? | Autoconcepto sólido y tolerancia a la frustración. |
| STAR | Describa una situación en la que anticipó un error o dificultad a mediano plazo. ¿Cuál era la situación y cuál era su tarea? ¿Qué acción tomó y qué resultado obtuvo? | Proactividad e iniciativa. |

Escala: 1 inaceptable, 2 necesita mejorar, 3 regular, 4 bien, 5 sobresaliente.

### 4.2 Registro de la entrevista

Registro de una simulación. Las respuestas son ficticias y no corresponden a una entrevista real.

| Campo | Registro |
|---|---|
| Fecha y hora | Completar con la fecha de la simulación |
| Entrevistado | Integrante del equipo en rol de candidato |
| Entrevistador | Equipo del curso |
| Cargo al que aspira | Científico de datos, núcleo regional del programa de priorización de pérdidas |

**Aspectos personales.** Estoy casada y vivo con mi esposo y mi hija de seis años. Mi esposo trabaja en logística, así que los gastos de la casa los repartimos por partes iguales. En los próximos dos o tres años queremos comprar vivienda propia, y yo quiero terminar la especialización en analítica que empecé el año pasado. Puedo viajar a una filial en jornadas cortas para el arranque del ranking.
**Aspectos académicos.** Estudié ingeniería industrial. Siempre me pareció que los datos de planta se usaban poco para decidir, y por eso me metí en analítica. Mi práctica fue en la gerencia de energía de una distribuidora regional. Me tocó armar un listado de usuarios con consumo raro, y ahí aprendí que, si el listado no dice qué visita dio resultado, la cuadrilla no lo vuelve a usar. Después del grado hice un curso de machine learning aplicado y una especialización en analítica, que terminé hace dos años. Ahora estoy en un curso de evaluación de modelos en producción, porque lo que más me interesa es que el modelo siga sirviendo después de entregarlo.

**Aspectos laborales.** No estoy en otro proceso de selección en este momento.

Trabajo como científico de datos en una distribuidora desde hace tres años y medio. Mi función es construir un score de anomalías de medición y entregar cada semana la lista a pérdidas. El mejor resultado fue un piloto de cuatro meses: las visitas que salían de mi lista recuperaron cerca de 18 % más energía por visita que las ordenadas por deuda vencida. La dificultad fue que Comercial quería usar el puntaje como prueba de fraude, y tuve que explicar varias veces que no lo era. No tengo personas a cargo. Me quiero cambiar porque el piloto se quedó sin dueño cuando cambió la jefatura, y la lista dejó de usarse.

Antes fui analista de datos durante dos años. Hacía tableros de visitas y la línea base de energía recuperada. Lo más difícil era que los cierres de campo llegaban con dos semanas de atraso, así que los tableros siempre salían tarde. No repetiría la parte de armar tableros sueltos que nadie usa para decidir la siguiente visita. Tampoco me parece que deba programar cuadrillas ni decidir sanciones: eso le corresponde a la operación y a Comercial.

Expectativa salarial: cerca de 12.000.000 COP mensuales, según lo que veo para el cargo. Espero que Distribución use la lista cada semana y que el éxito se mida en energía recuperada, no en lo complejo que sea el modelo.

**Preguntas técnicas.**

Sobre la línea base: yo tomaría las visitas de los últimos doce meses, calcularía los kWh recuperados por visita y lo separaría por zona. El score nuevo lo comparo contra esa tasa en el grupo de mayor prioridad. Un AUC más alto no me basta; si la energía recuperada no sube, no cambio la lista.

Sobre el experimento que no mejora la meta: si el AUC sube pero los kWh por visita no, no lo promuevo. Lo dejo registrado con las dos métricas juntas, y la operación sigue con la lista anterior. Para mí es un resultado útil, porque me dice que el modelo está optimizando otra cosa.

Sobre la filial nueva: primero trato de cruzar sus fuentes con el modelo de datos común. Solo abriría un modelo distinto si falta una señal que el estándar no puede reemplazar. Mientras pueda, mantengo un solo score, porque si cada país tiene su modelo, nadie puede comparar resultados.

**Validación de comunicación.** En el piloto, el jefe de cuadrillas no quería usar la lista porque no entendía por qué el primer punto estaba arriba. Le dije que el score ordena la ruta por la energía que se espera encontrar, no que alguien sea culpable. Le mostré diez puntos, con los que habríamos visitado y los que no, y le pedí que marcara los que en campo no tenían irregularidad. Aceptaron el piloto y me devolvieron tres falsos positivos, que incorporé en el corte siguiente.

**Incidentes críticos (STAR).**

Tarea para la cual no estaba preparado. Situación: hace un año me pidieron, con una semana de plazo, explicar el ranking a un grupo de cuadrillas. Yo no había salido a campo. Tarea: que la lista se entendiera y se probara. Acción: acompañé dos visitas, armé el ejemplo de diez puntos y escuché el reparo de la ruta antes de defender el modelo. Resultado: la lista piloto se usó, y el registro de falsos positivos entró al experimento siguiente.

Situación vivida como injusticia. Situación: en una reunión, un jefe atribuyó un error del ranking al equipo de modelos, cuando el extracto comercial había llegado incompleto. Tarea: corregir el hecho sin convertir la reunión en un reclamo. Acción: pedí una sesión corta, mostré el registro del corte y el faltante, y reconocí que el informe de esa semana no lo advertía con suficiente claridad. Resultado: no se publicó ese ranking, se acordó bloquear la lista cuando falte el cierre, y el reclamo no volvió a aparecer en público.

Error anticipado. Situación: sabía que en tres meses cambiaba el maestro de clientes. Tarea: evitar una lista de visitas a usuarios equivocados. Acción: antes del cambio dejé una prueba de cruce y un indicador de registros sin clave. Resultado: el día del cambio, el 6 % de las claves no cruzó, y el ranking no salió hasta corregirlo. No hubo visitas sobre usuarios mal identificados.

### 4.3 Rejilla de evaluación

| Competencia | Valor | Lectura |
|---|---|---|
| Comunicación | 4 | Explica el límite del score con un ejemplo concreto y ajusta el lenguaje a la cuadrilla. |
| Proactividad (iniciativa) | 5 | Anticipa el cambio del maestro de clientes y actúa antes de que la lista salga mal. |
| Capacidad de negociación | 3 | Acuerda con la cuadrilla una prueba, sin que la negociación sea el centro de su experiencia. |
| Tolerancia a la frustración (autoconcepto sólido) | 4 | Acepta el experimento que no gana en kWh y la parte del error que sí le correspondía. |
| Capacidad de análisis | 5 | Separa la métrica del modelo de la métrica de negocio y sostiene esa diferencia en los tres casos. |
| Capacidad de seguir instrucciones | 4 | Sigue la meta de energía recuperada y se niega a usar el score como prueba de hurto. |
| Trabajo por resultados | 5 | El logro que trae está medido en kWh por visita, no en la complejidad del modelo. |
| Trabajo en equipo | 4 | Incorpora el falso positivo que reporta la cuadrilla al experimento siguiente. |
| Confiabilidad | 4 | No publica el ranking cuando el corte de datos está incompleto. |

Escala: 1 inaceptable, 2 necesita mejorar, 3 regular, 4 bien, 5 sobresaliente.

**Observaciones.** En la simulación la comunicación verbal fue precisa y cooperativa, sin prepotencia ni sumisión. La expectativa salarial coincide con el costo previsto del cargo.

### 4.4 Competencias identificadas en la entrevista

Sí. Las tres competencias del perfil aparecen en hechos, no en adjetivos.

La iniciativa aparece al adelantar la prueba de cruce del maestro de clientes y al salir a campo cuando la explicación del ranking no estaba lista. La comunicación aparece al traducir el score a una decisión de ruta y al escuchar los falsos positivos antes de cerrar el piloto. El autoconcepto sólido aparece al archivar el experimento que no mejora los kWh por visita y al reconocer que su informe no había advertido el dato incompleto.

Los requisitos también cierran: ingeniería, formación en evaluación de modelos, más de tres años de scoring y un modelo que un área de pérdidas usó en un piloto. El límite del cargo le queda claro: la visita y la sanción no son suyas. Con esa lectura, el rol cumple el perfil operativo y puede seguir en el proceso.

## Referencias

[1] Dubovikov, K. (2019). *Managing Data Science: Effective Strategies to Manage Data Science Projects and Build a Sustainable Team*. Cap. 9, *Common Pitfalls of Data Science Projects*. Packt Publishing.
