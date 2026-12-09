# Actividad 2. Modelos E/R extendidos

# Ejercicio 1. Star Wars: flota de la Alianza Rebelde

## Posibles entidades y relaciones

La Alianza Rebelde necesita organizar la información de los vehículos de su flota, las bases donde se encuentran y las misiones para las que están asignados.

De cada **vehículo** se guarda un código único, un nombre de identificación, el año de fabricación y su estado operativo. Todos los vehículos son terrestres o aéreos. Los vehículos terrestres pueden ser deslizadores, caminantes o no pertenecer a ninguno de esos dos tipos. Los vehículos aéreos tienen una altitud máxima y un tipo de propulsión.

De cada **base** se guarda un código único, un nombre y el planeta donde está situada. Cada vehículo tiene asignada una única base, mientras que una base puede tener varios vehículos o ninguno.

De cada **misión** se guarda un código único, un nombre, un objetivo y una fecha de inicio. Cada misión debe tener uno o varios vehículos asignados. Un vehículo puede no estar asignado a ninguna misión o estar asignado como máximo a una misión activa. De cada asignación se guarda la función que desempeña el vehículo.

**-Entidades:**

- **VEHÍCULO:** Código, Nombre_de_identificación, Año_de_fabricación y Estado_operativo.
- **BASE:** Código, Nombre y Planeta.
- **MISIÓN:** Código, Nombre, Objetivo y Fecha_de_inicio.
- **TERRESTRE:** Subtipo de VEHÍCULO.
- **AÉREO:** Subtipo de VEHÍCULO.
- **DESLIZADOR:** Subtipo de TERRESTRE.
- **CAMINANTE:** Subtipo de TERRESTRE.

**-Relaciones:**

- **pertenece_a:** Relaciona un vehículo con la base a la que está asignado.
- **asignado_a:** Relaciona un vehículo con la misión en la que participa. Guarda la función que desempeña.

**-Especializaciones:**

- VEHÍCULO se especializa en TERRESTRE y AÉREO.
- TERRESTRE se especializa en DESLIZADOR y CAMINANTE.

**Justificación:**

VEHÍCULO, BASE y MISIÓN son entidades porque tienen información propia y se identifican mediante un código único.

TERRESTRE, AÉREO, DESLIZADOR y CAMINANTE son subtipos porque representan clasificaciones de los vehículos y heredan su identificador.

La relación pertenece_a conecta VEHÍCULO con BASE. La relación asignado_a conecta VEHÍCULO con MISIÓN y tiene el atributo función.

### Frases que describen el problema

| Relación | Lectura directa | Lectura inversa |
|---|---|---|
| pertenece_a | Cada vehículo tiene asignada una única base. | Una base puede tener varios vehículos o ninguno. |
| asignado_a | Un vehículo puede no estar asignado a ninguna misión o estar asignado como máximo a una misión activa. | Una misión debe tener uno o varios vehículos asignados. |

**Justificación:**

La relación pertenece_a es de uno a muchos porque cada vehículo pertenece a una única base, mientras que una base puede tener varios vehículos.

La relación asignado_a también es de uno a muchos, pero en este caso una misión puede tener varios vehículos y cada vehículo puede estar asignado como máximo a una misión activa. Además, una misión debe tener al menos un vehículo.

### Modelos de la frase

**Frase 1: pertenece_a**

<img width="992" height="116" alt="ejercicio1_corregido-1  Star Wars – modelo de frase PERTENECE_A drawio" src="https://github.com/user-attachments/assets/0b08bf0a-85fa-481b-a62f-9ae3615c40ce" />

Tipo de relación: 1:N.

**Justificación:**

Una base puede no tener vehículos asignados o tener varios. Sin embargo, cada vehículo debe tener obligatoriamente una única base asignada.

**Frase 2: asignado_a**

<img width="992" height="116" alt="ejercicio1_corregido-2  Star Wars – modelo de frase ASIGNADO_A drawio" src="https://github.com/user-attachments/assets/1ee13e26-d720-438b-94ea-12cb23f241f0" />

Tipo de relación: 1:N.

**Justificación:**

Cada misión debe contar con uno o varios vehículos. Un vehículo puede no participar en ninguna misión o estar asignado como máximo a una misión activa.

### Especializaciones

**Primera especialización: VEHÍCULO**

<img width="522" height="408" alt="ejercicio1_corregido-2  Star Wars – modelo de frase ASIGNADO_A drawio (1)" src="https://github.com/user-attachments/assets/aa993da0-135b-45b9-90e0-d05a116626b7" />

