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

## Referencias

[1] Dubovikov, K. (2019). *Managing Data Science: Effective Strategies to Manage Data Science Projects and Build a Sustainable Team*. Cap. 9, *Common Pitfalls of Data Science Projects*. Packt Publishing.
