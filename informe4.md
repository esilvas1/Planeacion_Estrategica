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

Para este ejercicio la escala cambia. El mismo producto, la priorización de pérdidas de energía no técnicas, se despliega en las filiales de distribución del Grupo EPM en Colombia y en Centroamérica (Panamá, El Salvador y Guatemala). Esa envergadura pide dos niveles de personal. El nivel directivo fija la meta, el orden de entrada de las filiales y el estándar común. El nivel operativo construye el producto, integra los datos de cada país y convierte el ranking en visitas y en normalización.

La lista sigue los riesgos que Dubovikov (2019, cap. 9) recorre en los apartados de meta del proyecto, investigación, producto mínimo viable y paso a producción. Si la meta no es una métrica de negocio calculable, el equipo resuelve otro problema. Si la investigación no tiene alcance, el modelado no termina. Si el MVP acumula funciones que no cambian la decisión de a quién visitar, el producto no se entrega. Si en producción no hay arquitectura, validación de datos, pruebas y reentrenamiento, el ranking se degrada al salir de CENS. Cada cargo cubre al menos uno de esos frentes.

CENS sigue siendo el primer despliegue. Las demás filiales entran cuando el núcleo tenga un MVP estable y la filial tenga datos accesibles y una célula operativa nombrada.

### 1.1 Personal directivo

| Cargo | Qué decide en el despliegue multi-país | Riesgo del cap. 9 que atiende |
|---|---|---|
| Director del programa de priorización de pérdidas | Meta del programa (kWh recuperados por visita, aporte al índice y cobertura de zonas críticas), presupuesto y orden de entrada de las filiales. | Meta medible y alcance del programa. |
| Gerente de producto analítico | Backlog regional y alcance del MVP por país. Acepta o rechaza funciones que no cambian la decisión operativa. | MVP limitado a lo que resuelve el problema del usuario. |
| Asesor analítico | Valor para la dirección del grupo, prioridad entre filiales y relación entre la métrica del modelo y el resultado de negocio. | Que el negocio entienda la métrica con la que se juzga el sistema. |
| Líder de arquitectura de datos | Visión de producción común para datos, modelos y tableros, de modo que cada filial no arme una plataforma distinta. | Arquitectura apta para producción. |
| Líder de cumplimiento y protección de datos | Reglas de acceso y de uso del score en cada país, a partir de la Ley 1581 en Colombia y de la norma local equivalente. | Datos existentes, accesibles y de uso controlado. |
| Director de gestión de pérdidas del grupo | Adopción del ranking en la operación de distribución y criterio de éxito de negocio del programa. | Confirmación, por quien usa el resultado, de que el sistema resuelve su problema. |

### 1.2 Personal operativo del núcleo regional

Este núcleo es uno solo y sirve a todas las filiales. Conserva los puestos del estado futuro y separa, por la escala, el diseño de la plataforma, la ingeniería de datos y la operación del modelo en producción.

| Cargo | Qué hace | Riesgo del cap. 9 que atiende |
|---|---|---|
| Científico de datos | Mantiene el backlog de experimentos, el score de riesgo y la comparación contra la línea base de visitas. | Investigación con alcance y experimentos acotados. |
| Modelador de datos | Define el modelo de datos común para cruzar comercial, red y medidas, con las variantes de cada filial. | Fuentes de datos identificadas desde el inicio. |
| Arquitecto de datos | Diseña la integración, el rendimiento y los entornos en Azure del estándar regional. | Visión de arquitectura llevada al diseño. |
| Ingeniero de datos | Construye los canales, valida la entrada y deja listos los cruces para el modelo. | Acceso a los datos y validación de lo que entra en producción. |
| Ingeniero de machine learning en producción | Pruebas automatizadas, seguimiento de la calidad del score en operación y reentrenamiento cuando cambia la red o el hurto. | Degradación del modelo en producción. |
| Analista de negocio | Traduce inspección, ranking y normalización a requisitos de las listas. | Conocimiento del proceso y del dominio. |
| Gestor de productos | Opera el backlog con las filiales, registra cambios de alcance y prepara el seguimiento. | Cambios de alcance visibles y priorizados. |
| Especialista GIS | Cruce geográfico, mapas de riesgo y zonas de acceso restringido. | Dominio territorial del problema de pérdidas. |
| Líder de adopción | Acompaña a Distribución y Comercial para que el ranking se use, y recoge por qué una lista no se ejecuta. | Que el usuario vea cómo el sistema resuelve su problema. |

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

Estas tres competencias las debe tener cualquier integrante del equipo de la sección 1, sea directivo, del núcleo regional o de la célula de una filial. No cambian con el cargo. Se toman del material de descriptores comportamentales (confiabilidad, comunicación e iniciativa). En el ejemplo de perfil de cargo aparecen bajo nombres equivalentes, comunicación asertiva y proactividad, como exigencias del puesto con independencia del oficio técnico.