- **Disjunta (d):** Un vehículo no puede ser terrestre y aéreo al mismo tiempo.
- **Total:** Todos los vehículos deben pertenecer obligatoriamente a uno de los dos subtipos.

**Justificación:**

El enunciado indica que todo vehículo de la flota es terrestre o aéreo, que no puede pertenecer a ambos tipos y que ninguno queda fuera de esas categorías. Por eso la especialización es total y disjunta.

**Segunda especialización: TERRESTRE**

<img width="372" height="232" alt="ejercicio1_corregido-2  Star Wars – modelo de frase ASIGNADO_A drawio (2)" src="https://github.com/user-attachments/assets/5f4fa311-3572-40ad-9ca9-fb092a74813d" />

- **Disjunta (d):** Un vehículo terrestre no puede ser deslizador y caminante al mismo tiempo.
- **Parcial:** Un vehículo terrestre puede no pertenecer a ninguno de los dos subtipos.

**Justificación:**

El enunciado permite que existan vehículos terrestres de otros tipos que no sean deslizadores ni caminantes. Sin embargo, si pertenece a uno de esos subtipos, no puede pertenecer al otro. Por eso la especialización es parcial y disjunta.

### Identificación de entidades y fortaleza

| Entidad | Fortaleza | Identificador |
|---|---|---|
| VEHÍCULO | Fuerte | Código |
| BASE | Fuerte | Código |
| MISIÓN | Fuerte | Código |
| TERRESTRE | Subtipo | Hereda el Código de VEHÍCULO |
| AÉREO | Subtipo | Hereda el Código de VEHÍCULO |
| DESLIZADOR | Subtipo | Hereda el Código de VEHÍCULO |
| CAMINANTE | Subtipo | Hereda el Código de VEHÍCULO |

**Justificación:**

VEHÍCULO, BASE y MISIÓN son entidades fuertes porque tienen identificadores propios que permiten reconocerlas de forma independiente.

Los subtipos no son entidades débiles, ya que heredan el identificador de su entidad superior. El código del vehículo sigue identificando al mismo vehículo independientemente de su clasificación.

### Estudio de cardinalidad

| Partimos de... | Contamos... | Mínimo y máximo |
|---|---|---|
| BASE | Los vehículos que puede tener una base. | (0,N) |
| VEHÍCULO | Las bases a las que puede pertenecer un vehículo. | (1,1) |
| MISIÓN | Los vehículos que deben estar asignados a una misión. | (1,N) |
| VEHÍCULO | Las misiones a las que puede estar asignado un vehículo. | (0,1) |

**Justificación:**

En la relación pertenece_a, una base puede no tener ningún vehículo o tener varios, por eso su cardinalidad es (0,N). Cada vehículo debe tener obligatoriamente una única base, por eso su cardinalidad es (1,1).

En la relación asignado_a, cada misión debe tener al menos un vehículo y puede tener varios, por eso su cardinalidad es (1,N). Un vehículo puede no estar asignado a ninguna misión o estarlo a una sola misión activa, por eso su cardinalidad es (0,1).

### Modelo completo E/R

<img width="1297" height="712" alt="ejercicio1_corregido-3  Star Wars – modelo E_R extendido completo drawio" src="https://github.com/user-attachments/assets/10216a37-6466-4c2d-914d-dfa31f3b1ce9" />

**Justificación:**

El modelo completo reúne las tres entidades principales y sus relaciones. También incluye los dos niveles de especialización de VEHÍCULO.

La primera especialización divide los vehículos en terrestres y aéreos. La segunda divide los terrestres en deslizadores y caminantes. Las relaciones permiten representar la base asignada a cada vehículo y la misión en la que participa.

### Los atributos y los identificadores

| Entidad/Relación | Atributos |
|---|---|
| VEHÍCULO | **Código (identificador)**, Nombre_de_identificación, Año_de_fabricación, Estado_operativo |
| BASE | **Código (identificador)**, Nombre, Planeta |
| MISIÓN | **Código (identificador)**, Nombre, Objetivo, Fecha_de_inicio |
| DESLIZADOR | Velocidad_máxima, Número_de_ocupantes |
| CAMINANTE | Número_de_patas, Capacidad_de_transporte |
| AÉREO | Altitud_máxima, Tipo_de_propulsión |
| asignado_a | Función |

**Justificación:**

