## 1. Juego de Tronos: las casas de Poniente

### Posibles entidades y relaciones

De cada **casa** se guarda un código, su nombre, su lema y el nombre de su asentamiento principal. Una casa puede existir aunque todavía no tenga personajes registrados.

Cada **personaje** tiene un código, un nombre y una fecha de nacimiento. Su edad se calcula a partir de esa fecha y no se almacena directamente. El título nobiliario es opcional.

Cada personaje _pertenece_a_ una y solo una casa.

**-Entidades:** CASA y PERSONAJE

**-Relación:** pertenece_a

**Justificación:** CASA y PERSONAJE son entidades porque tienen información propia que necesitamos almacenar y se pueden identificar mediante un código. La relación pertenece_a representa que cada personaje forma parte de una casa.

### Frases que describen el problema

| Relación | Lectura directa | Lectura inversa |
|---|---|---|
| pertenece_a | Cada personaje pertenece a una y solo una casa | Cada casa puede tener varios personajes o ninguno |

**Justificación:** Se utilizan estas dos frases para representar la relación desde ambos sentidos y comprender cuántas casas y personajes pueden estar relacionados.

### Modelos de la frase

<img width="652" height="161" alt="ejercicio1_corregido-Página-2 drawio" src="https://github.com/user-attachments/assets/6d6230d8-8d4d-4540-ac82-ccfff346412d" />

**Justificación:** Se representa CASA y PERSONAJE mediante rectángulos y la relación pertenece_a mediante un rombo. Así se muestra gráficamente la regla indicada en el enunciado.

### Estudio de cardinalidad

| Partimos de... | Contamos... | Mínimo y máximo |
|---|---|---|
| CASA | Los personajes que pueden pertenecer a una casa | (0,N) |
| PERSONAJE | A cuántas casas puede pertenecer un personaje | (1,1) |

**Justificación:** Una casa puede tener cero personajes o muchos, por eso su cardinalidad es (0,N). Un personaje debe pertenecer obligatoriamente a una sola casa, por eso su cardinalidad es (1,1).

### Modelo completo E/R

<img width="740" height="236" alt="ejercicio1_corregido drawio" src="https://github.com/user-attachments/assets/3eee2f12-d935-4d03-86aa-4b079f0cb227" />

**Justificación:** Se integran las entidades y la relación en un único diagrama. También se añaden los atributos y sus identificadores, respetando las reglas del enunciado.

### Los atributos y los identificadores

| Entidad | Atributos |
|---|---|
| CASA | Código, nombre, lema, nombre_del_asentamiento_principal |
| PERSONAJE | Código, nombre, fecha_de_nacimiento, edad_derivada, título_nobiliario_opcional |

**Justificación:** Cada entidad tiene un código que permite identificar sus elementos. La edad es derivada porque se calcula utilizando la fecha de nacimiento. El título nobiliario es opcional porque algunos personajes no tienen ninguno.

### Restricciones

- Cada personaje pertenece a una y solo una casa.
- Una casa puede tener cualquier número de personajes registrados, incluso ninguno.
- El título nobiliario es opcional.
- La edad se calcula a partir de la fecha de nacimiento y no se almacena directamente.

**Justificación:** Estas reglas completan la información del modelo y permiten comprobar que el diagrama representa correctamente las condiciones del enunciado.

## 2. Pokémon: la colección de capturas

### Posibles entidades y relaciones

De cada **entrenador** se guarda un código, un nombre y una región de origen. También se mantiene un catálogo de especies Pokémon. Cada especie tiene un número de Pokédex, un nombre y su tipo principal.

Cada **ejemplar** tiene un código propio, un apodo opcional, su nivel actual y la fecha de captura. Cada ejemplar pertenece a un único entrenador y corresponde a una única especie.

**-Entidades:** ENTRENADOR, EJEMPLAR y ESPECIE.

**-Relaciones:** pertenece_a y corresponde_a.

**Justificación:** ENTRENADOR, EJEMPLAR y ESPECIE son entidades porque tienen información propia que necesitamos almacenar y se pueden identificar mediante un código o número único. La relación pertenece_a representa que cada ejemplar pertenece a un entrenador. La relación corresponde_a indica a qué especie pertenece cada ejemplar.

### Frases que describen el problema

| Relación | Lectura directa | Lectura inversa |
|---|---|---|
| pertenece_a | Cada ejemplar pertenece a un único entrenador | Cada entrenador puede tener varios ejemplares o ninguno |
| corresponde_a | Cada ejemplar corresponde a una única especie | Cada especie puede tener varios ejemplares o ninguno |

**Justificación:** Se utilizan estas dos frases para representar cada relación desde ambos sentidos y comprender cuántos ejemplares, entrenadores y especies pueden estar relacionados.

### Modelos de la frase

**Relación pertenece_a:**

<img width="547" height="207" alt="ejercicio1_corregido-Modelo de la frase - Ejercicio 2 drawio" src="https://github.com/user-attachments/assets/5f32eddc-0f23-4228-be86-340f94ec08e6" />

**Relación corresponde_a:**

<img width="547" height="206" alt="ejercicio1_corregido-Página-2 drawio (6)" src="https://github.com/user-attachments/assets/4f459fc5-f1e8-4dd0-9fb9-ab0a941461fc" />

**Justificación:** Se representan las entidades mediante rectángulos y las relaciones mediante rombos. Ambas relaciones son de tipo 1:N, porque un entrenador puede tener varios ejemplares y una especie puede tener varios ejemplares, pero cada ejemplar pertenece a un único entrenador y corresponde a una única especie.

### Estudio de cardinalidad