### 2.1 Confiabilidad

En este programa, confiabilidad significa que la persona cumple el compromiso que adquirió y reserva la información que el cargo le confía. Un acceso a SAC, GTECH o SCADA, una fecha de entrega de la lista y el registro del resultado de una visita se cumplen en el plazo acordado. Los datos de usuarios, la ubicación de la red y los acuerdos entre filiales no se comentan fuera del canal de la operación. El score se usa como apoyo a la decisión, con el mismo cuidado en CENS y en una filial de Centroamérica, conforme a la Ley 1581 y a la norma local de protección de datos.

### 2.2 Comunicación

En este programa, comunicación significa que la meta, la lista y el límite del modelo se entienden igual en la dirección, en el equipo analítico, en Comercial y en la cuadrilla. La persona explica en concreto los kWh recuperados por visita, el aporte al índice y la cobertura de zonas críticas, escucha a la filial antes de cerrar un cambio de alcance y ajusta el lenguaje al interlocutor sin cambiar el contenido de la decisión. Esa claridad es la que permite que el negocio juzgue el sistema por el resultado operativo y no por la complejidad del modelo (Dubovikov, 2019).

### 2.3 Iniciativa

En este programa, iniciativa significa anticiparse al requerimiento del cliente interno y mover la meta sin esperar una instrucción por cada excepción. La persona detecta a tiempo que una filial no tiene el dato, que una zona crítica no se puede visitar o que una lista no se está ejecutando, y propone una alternativa que sostenga la recuperación de energía. El riesgo que asume es el que tiene un resultado esperado favorable para la operación. El experimento, el cambio de alcance y la excepción quedan registrados para no perder el hilo del programa.

## 3. Perfiles de cargo

Se elaboran dos perfiles de la lista de la sección 1. El cargo directivo es el director del programa de priorización de pérdidas. El cargo operativo es el científico de datos del núcleo regional. La estructura sigue el ejemplo de perfil de cargo: descripción y objetivo, requerimientos, funciones, responsabilidad y autoridad. Las competencias se desarrollan con cinco descriptores comportamentales tomados del material de apoyo. Donde ese material trae más de cinco descriptores para una competencia, se seleccionan cinco.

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

1. **Pensamiento estratégico**
   - Toma en cuenta el grupo, la organización y el entorno.
   - Identifica oportunidades, amenazas, debilidades y fortalezas de los procesos.
   - Define los indicadores de gestión.
   - Establece criterios claves de evaluación.
   - Define las metas en términos concretos de la relación costo beneficio.

2. **Influencia**
   - Identifica las personas que toman decisiones para influir en ellas.
   - Hace uso del sentido de urgencia para convencer.
   - Utiliza estrategias de influencia interpersonal.
   - Comprende su propio impacto sobre los otros.
   - Describe los resultados positivos de sus propuestas.

3. **Liderazgo**
   - Crea una imagen positiva.
   - Se esfuerza por impresionar favorablemente a los demás.
   - Presenta las situaciones de modo que logre el efecto deseado.
   - Se concibe como capacitador o facilitador.
   - Reconoce las fortalezas y los errores de las personas.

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

1. **Iniciativa**
   - Actúa personal y directamente para alcanzar una meta.
   - Asume riesgos cuando prevé resultados positivos.
   - Se anticipa a los requerimientos de los clientes internos o externos.
   - Genera ideas y explora alternativas más eficaces.
   - Incorpora conocimientos nuevos a su trabajo.

2. **Comunicación**
   - Escucha el punto de vista de los demás.
   - Mantiene una comunicación clara y precisa, ajustándose a la situación.
   - Explica las causas y plantea los fundamentos de sus decisiones y actos.
   - Ante diferencias de ideas mantiene la objetividad y actúa preguntando, escuchando y asimilando la información.
   - Emplea la metáfora, el ejemplo y las analogías.

3. **Autoconcepto sólido**
   - Presenta baja ansiedad al rechazo por parte de los demás.
   - Reconoce las capacidades y límites propios.
   - Realiza un manejo adecuado de sus emociones, expresándolas en función de la situación.
   - Acepta la responsabilidad por los fracasos.
   - Verbaliza acerca de sí mismo de forma congruente con lo que las personas de su entorno dicen sobre él.

En este cargo, el autoconcepto sólido se observa cuando el científico reconoce el límite del score y acepta el experimento que no mejora los kWh recuperados por visita, sin forzar un resultado para sostener el modelo.

## Referencias

[1] Dubovikov, K. (2019). *Managing Data Science: Effective Strategies to Manage Data Science Projects and Build a Sustainable Team*. Cap. 9, *Common Pitfalls of Data Science Projects*. Packt Publishing.