Cada vehículo, base y misión tiene un código único que lo identifica.

Los atributos de DESLIZADOR, CAMINANTE y AÉREO pertenecen a sus respectivos subtipos porque son características específicas de cada clasificación.

La relación asignado_a tiene el atributo función porque indica el trabajo que desempeña cada vehículo dentro de una misión concreta.

TERRESTRE no necesita atributos propios porque el enunciado no proporciona información adicional específica para ese subtipo.

### Restricciones

- Todo vehículo debe ser terrestre o aéreo.
- Un vehículo no puede ser terrestre y aéreo al mismo tiempo.
- Un vehículo terrestre puede no ser ni deslizador ni caminante.
- Un vehículo terrestre no puede ser deslizador y caminante al mismo tiempo.
- Cada vehículo debe tener asignada una única base.
- Una base puede existir aunque no tenga vehículos.
- Cada misión debe tener al menos un vehículo asignado.
- Un vehículo no puede estar asignado simultáneamente a dos misiones activas.
- La relación asignado_a representa únicamente las asignaciones actuales, no conserva el historial.
- No se registran pilotos, pasajeros, armamento ni daños sufridos durante las misiones.

**Justificación:**

Estas restricciones completan el modelo porque algunas reglas no quedan expresadas directamente mediante las cardinalidades.

Las especializaciones permiten controlar que todos los vehículos sean terrestres o aéreos y que los vehículos terrestres no puedan ser simultáneamente deslizadores y caminantes.

Las cardinalidades impiden que un vehículo no tenga base o esté asignado a varias misiones activas. También garantizan que cada misión tenga al menos un vehículo. Por último, el sistema solo conserva las asignaciones actuales y no guarda las anteriores.


# Ejercicio 2. Stranger Things: investigaciones en Hawkins

### Posibles entidades y relaciones

De cada **agente** se guarda un código único, su nombre, fecha de incorporación y especialidad.

De cada **investigación** se registra un código único, un nombre en clave, una descripción, una fecha de inicio y su estado.

Los agentes pueden participar en varias investigaciones. De cada participación concreta se guarda la función del agente, el turno asignado y la fecha de incorporación al equipo.

Además, cada participación debe estar supervisada por exactamente un agente. Un agente puede supervisar varias participaciones o no supervisar ninguna.

**-Entidades:**

- **AGENTE:** Código, Nombre, Fecha_de_incorporación y Especialidad.
- **INVESTIGACIÓN:** Código, Nombre_en_clave, Descripción, Fecha_de_inicio y Estado.

**-Relaciones:**

- **participa_en:** Relaciona a un agente con una investigación. Guarda la función, el turno y la fecha de incorporación al equipo.
- **supervisa:** Relaciona a un agente supervisor con una participación concreta de otro agente en una investigación.

**-Agregación:**

- Se agrupa AGENTE, la relación participa_en e INVESTIGACIÓN para que esa participación concreta pueda intervenir en la relación supervisa.

**Justificación:**

AGENTE e INVESTIGACIÓN son entidades porque tienen información propia y se identifican mediante un código único.

La relación participa_en conecta agentes con investigaciones y tiene atributos propios porque cada participación puede tener una función, un turno y una fecha de incorporación diferentes.

La relación supervisa necesita una agregación porque no relaciona a un agente con otro de forma general, sino con una participación concreta de ese agente en una investigación determinada.

### Frases que describen el problema

| Relación | Lectura directa | Lectura inversa |
|---|---|---|
| participa_en | Un agente puede participar en varias investigaciones o en ninguna. | Una investigación debe contar con al menos dos agentes. |
| supervisa | Un agente supervisor puede supervisar varias participaciones o ninguna. | Cada participación concreta debe estar supervisada por exactamente un agente. |

**Justificación:**

La relación participa_en es de muchos a muchos porque un agente puede participar en varias investigaciones y cada investigación debe contar con varios agentes.

La relación supervisa conecta un agente supervisor con una participación concreta. Un agente puede supervisar varias participaciones, mientras que cada participación debe tener exactamente un supervisor.

### Modelos de la frase

**Frase 1: participa_en**

<img width="992" height="117" alt="ejercicio1_corregido-4  Stranger Things – modelo de frase PARTICIPA_EN drawio" src="https://github.com/user-attachments/assets/c87cc74b-b048-4540-a20c-4d4c10d1b485" />

Tipo de relación: N:M.

**Justificación:**