| Partimos de... | Contamos... | Mínimo y máximo |
|---|---|---|
| ENTRENADOR | Los ejemplares que puede tener un entrenador | (0,N) |
| EJEMPLAR | A cuántos entrenadores pertenece un ejemplar | (1,1) |
| ESPECIE | Los ejemplares que pueden corresponder a una especie | (0,N) |
| EJEMPLAR | A cuántas especies corresponde un ejemplar | (1,1) |

**Justificación:** Un entrenador puede tener cero ejemplares o muchos, por eso su cardinalidad es (0,N). Un ejemplar debe pertenecer obligatoriamente a un único entrenador, por eso su cardinalidad es (1,1).

Una especie puede no tener ningún ejemplar capturado o tener muchos, por eso su cardinalidad es (0,N). Cada ejemplar corresponde obligatoriamente a una única especie, por eso su cardinalidad es (1,1).

### Modelo completo E/R

<img width="1427" height="375" alt="ejercicio1_corregido-Página-2 drawio (7)" src="https://github.com/user-attachments/assets/e2d77103-338c-444c-a37d-135b607287d1" />

**Justificación:** Se integran las tres entidades y sus relaciones en un único diagrama. También se añaden los atributos y sus identificadores, respetando las reglas del enunciado.

### Los atributos y los identificadores

| Entidad | Atributos |
|---|---|
| ENTRENADOR | Código, Nombre, Región_de_origen |
| EJEMPLAR | Código, Apodo_opcional, Nivel_actual, Fecha_de_captura |
| ESPECIE | Número_de_Pokédex, Nombre, Tipo_principal |

**Justificación:** ENTRENADOR y EJEMPLAR tienen un código que permite identificar sus elementos. ESPECIE utiliza el número de Pokédex como identificador, ya que es único para cada especie. El apodo es opcional porque un ejemplar puede no tenerlo.

### Restricciones

- Cada ejemplar pertenece a un único entrenador.
- Cada ejemplar corresponde a una única especie.
- Un entrenador puede tener varios ejemplares o ninguno.
- Una especie puede tener varios ejemplares capturados o ninguno.
- El apodo de un ejemplar es opcional.
- El número de Pokédex identifica de forma única cada especie.

**Justificación:** Estas reglas completan la información del modelo y permiten comprobar que el diagrama representa correctamente las condiciones del enunciado.

## 3. Breaking Bad: personajes y episodios

### Posibles entidades y relaciones

Una guía de Breaking Bad recoge personajes como Walter White, Jesse Pinkman, Saul Goodman y Gus Fring. De cada **personaje** guarda un código, un nombre y una ocupación.

También registra los **episodios** mediante un código único, junto con su título, temporada, número de episodio y duración en minutos.

Un personaje puede aparecer en muchos episodios y un episodio incluye al menos un personaje registrado. La guía anota, para cada aparición concreta, el tiempo aproximado en pantalla y si el personaje tiene un papel principal o secundario en ese episodio. Un personaje recién incorporado a la guía puede no tener todavía apariciones registradas.

**-Entidades:** PERSONAJE y EPISODIO.

**-Relación:** aparece_en.

**Justificación:** PERSONAJE y EPISODIO son entidades porque tienen información propia que necesitamos almacenar y se pueden identificar mediante un código. La relación aparece_en representa las apariciones de los personajes en los episodios. Además, tiene atributos propios porque el tiempo en pantalla y el papel dependen de cada aparición concreta.

### Frases que describen el problema

| Relación | Lectura directa | Lectura inversa |
|---|---|---|
| aparece_en | Cada personaje puede aparecer en muchos episodios o en ninguno | Cada episodio incluye al menos un personaje y puede incluir muchos |

**Justificación:** Se utilizan estas dos frases para representar la relación desde ambos sentidos y comprender cuántos personajes y episodios pueden estar relacionados.

### Modelos de la frase

**Relación aparece_en:**

<img width="882" height="173" alt="ejercicio1_corregido-Modelo frase 2 drawio (2)" src="https://github.com/user-attachments/assets/36189430-582f-4c24-b3f2-ac6976d212ff" />

**Justificación:** Se representan PERSONAJE y EPISODIO mediante rectángulos y la relación aparece_en mediante un rombo. Es una relación N:M porque un personaje puede aparecer en varios episodios y un episodio puede incluir varios personajes.

### Estudio de cardinalidad

| Partimos de... | Contamos... | Mínimo y máximo |
|---|---|---|
| PERSONAJE | Los episodios en los que puede aparecer un personaje | (0,N) |
| EPISODIO | Los personajes que pueden aparecer en un episodio | (1,N) |

**Justificación:** Un personaje puede no tener todavía apariciones registradas o aparecer en muchos episodios, por eso su cardinalidad es (0,N). Un episodio debe incluir al menos un personaje y puede incluir muchos, por eso su cardinalidad es (1,N).

### Modelo completo E/R

<img width="1442" height="470" alt="ejercicio1_corregido-Página-2 drawio (8)" src="https://github.com/user-attachments/assets/268871f2-cd35-4f73-81f8-7492af1fd326" />

**Justificación:** Se integran las dos entidades y la relación en un único diagrama. También se añaden los atributos de las entidades y los atributos propios de la relación aparece_en, respetando las reglas del enunciado.

### Los atributos y los identificadores

| Entidad/Relación | Atributos |
|---|---|
| PERSONAJE | Código, Nombre, Ocupación |
| EPISODIO | Código, Título, Temporada, Número_de_episodio, Duración_en_minutos |
| aparece_en | Tiempo_aproximado_en_pantalla, Papel (principal o secundario) |

**Justificación:** PERSONAJE y EPISODIO tienen un código que permite identificar sus elementos. Los atributos Tiempo_aproximado_en_pantalla y Papel pertenecen a aparece_en porque describen cada aparición concreta de un personaje en un episodio.

### Restricciones

- Un personaje puede aparecer en varios episodios o no tener apariciones registradas.
- Cada episodio debe incluir al menos un personaje registrado.
- El tiempo aproximado en pantalla se guarda para cada aparición.
- El papel puede ser principal o secundario en cada episodio.
- Un personaje puede tener un papel diferente según el episodio.

**Justificación:** Estas reglas completan la información del modelo y permiten comprobar que el diagrama representa correctamente las condiciones del enunciado.

## 4. Minecraft: mundos, construcciones y jugadores

### Posibles entidades y relaciones

De cada **mundo** se guarda un código, un nombre y su fecha de creación. Un mundo puede existir aunque todavía no tenga construcciones.

Cada **construcción** tiene un número, un nombre y una fecha de inicio. El número de construcción solo es único dentro de su mundo, por lo que puede repetirse en mundos diferentes. Una construcción no puede existir sin pertenecer a un mundo.

De cada **jugador** se guarda un código y un nombre de usuario. Los jugadores pueden colaborar en varias construcciones y una construcción puede tener varios jugadores colaboradores. De cada colaboración se guarda la fecha en que comenzó. También puede haber construcciones que todavía no tengan colaboradores.

**-Entidades:** MUNDO, CONSTRUCCIÓN y JUGADOR.

**-Relaciones:** pertenece_a y colabora_en.

**Justificación:** MUNDO, CONSTRUCCIÓN y JUGADOR son entidades porque tienen información propia que necesitamos almacenar. La relación pertenece_a representa que cada construcción pertenece a un mundo. La relación colabora_en representa la colaboración entre jugadores y construcciones.

### Frases que describen el problema

| Relación | Lectura directa | Lectura inversa |

|---|---|---|
| pertenece_a | Cada construcción pertenece a un único mundo | Cada mundo puede tener muchas construcciones o ninguna |
| colabora_en | Cada jugador puede colaborar en varias construcciones o en ninguna | Cada construcción puede tener varios jugadores colaboradores o ninguno |

**Justificación:** Se utilizan estas dos frases para representar cada relación desde ambos sentidos y comprender cuántos elementos pueden estar relacionados.

### Modelos de la frase

**Relación pertenece_a:**

<img width="722" height="154" alt="ejercicio1_corregido-Modelo frase 1 drawio (1)" src="https://github.com/user-attachments/assets/694e2627-d05f-443e-aaf4-c9f5beb47ede" />

**Relación colabora_en:**

<img width="722" height="153" alt="ejercicio1_corregido-Modelo frase 2 drawio (1)" src="https://github.com/user-attachments/assets/8b09e542-878e-4031-98a9-f75c1d2a8400" />

**Justificación:** Se representan MUNDO, CONSTRUCCIÓN y JUGADOR mediante rectángulos y las relaciones pertenece_a y colabora_en mediante rombos. El primer modelo representa una relación 1:N y el segundo una relación N:M.

### Estudio de cardinalidad

| Partimos de... | Contamos... | Mínimo y máximo |
|---|---|---|
| MUNDO | Las construcciones que puede tener un mundo | (0,N) |
| CONSTRUCCIÓN | A cuántos mundos puede pertenecer una construcción | (1,1) |
| JUGADOR | En cuántas construcciones puede colaborar un jugador | (0,N) |
| CONSTRUCCIÓN | Cuántos jugadores pueden colaborar en una construcción | (0,N) |

**Justificación:** Un mundo puede tener cero construcciones o muchas, por eso su cardinalidad es (0,N). Una construcción debe pertenecer obligatoriamente a un único mundo, por eso su cardinalidad es (1,1).

Un jugador puede colaborar en ninguna construcción o en muchas, por eso su cardinalidad es (0,N). Una construcción también puede no tener colaboradores o tener muchos jugadores, por eso su cardinalidad es (0,N).

### Modelo completo E/R

<img width="937" height="427" alt="ejercicio1_corregido-Página 3 - Modelo E-R completo drawio" src="https://github.com/user-attachments/assets/67a88ec7-67b3-4f28-9383-f99b0bd81bbb" />

**Justificación:** Se integran las tres entidades y sus relaciones en un único diagrama. También se añaden los atributos, sus identificadores y el atributo de la relación colabora_en, respetando las reglas del enunciado.

### Los atributos y los identificadores

| Entidad o relación | Atributos |
|---|---|
| MUNDO | Código, nombre, fecha_de_creación |
| CONSTRUCCIÓN | Número, nombre, fecha_de_inicio |
| JUGADOR | Código, nombre_de_usuario |
| colabora_en | fecha_de_inicio_de_la_colaboración |

**Justificación:** MUNDO y JUGADOR tienen un código que permite identificar sus elementos. En CONSTRUCCIÓN, el identificador está formado por el código del mundo y el número de construcción, porque el número solamente es único dentro de cada mundo. La fecha de inicio de la colaboración pertenece a la relación colabora_en porque depende de cada colaboración concreta.

### Restricciones

- Una construcción pertenece obligatoriamente a un único mundo.
- Un mundo puede existir aunque no tenga construcciones.
- Una construcción no puede existir sin su mundo.
- El número de construcción solo es único dentro de su mundo.
- Un jugador puede colaborar en varias construcciones.
- Una construcción puede tener varios jugadores colaboradores o ninguno.
- La fecha de inicio de la colaboración se almacena en la relación colabora_en.

**Justificación:** Estas reglas completan la información del modelo y permiten comprobar que el diagrama representa correctamente las condiciones del enunciado.

## 5. Fortnite: jugadores, escuadrones y partidas

### Posibles entidades y relaciones