Un agente puede no estar asignado a ninguna investigación o participar en varias. Sin embargo, cada investigación debe contar obligatoriamente con al menos dos agentes.

**Frase 2: supervisa**

<img width="1367" height="597" alt="ejercicio1_corregido-6  Stranger Things – modelo E_R extendido completo drawio" src="https://github.com/user-attachments/assets/a7d23282-12d5-4488-8c9c-423c24c89f23" />
<img width="1367" height="597" alt="ejercicio1_corregido-6  Stranger Things – modelo E_R extendido completo drawio" src="https://github.com/user-attachments/assets/a5fb44ce-73c6-4b66-9260-75a9902009e0" />
<img width="542" height="127" alt="ejercicio1_corregido-5  Stranger Things – modelo de frase SUPERVISA drawio (1)" src="https://github.com/user-attachments/assets/c59dd1ab-f0e6-40f2-b788-dc6e9ba1914d" />

Tipo de relación: 1:N.

**Justificación:**

Un agente puede no supervisar ninguna participación o supervisar varias. Sin embargo, cada participación concreta debe tener obligatoriamente un único supervisor.

### Identificación de entidades y fortaleza

| Entidad | Fortaleza | Identificador |
|---|---|---|
| AGENTE | Fuerte | Código |
| INVESTIGACIÓN | Fuerte | Código |

**Justificación:**

AGENTE e INVESTIGACIÓN son entidades fuertes porque tienen identificadores propios y pueden existir de forma independiente.

No hay entidades débiles en este ejercicio. La participación no es una entidad independiente, sino una relación entre AGENTE e INVESTIGACIÓN. La agregación tampoco crea una entidad nueva: simplemente permite utilizar esa relación como una unidad dentro de otra relación.

### Estudio de cardinalidad

| Partimos de... | Contamos... | Mínimo y máximo |
|---|---|---|
| AGENTE | Las investigaciones en las que puede participar un agente. | (0,N) |
| INVESTIGACIÓN | Los agentes que deben participar en una investigación. | (2,N) |
| AGENTE supervisor | Las participaciones que puede supervisar un agente. | (0,N) |
| PARTICIPACIÓN | Los agentes supervisores que puede tener una participación. | (1,1) |

**Justificación:**

En la relación participa_en, un agente puede no participar todavía en ninguna investigación o participar en varias, por eso su cardinalidad es (0,N). Cada investigación debe tener al menos dos agentes y puede tener varios, por eso su cardinalidad es (2,N).

En la relación supervisa, un agente puede no supervisar ninguna participación o supervisar varias, por eso su cardinalidad es (0,N). Cada participación debe estar supervisada obligatoriamente por un único agente, por eso su cardinalidad es (1,1).

### Modelo completo E/R

<img width="1367" height="597" alt="ejercicio1_corregido-6  Stranger Things – modelo E_R extendido completo drawio" src="https://github.com/user-attachments/assets/c345625c-f8d1-427b-9562-103c903be0fc" />

**Justificación:**

El modelo completo reúne las dos entidades y las relaciones participa_en y supervisa.

La relación participa_en conecta AGENTE con INVESTIGACIÓN y contiene los atributos función, turno y fecha de incorporación al equipo.

La agregación agrupa AGENTE, participa_en e INVESTIGACIÓN. De esta manera, supervisa conecta al agente supervisor con una participación concreta y no solamente con otro agente o con una investigación completa.

### Los atributos y los identificadores

| Entidad/Relación | Atributos |
|---|---|
| AGENTE | **Código (identificador)**, Nombre, Fecha_de_incorporación, Especialidad |
| INVESTIGACIÓN | **Código (identificador)**, Nombre_en_clave, Descripción, Fecha_de_inicio, Estado |
| participa_en | Función, Turno, Fecha_de_incorporación_al_equipo |

**Justificación:**

Cada agente y cada investigación tienen un código que los identifica de forma única.

Los atributos función, turno y fecha de incorporación al equipo pertenecen a la relación participa_en porque dependen de cada participación concreta de un agente en una investigación.

La relación supervisa no necesita atributos propios según el enunciado. La agregación tampoco tiene atributos, ya que no es una entidad nueva.

### Restricciones

- Un agente puede estar registrado aunque todavía no participe en ninguna investigación.
- Cada investigación debe tener al menos dos agentes participantes.
- Cada participación debe tener exactamente un supervisor.
- Un agente puede supervisar ninguna, una o varias participaciones.
- Un agente no puede supervisar su propia participación en esa misma investigación.
- La supervisión debe referirse a una participación concreta, no al agente en general ni a toda la investigación.
- El sistema solo registra la composición actual de los equipos.
- No se conserva el historial de participaciones anteriores.
- La agregación no representa una entidad nueva.