De cada **jugador** se guarda un código, un nombre de usuario y su fecha de alta. Un jugador puede pertenecer como máximo a un escuadrón.

De cada **escuadrón** se guarda un código y un nombre. Un escuadrón puede tener varios jugadores o ninguno, y también puede crearse antes de incorporar jugadores.

La aplicación registra **partidas** mediante un código, una fecha, una hora y un modo de juego. Cada partida tiene al menos dos jugadores. Un jugador puede participar en muchas partidas o no haber disputado ninguna. De cada participación se guarda la posición final y el número de eliminaciones. Un jugador solo puede participar una vez en una misma partida.

**-Entidades:** JUGADOR, ESCUADRÓN y PARTIDA.

**-Relaciones:** pertenece_a y participa_en.

**Justificación:** JUGADOR, ESCUADRÓN y PARTIDA son entidades porque tienen información propia que necesitamos almacenar y se pueden identificar mediante un código. La relación pertenece_a representa la pertenencia de los jugadores a los escuadrones. La relación participa_en representa la participación de los jugadores en las partidas.

### Frases que describen el problema

| Relación | Lectura directa | Lectura inversa |
|---|---|---|
| pertenece_a | Cada jugador puede pertenecer como máximo a un escuadrón o a ninguno | Cada escuadrón puede tener varios jugadores o ninguno |
| participa_en | Cada jugador puede participar en muchas partidas o en ninguna | Cada partida debe tener al menos dos jugadores |

**Justificación:** Se utilizan estas cuatro frases para representar las relaciones desde ambos sentidos y comprender cuántos jugadores, escuadrones y partidas pueden estar relacionados.

### Modelos de la frase

**Relación pertenece_a:**

<img width="622" height="140" alt="ejercicio1_corregido-Página 1 - Modelo de frase 1 drawio" src="https://github.com/user-attachments/assets/6b93ba4a-481b-43ba-996d-05f0af2b5107" />

**Relación participa_en:**

<img width="602" height="140" alt="ejercicio1_corregido-Página 2 - Modelo de frase 2 drawio" src="https://github.com/user-attachments/assets/3b23ade8-399b-4c62-b13f-9116ac789f81" />

**Justificación:** Se representan JUGADOR, ESCUADRÓN y PARTIDA mediante rectángulos y las relaciones pertenece_a y participa_en mediante rombos. La primera relación es de tipo 1:N y la segunda es de tipo N:M.

### Estudio de cardinalidad

| Partimos de... | Contamos... | Mínimo y máximo |
|---|---|---|
| ESCUADRÓN | Los jugadores que pueden pertenecer a un escuadrón | (0,N) |
| JUGADOR | A cuántos escuadrones puede pertenecer un jugador | (0,1) |
| JUGADOR | Las partidas en las que puede participar un jugador | (0,N) |
| PARTIDA | Los jugadores que pueden participar en una partida | (2,N) |

**Justificación:** Un escuadrón puede tener cero jugadores o muchos, por eso su cardinalidad es (0,N). Un jugador puede no pertenecer a ningún escuadrón o pertenecer como máximo a uno, por eso su cardinalidad es (0,1).

Un jugador puede no haber disputado ninguna partida o participar en muchas, por eso su cardinalidad es (0,N). Una partida debe tener como mínimo dos jugadores y puede tener muchos, por eso su cardinalidad es (2,N).

### Modelo completo E/R

<img width="1102" height="498" alt="ejercicio1_corregido-Página 3 - Modelo E-R completo drawio (1)" src="https://github.com/user-attachments/assets/d28c26d1-4177-46ea-8f28-7d4fbed8c967" />

**Justificación:** Se integran las tres entidades y sus relaciones en un único diagrama. También se añaden los atributos y sus identificadores, además de los atributos propios de la relación participa_en, respetando las reglas del enunciado.

### Los atributos y los identificadores

| Entidad/Relación | Atributos |
|---|---|
| JUGADOR | Código, Nombre_de_usuario, Fecha_de_alta |
| ESCUADRÓN | Código, Nombre |
| PARTIDA | Código, Fecha, Hora, Modo_de_juego |
| participa_en | Posición_final, Número_de_eliminaciones |

**Justificación:** JUGADOR, ESCUADRÓN y PARTIDA tienen un código que permite identificar sus elementos. Los atributos Posición_final y Número_de_eliminaciones pertenecen a participa_en porque dependen de la participación concreta de un jugador en una partida.

### Restricciones

- Un jugador puede pertenecer como máximo a un escuadrón.
- Un escuadrón puede tener varios jugadores o ninguno.
- Un escuadrón puede crearse antes de incorporar jugadores.
- Cada partida debe tener al menos dos jugadores.
- Un jugador puede participar en muchas partidas o en ninguna.
- Un jugador solo puede participar una vez en una misma partida.
- De cada participación se guarda la posición final y el número de eliminaciones.
- No se registra con qué escuadrón jugó cada participante en cada partida.

**Justificación:** Estas reglas completan la información del modelo y permiten comprobar que el diagrama representa correctamente las condiciones del enunciado.

## 6. Arcane: personajes y vínculos familiares

### Posibles entidades y relaciones

De cada **personaje** se guarda un código, su ciudad de procedencia y su nombre completo, dividido en nombre y apellido. El apellido es opcional.

La enciclopedia también registra los **lugares** que aparecen en la historia. De cada lugar se guarda un código y un nombre.

**-Entidades:**

- **PERSONAJE:** Código, Ciudad_de_procedencia, Nombre y Apellido (opcional).
- **LUGAR:** Código y Nombre.

**-Relaciones:**

- **es_hermano_de:** Relaciona a un personaje con otro personaje que es su hermano.
- **visita:** Relaciona a un personaje con un lugar que visita.

**Justificación:**

PERSONAJE y LUGAR son entidades porque tienen información propia y se identifican mediante un código. La relación es_hermano_de es recursiva porque conecta dos veces la misma entidad (PERSONAJE). La relación visita conecta dos entidades diferentes y tiene un atributo propio: la fecha de la visita.

### Frases que describen el problema

| Relación | Lectura directa | Lectura inversa |
|---|---|---|
| es_hermano_de | Un personaje puede tener varios hermanos o ninguno. | Un personaje puede ser hermano de varios personajes o de ninguno. |
| visita | Un personaje puede visitar varios lugares. | Un lugar puede ser visitado por varios personajes. |

**Justificación:**

La relación es_hermano_de es recursiva y simétrica: si un personaje es hermano de otro, el otro también es hermano del primero. La relación visita es de muchos a muchos porque un personaje puede visitar varios lugares y un lugar puede recibir visitas de varios personajes.

### Modelos de la frase

**Frase 1: es_hermano_de**

<img width="250" height="397" alt="ejercicio1_corregido-Página 1 - Modelo de frase 1 drawio (1)" src="https://github.com/user-attachments/assets/4434f928-129a-4f64-a79c-9ae47b075223" />

Tipo de relación: N:M.

**Justificación:**

Un personaje puede tener varios hermanos registrados o no tener ninguno. La relación conecta dos veces la entidad PERSONAJE, por lo que es recursiva.

**Frase 2: visita**

<img width="842" height="181" alt="ejercicio1_corregido-Página 2 - Modelo de frase 2 drawio (1)" src="https://github.com/user-attachments/assets/a97ab20b-aca7-44be-95f4-c7ebb85f1c2b" />

Tipo de relación: N:M.

**Justificación:**

Un personaje puede visitar varios lugares y un mismo lugar puede ser visitado por varios personajes. Por eso es una relación N:M.

### Estudio de cardinalidad

| Partimos de... | Contamos... | Mínimo y máximo |
|---|---|---|
| PERSONAJE | Los hermanos que puede tener un personaje. | (0,N) |
| PERSONAJE | Los personajes de los que puede ser hermano. | (0,N) |
| PERSONAJE | Los lugares que puede visitar un personaje. | (0,N) |
| LUGAR | Los personajes que pueden visitar un lugar. | (0,N) |

**Justificación:**

En la relación es_hermano_de, un personaje puede no tener hermanos registrados o tener varios. La misma regla se aplica en los dos sentidos porque la relación es simétrica.

En la relación visita, un personaje puede no haber visitado ningún lugar o haber visitado varios. Del mismo modo, un lugar puede no tener visitas registradas o ser visitado por varios personajes.

### Modelo completo E/R

<img width="1122" height="521" alt="ejercicio1_corregido-Página 3 - Modelo E-R completo drawio (2)" src="https://github.com/user-attachments/assets/ba624035-5974-47fc-8454-b2d448bf2657" />

**Justificación:**

El modelo completo reúne las dos entidades y sus relaciones. La relación es_hermano_de conecta PERSONAJE consigo misma, mientras que visita conecta PERSONAJE con LUGAR. La fecha se añade como atributo de la relación visita.

### Los atributos y los identificadores

| Entidad/Relación | Atributos |
|---|---|
| PERSONAJE | **Código (identificador)**, Ciudad_de_procedencia, Nombre, Apellido (opcional) |
| LUGAR | **Código (identificador)**, Nombre |
| visita | Fecha_de_la_visita |

**Justificación:**

Cada personaje y cada lugar tienen un código que los identifica de forma única. El nombre y el apellido del personaje se guardan por separado, ya que el apellido puede no conocerse. La fecha de la visita pertenece a la relación visita porque depende de cada visita concreta entre un personaje y un lugar.

### Restricciones

- Un personaje no puede ser hermano de sí mismo.
- La relación es_hermano_de es simétrica: si A es hermano de B, B también es hermano de A.
- Cada pareja de hermanos debe registrarse una sola vez, sin duplicar la relación en sentido inverso.
- Solo se registra como hermano a otro personaje diferente.
- Se registra como máximo una visita por cada pareja PERSONAJE-LUGAR.
- La fecha de la visita debe corresponder a la cronología de la enciclopedia.

**Justificación:**

Estas restricciones completan el modelo porque algunas reglas no quedan expresadas directamente mediante las cardinalidades. Especialmente, hay que evitar que un personaje sea hermano de sí mismo y que una misma pareja de hermanos aparezca duplicada. También debe evitarse registrar varias visitas para la misma pareja de personaje y lugar.

## 7. Elden Ring: zonas, jefes y victorias

### Posibles entidades y relaciones

De cada **zona** se guarda un código, su nombre y un nivel recomendado.

La guía también registra **jefes**. De cada jefe se guarda un código, su nombre y la cantidad de runas que concede al derrotarlo por primera vez.

Además, se registran **jugadores** mediante un código y un alias.

**-Entidades:**

- **ZONA:** Código, Nombre y Nivel_recomendado.
- **JEFE:** Código, Nombre y Runas_de_la_primera_derrota.
- **JUGADOR:** Código y Alias.

**-Relaciones:**

- **aparece_en:** Relaciona a un jefe con la zona en la que aparece.
- **derrota:** Relaciona a un jugador con un jefe al que ha derrotado.

**Justificación:**

ZONA, JEFE y JUGADOR son entidades porque tienen información propia y se identifican mediante un código. La relación aparece_en conecta cada jefe con su zona. La relación derrota conecta jugadores con jefes y tiene dos atributos propios: la fecha de la primera victoria y el número de intentos necesarios.