**Justificación:**

Estas restricciones completan el modelo porque algunas reglas no quedan expresadas directamente mediante las cardinalidades.

Especialmente, hay que evitar que una participación no tenga supervisor o tenga varios. También debe impedirse que un agente supervise su propia participación en la misma investigación.

La agregación permite representar correctamente la supervisión de una participación concreta. Por último, el sistema conserva únicamente los equipos actuales y no registra participaciones anteriores.


# Ejercicio 3. Jujutsu Kaisen: academia de hechicería

### Posibles entidades y relaciones

De cada **integrante** de la academia se guarda un código único, su nombre y su fecha de incorporación.

Un integrante puede ser estudiante, docente o no desempeñar ninguno de esos dos papeles. También es posible que una misma persona sea estudiante y docente al mismo tiempo.

De los **estudiantes** se registra su curso actual y su nivel de energía maldita. De los **docentes** se guarda su especialidad y sus años de experiencia.

La academia también registra **misiones**, de las que se guarda un código único, una descripción, una fecha y un nivel de peligro.

Cada misión tiene exactamente un docente responsable. Además, en cada misión participa al menos un estudiante. De cada participación se guarda el papel asignado y una evaluación, que puede estar pendiente.

**-Entidades:**

- **INTEGRANTE:** Código, Nombre y Fecha_de_incorporación.
- **ESTUDIANTE:** Curso_actual y Nivel_de_energía_maldita.
- **DOCENTE:** Especialidad y Años_de_experiencia.
- **MISIÓN:** Código, Descripción, Fecha y Nivel_de_peligro.

**-Relaciones:**

- **responsable_de:** Relaciona a un docente con las misiones de las que es responsable.
- **participa_en:** Relaciona a un estudiante con una misión. Guarda el papel asignado y la evaluación.

**-Especialización:**

- INTEGRANTE se especializa en ESTUDIANTE y DOCENTE.

**Justificación:**

INTEGRANTE y MISIÓN son entidades porque tienen información propia y se identifican mediante un código único.

ESTUDIANTE y DOCENTE son subtipos de INTEGRANTE porque representan dos posibles papeles dentro de la academia y heredan su código.

La relación responsable_de conecta DOCENTE con MISIÓN. La relación participa_en conecta ESTUDIANTE con MISIÓN y tiene dos atributos propios: el papel asignado y la evaluación.

### Frases que describen el problema

| Relación | Lectura directa | Lectura inversa |
|---|---|---|
| responsable_de | Cada misión tiene exactamente un docente responsable. | Un docente puede encargarse de varias misiones o de ninguna. |
| participa_en | Un estudiante puede participar en varias misiones o no haber participado todavía en ninguna. | Cada misión debe tener al menos un estudiante participante. |

**Justificación:**

La relación responsable_de es de uno a muchos porque cada misión tiene un único docente responsable, mientras que un docente puede encargarse de varias misiones o de ninguna.

La relación participa_en es de muchos a muchos porque un estudiante puede participar en varias misiones y cada misión debe contar con al menos un estudiante.

### Modelos de la frase

**Frase 1: responsable_de**

<img width="992" height="116" alt="ejercicio1_corregido-7  Jujutsu Kaisen – modelo de frase RESPONSABLE_DE drawio" src="https://github.com/user-attachments/assets/0c298df2-d4d0-497d-9083-2909d146a776" />

Tipo de relación: 1:N.

**Justificación:**

Un docente puede no tener ninguna misión asignada o ser responsable de varias. Sin embargo, cada misión debe tener obligatoriamente un único docente responsable.

**Frase 2: participa_en**

<img width="992" height="116" alt="ejercicio1_corregido-8  Jujutsu Kaisen – modelo de frase PARTICIPA_EN drawio" src="https://github.com/user-attachments/assets/c627e7d6-1014-480a-9e7f-61a952b29320" />

Tipo de relación: N:M.

**Justificación:**

Un estudiante puede no haber participado todavía en ninguna misión o participar en varias. Cada misión debe contar con uno o varios estudiantes.

### Identificación de entidades y fortaleza