### Frases que describen el problema

| Relación | Lectura directa | Lectura inversa |
|---|---|---|
| aparece_en | Cada jefe aparece en una única zona. | Una zona puede tener varios jefes o ninguno. |
| derrota | Un jugador puede derrotar a varios jefes o a ninguno. | Un jefe puede ser derrotado por varios jugadores o por ninguno. |

**Justificación:**

La relación aparece_en es de uno a muchos porque cada jefe pertenece a una sola zona, mientras que una zona puede tener varios jefes. La relación derrota es de muchos a muchos porque un jugador puede derrotar a varios jefes y un mismo jefe puede ser derrotado por varios jugadores.

### Modelos de la frase

**Frase 1: aparece_en**

<img width="832" height="183" alt="ejercicio1_corregido-Página 1 - Modelo de frase 1 drawio (2)" src="https://github.com/user-attachments/assets/1ce58328-968e-4ca5-865a-6d9d319ee2fd" />

Tipo de relación: 1:N.

**Justificación:**

Una zona puede tener varios jefes registrados o no tener ninguno. Sin embargo, cada jefe aparece en una única zona de la guía.

**Frase 2: derrota**

<img width="832" height="183" alt="ejercicio1_corregido-Página 2 - Modelo de frase 2 drawio (2)" src="https://github.com/user-attachments/assets/ee7d79b2-b52c-4df0-b1a6-ec9c2b8702fb" />

Tipo de relación: N:M.

**Justificación:**

Un jugador puede no haber derrotado todavía a ningún jefe o haber derrotado a varios. Del mismo modo, un jefe puede no tener victorias registradas o haber sido derrotado por varios jugadores.

### Estudio de cardinalidad

| Partimos de... | Contamos... | Mínimo y máximo |
|---|---|---|
| ZONA | Los jefes que pueden aparecer en una zona. | (0,N) |
| JEFE | Las zonas en las que puede aparecer un jefe. | (1,1) |
| JUGADOR | Los jefes que puede derrotar un jugador. | (0,N) |
| JEFE | Los jugadores que pueden derrotar a un jefe. | (0,N) |

**Justificación:**

En la relación aparece_en, una zona puede no tener jefes registrados o tener varios. Cada jefe, en cambio, debe aparecer obligatoriamente en una única zona.

En la relación derrota, un jugador nuevo puede no haber derrotado a ningún jefe o haber derrotado a varios. Un jefe también puede no tener victorias registradas o haber sido derrotado por varios jugadores.

### Modelo completo E/R

<img width="1137" height="552" alt="ejercicio1_corregido-Página 3 - Modelo E-R completo drawio (3)" src="https://github.com/user-attachments/assets/5d6a97fb-5e31-4242-b4eb-4affe6339043" />

**Justificación:**

El modelo completo reúne las tres entidades y sus dos relaciones. La relación aparece_en conecta ZONA con JEFE, mientras que derrota conecta JUGADOR con JEFE. La fecha de la primera victoria y el número de intentos se añaden como atributos de la relación derrota.

### Los atributos y los identificadores

| Entidad/Relación | Atributos |
|---|---|
| ZONA | **Código (identificador)**, Nombre, Nivel_recomendado |
| JEFE | **Código (identificador)**, Nombre, Runas_de_la_primera_derrota |
| JUGADOR | **Código (identificador)**, Alias |
| derrota | Fecha_de_la_primera_victoria, Número_de_intentos |

**Justificación:**

Cada zona, jefe y jugador tiene un código que lo identifica de forma única. El nivel recomendado pertenece a ZONA, las runas concedidas por la primera derrota pertenecen a JEFE y el alias pertenece a JUGADOR. La fecha de la primera victoria y el número de intentos pertenecen a la relación derrota porque dependen de cada pareja concreta de jugador y jefe.

### Restricciones

- Cada jefe debe aparecer en una única zona.
- Un jugador solo puede derrotar al mismo jefe una vez en el registro.
- La relación derrota representa una victoria, no cada intento individual.
- La fecha guardada debe ser la de la primera victoria del jugador contra ese jefe.
- El número de intentos debe ser un valor positivo.
- Un jugador puede estar registrado aunque todavía no haya derrotado a ningún jefe.

**Justificación:**

Estas restricciones completan el modelo porque algunas reglas no quedan expresadas directamente mediante las cardinalidades. Especialmente, hay que evitar registrar varias victorias para la misma pareja JUGADOR-JEFE. También se debe guardar la fecha de la primera victoria y el número total de intentos necesarios para conseguirla.


## 8. Valorant: jugadores, agentes y partidas

### Posibles entidades y relaciones

De cada **jugador** se guarda un código y un nombre de usuario. También se registran los **agentes**, de los que se guarda un código, un nombre y un rol.

La aplicación registra además las **partidas** mediante un código, una fecha y un mapa.

Se quiere almacenar qué agente utiliza cada jugador en cada partida. De cada combinación se guarda el número de eliminaciones conseguidas.

**-Entidades:**

- **JUGADOR:** Código y Nombre_de_usuario.
- **AGENTE:** Código, Nombre y Rol.
- **PARTIDA:** Código, Fecha y Mapa.

**-Relaciones:**

- **utiliza:** Relaciona a un jugador, un agente y una partida. Guarda el número de eliminaciones conseguidas.

**Justificación:**

JUGADOR, AGENTE y PARTIDA son entidades porque tienen información propia y se identifican mediante un código. La relación utiliza es ternaria porque conecta tres entidades al mismo tiempo. No se puede representar correctamente mediante una relación entre solo dos entidades, ya que necesitamos saber qué agente utilizó cada jugador en cada partida.

### Frases que describen el problema