| Entidad | Fortaleza | Identificador |
|---|---|---|
| INTEGRANTE | Fuerte | Código |
| MISIÓN | Fuerte | Código |
| ESTUDIANTE | Subtipo | Hereda el Código de INTEGRANTE |
| DOCENTE | Subtipo | Hereda el Código de INTEGRANTE |

**Justificación:**

INTEGRANTE y MISIÓN son entidades fuertes porque tienen identificadores propios y pueden existir de forma independiente.

ESTUDIANTE y DOCENTE no son entidades débiles, sino subtipos de INTEGRANTE. Ambos heredan el código del integrante al que pertenecen y no necesitan identificadores independientes.

La especialización permite que un integrante sea estudiante, docente, ambas cosas o ninguna.

### Estudio de cardinalidad

| Partimos de... | Contamos... | Mínimo y máximo |
|---|---|---|
| DOCENTE | Las misiones de las que puede ser responsable un docente. | (0,N) |
| MISIÓN | Los docentes responsables que puede tener una misión. | (1,1) |
| ESTUDIANTE | Las misiones en las que puede participar un estudiante. | (0,N) |
| MISIÓN | Los estudiantes que deben participar en una misión. | (1,N) |

**Justificación:**

En la relación responsable_de, un docente puede no tener misiones asignadas o ser responsable de varias, por eso su cardinalidad es (0,N). Cada misión debe tener exactamente un docente responsable, por eso su cardinalidad es (1,1).

En la relación participa_en, un estudiante puede no haber participado todavía en ninguna misión o participar en varias, por eso su cardinalidad es (0,N). Cada misión debe tener al menos un estudiante y puede tener varios, por eso su cardinalidad es (1,N).

### Modelo completo E/R

<img width="1067" height="874" alt="ejercicio1_corregido-9  Jujutsu Kaisen – modelo E_R extendido completo drawio" src="https://github.com/user-attachments/assets/d153ee55-2243-4a97-88bf-51bd1c08a5f6" />

**Justificación:**

El modelo completo reúne las entidades, las relaciones y la especialización de INTEGRANTE.

La especialización permite representar que una persona puede ser estudiante, docente, desempeñar ambos papeles o no desempeñar ninguno.

La relación responsable_de conecta DOCENTE con MISIÓN, mientras que participa_en conecta ESTUDIANTE con MISIÓN y contiene los atributos papel asignado y evaluación.

### Los atributos y los identificadores

| Entidad/Relación | Atributos |
|---|---|
| INTEGRANTE | **Código (identificador)**, Nombre, Fecha_de_incorporación |
| ESTUDIANTE | Curso_actual, Nivel_de_energía_maldita |
| DOCENTE | Especialidad, Años_de_experiencia |
| MISIÓN | **Código (identificador)**, Descripción, Fecha, Nivel_de_peligro |
| participa_en | Papel_asignado, Evaluación (opcional) |

**Justificación:**

Cada integrante y cada misión tienen un código que los identifica de forma única.

ESTUDIANTE y DOCENTE heredan el código de INTEGRANTE. Sus atributos propios se guardan en los respectivos subtipos.

Los atributos papel_asignado y evaluación pertenecen a la relación participa_en porque dependen de cada participación concreta de un estudiante en una misión.

La evaluación es opcional porque puede estar pendiente.

### Restricciones

- Un integrante puede no ser estudiante ni docente.
- Un integrante puede ser estudiante y docente al mismo tiempo.
- Cada misión debe tener exactamente un docente responsable.
- Un docente puede ser responsable de varias misiones o de ninguna.
- Cada misión debe tener al menos un estudiante participante.
- Un estudiante puede participar en varias misiones o no haber participado todavía en ninguna.
- Un estudiante solo puede participar una vez en una misma misión.
- La evaluación puede estar pendiente.
- El nivel de energía maldita del estudiante debe ser igual o superior al nivel de peligro de la misión.
- Ambos niveles deben ser números enteros comprendidos entre 1 y 5.

**Justificación:**

Estas restricciones completan el modelo porque algunas reglas no quedan expresadas directamente mediante las cardinalidades.

La especialización debe ser parcial porque un integrante puede no pertenecer a ninguno de los dos subtipos. También debe ser solapada porque una misma persona puede ser estudiante y docente.

Las relaciones garantizan que cada misión tenga exactamente un docente responsable y al menos un estudiante participante.

Por último, hay que comprobar que el nivel de energía maldita del estudiante sea igual o superior al nivel de peligro de la misión. Esta comparación no queda representada únicamente mediante las cardinalidades.