| Relación | Lectura directa | Lectura inversa |
|---|---|---|
| utiliza | Un jugador puede utilizar distintos agentes en muchas partidas, pero exactamente un agente en cada partida en la que participa. | Un agente puede ser utilizado por muchos jugadores y aparecer en muchas partidas. Una partida puede registrar a varios jugadores utilizando distintos agentes. |

**Justificación:**

La relación utiliza es ternaria porque intervienen JUGADOR, AGENTE y PARTIDA. Es importante tener en cuenta que cada combinación de jugador y partida tiene asociado exactamente un agente. Sin embargo, un jugador puede utilizar agentes diferentes en partidas distintas.

### Modelos de la frase

**Frase 1: utiliza**

<img width="942" height="297" alt="ejercicio1_corregido-1  Modelo de frase drawio" src="https://github.com/user-attachments/assets/3391ef25-d9fc-4919-8d30-5fdb72eb58cd" />

Relación ternaria: JUGADOR–AGENTE–PARTIDA.

**Justificación:**

La relación necesita las tres entidades para representar correctamente qué agente utiliza un jugador en una partida concreta. Si eliminamos cualquiera de ellas, perderíamos información. Por ejemplo, no sabríamos en qué partida utilizó un jugador un determinado agente.

### Estudio de cardinalidad

| Partimos de... | Contamos... | Mínimo y máximo |
|---|---|---|
| JUGADOR | Las combinaciones de agente y partida en las que puede intervenir un jugador. | (0,N) |
| AGENTE | Las combinaciones de jugador y partida en las que puede utilizarse un agente. | (0,N) |
| PARTIDA | Las combinaciones de jugador y agente que pueden registrarse en una partida. | (1,N) |

**Justificación:**

Un jugador puede estar registrado sin haber participado todavía en ninguna partida, por eso su mínimo es 0. También puede participar en muchas partidas utilizando distintos agentes.

Un agente puede estar registrado aunque todavía no haya sido utilizado por ningún jugador, por eso su mínimo también es 0. Puede aparecer en muchas partidas y ser utilizado por muchos jugadores.

Una partida debe contar con al menos un jugador, por eso su mínimo es 1. También puede registrar a varios jugadores utilizando distintos agentes.

Además, para cada pareja JUGADOR-PARTIDA solo puede existir un agente utilizado. Esta regla debe indicarse como una restricción porque no queda expresada únicamente mediante las cardinalidades generales de la relación ternaria.

### Modelo completo E/R

<img width="1137" height="467" alt="ejercicio1_corregido-2  Modelo E-R completo drawio" src="https://github.com/user-attachments/assets/474acf17-09f5-4f79-858d-8465fb7a187f" />

**Justificación:**

El modelo completo reúne las tres entidades y la relación ternaria utiliza. El número de eliminaciones se añade como atributo de esta relación porque depende de la combinación concreta de jugador, agente y partida.

### Los atributos y los identificadores

| Entidad/Relación | Atributos |
|---|---|
| JUGADOR | **Código (identificador)**, Nombre_de_usuario |
| AGENTE | **Código (identificador)**, Nombre, Rol |
| PARTIDA | **Código (identificador)**, Fecha, Mapa |
| utiliza | Número_de_eliminaciones |

**Justificación:**

Cada jugador, agente y partida tiene un código que lo identifica de forma única. El número de eliminaciones pertenece a la relación utiliza porque depende de qué jugador utilizó qué agente en una partida concreta.

### Restricciones

- Cada jugador que participa en una partida utiliza exactamente un agente en ella.
- Un jugador puede utilizar agentes diferentes en partidas distintas.
- Una partida debe tener al menos un jugador.
- Un jugador puede estar registrado aunque todavía no haya participado en ninguna partida.
- Un agente puede estar registrado aunque todavía no haya sido utilizado.
- El número de eliminaciones debe ser un valor igual o superior a cero.
- No se registran equipos ni rondas.
- Para cada pareja JUGADOR-PARTIDA solo se permite una combinación con un agente.

**Justificación:**

Estas restricciones completan el modelo porque algunas reglas no quedan expresadas directamente mediante las cardinalidades. Especialmente, hay que controlar que un jugador utilice un único agente en cada partida, aunque pueda cambiar de agente en otras partidas. También se debe evitar registrar más de una combinación para la misma pareja JUGADOR-PARTIDA.

## 9. Nintendo: versiones de juegos

### Posibles entidades y relaciones

De cada **juego** se guarda un código, su título y su género. Un juego puede estar registrado aunque todavía no se haya publicado ninguna versión.

El catálogo también registra **consolas**. De cada consola se guarda un código, un nombre y su año de lanzamiento.

Además, se registran **usuarios** mediante un código y un alias. Los usuarios pueden escribir reseñas sobre versiones concretas de los juegos. De cada reseña se guarda un código, una puntuación y un comentario opcional.

**-Entidades:**

- **JUEGO:** Código, Título y Género.
- **CONSOLA:** Código, Nombre y Año_de_lanzamiento.
- **USUARIO:** Código y Alias.
- **RESEÑA:** Código, Puntuación y Comentario (opcional).

**-Relaciones:**

- **tiene_versión:** Relaciona un juego con una consola. Guarda la fecha de lanzamiento y el precio inicial de esa versión.
- **escribe:** Relaciona a un usuario con una reseña.
- **sobre:** Relaciona una reseña con una versión concreta de un juego.

**Justificación:**

JUEGO, CONSOLA y USUARIO son entidades porque tienen información propia y se identifican mediante un código. RESEÑA también es una entidad porque tiene un código propio y atributos propios.

La relación tiene_versión conecta JUEGO con CONSOLA y tiene atributos propios. Las relaciones escribe y sobre conectan las reseñas con el usuario que las escribe y con la versión concreta que valoran.

### Frases que describen el problema

| Relación | Lectura directa | Lectura inversa |
|---|---|---|
| tiene_versión | Un juego puede tener versiones para varias consolas o ninguna. | Una consola puede disponer de muchos juegos o ninguno. |
| escribe | Un usuario puede escribir varias reseñas o ninguna. | Cada reseña pertenece a un único usuario. |
| sobre | Cada reseña se refiere a una única versión de un juego. | Una versión puede recibir varias reseñas o ninguna. |

**Justificación:**

La relación tiene_versión es N:M porque un juego puede tener versiones para varias consolas y una consola puede disponer de muchos juegos.

La relación escribe es 1:N porque un usuario puede escribir varias reseñas, pero cada reseña pertenece a un único usuario.

La relación sobre es 1:N porque una versión puede recibir varias reseñas, pero cada reseña se refiere a una única versión concreta.

### Modelos de la frase

**Frase 1: tiene_versión**

<img width="927" height="131" alt="ejercicio1_corregido-1  Modelo de frase – VERSION drawio" src="https://github.com/user-attachments/assets/f22b381a-2c11-4a5c-b166-3f1a1a7862cd" />

Tipo de relación: N:M.

**Justificación:**

Un juego puede estar registrado aunque todavía no tenga versiones publicadas. Una consola también puede no tener juegos registrados o disponer de muchos. La fecha de lanzamiento y el precio inicial dependen de cada versión concreta.

**Frase 2: escribe**

<img width="877" height="131" alt="ejercicio1_corregido-2  Modelo de frase – ESCRIBE drawio" src="https://github.com/user-attachments/assets/d4cae1fa-6f02-41d4-bbb3-b6f7c0f282c0" />

Tipo de relación: 1:N.

**Justificación:**

Un usuario puede no haber escrito ninguna reseña o haber escrito varias. Cada reseña debe pertenecer obligatoriamente a un único usuario.

**Frase 3: se refiere**

<img width="937" height="562" alt="ejercicio1_corregido-3  Modelo de frase – SE_REFIERE_A drawio" src="https://github.com/user-attachments/assets/fc6ae607-ed6a-4991-b266-05ea03c758b4" />

Tipo de relación: 1:N.

**Justificación:**

Una versión puede recibir varias reseñas o no recibir ninguna. Cada reseña debe referirse a una única versión concreta de un juego.

### Estudio de cardinalidad

| Partimos de... | Contamos... | Mínimo y máximo |
|---|---|---|
| JUEGO | Las consolas para las que puede tener versiones. | (0,N) |
| CONSOLA | Los juegos que puede tener disponibles. | (0,N) |
| USUARIO | Las reseñas que puede escribir un usuario. | (0,N) |
| RESEÑA | Los usuarios a los que pertenece una reseña. | (1,1) |
| VERSIÓN | Las reseñas que puede recibir una versión. | (0,N) |
| RESEÑA | Las versiones a las que se refiere una reseña. | (1,1) |

**Justificación:**

En la relación tiene_versión, un juego puede no tener versiones publicadas o tener varias. Una consola puede no tener juegos registrados o disponer de muchos.

En la relación escribe, un usuario puede no haber escrito reseñas o haber escrito varias. Cada reseña pertenece obligatoriamente a un único usuario.

En la relación sobre, una versión puede no tener reseñas o recibir varias. Cada reseña debe estar relacionada con una única versión.

### Modelo completo E/R

<img width="962" height="707" alt="ejercicio1_corregido-4  Modelo E-R completo drawio" src="https://github.com/user-attachments/assets/aa972390-c09b-403f-8210-2e646409ce97" />

**Justificación:**

El modelo completo reúne las cuatro entidades y sus tres relaciones. La relación tiene_versión conecta JUEGO y CONSOLA, y contiene los atributos Fecha_de_lanzamiento y Precio_inicial. Las relaciones escribe y sobre permiten conocer quién ha escrito cada reseña y a qué versión concreta pertenece.

### Los atributos y los identificadores

| Entidad/Relación | Atributos |
|---|---|
| JUEGO | **Código (identificador)**, Título, Género |
| CONSOLA | **Código (identificador)**, Nombre, Año_de_lanzamiento |
| USUARIO | **Código (identificador)**, Alias |
| RESEÑA | **Código (identificador)**, Puntuación, Comentario (opcional) |
| tiene_versión | Fecha_de_lanzamiento, Precio_inicial |

**Justificación:**

Cada juego, consola, usuario y reseña tiene un código que lo identifica de forma única. La fecha de lanzamiento y el precio inicial pertenecen a la relación tiene_versión porque dependen de cada pareja concreta de juego y consola.

La puntuación y el comentario pertenecen a RESEÑA porque son datos propios de cada valoración.

### Restricciones

- Solo puede existir una versión para cada pareja JUEGO-CONSOLA.
- Un juego puede estar registrado antes de tener versiones publicadas.
- Cada reseña pertenece a un único usuario.
- Cada reseña se refiere a una única versión concreta.
- Un usuario puede escribir varias reseñas, pero como máximo una por cada versión.
- La puntuación debe estar comprendida entre 1 y 10.
- El comentario de una reseña es opcional.
- Una reseña debe referirse a una versión existente, no solamente a un juego.

**Justificación:**

Estas restricciones completan el modelo porque algunas reglas no quedan expresadas directamente mediante las cardinalidades. Especialmente, hay que evitar que se registre más de una versión para la misma pareja de juego y consola y que un usuario escriba varias reseñas sobre una misma versión. También hay que controlar que la puntuación esté entre 1 y 10 y que cada reseña valore una versión concreta.
