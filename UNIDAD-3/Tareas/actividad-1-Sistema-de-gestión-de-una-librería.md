
# Ejercicio 1. Sistema de gestión de una librería

## 1. Localizar las entidades

En el diagrama E/R aparecen las siguientes entidades:

- **PROVINCIA:** Código, Nombre, Densidad.
- **LOCALIDAD:** Código, Nombre, Habitantes.
- **CLIENTE:** NIF, Nombre, Teléfono, Dirección, Email.
- **AUTOR:** Id_autor, Nombre, Dirección, Email.
- **ALMACÉN:** Id_almacén, Teléfono, Dirección.
- **CESTA:** Id_cesta, Datos_compra.
- **LIBRO:** ISBN, Título, Descripción, Año_publicación.
- **EDITORIAL:** Id_editorial, Nombre, Dirección, Teléfono.
- **PAPEL:** Datos, Sitio, Precio.
- **EBOOK:** Tamaño, Precio.

Además, existe una especialización de LIBRO en PAPEL y EBOOK.

## 2. Crear las tablas

Transformamos cada entidad en una tabla, incorporando sus atributos.

PROVINCIA(Código, Nombre, Densidad)

LOCALIDAD(Código, Nombre, Habitantes)

CLIENTE(NIF, Nombre, Teléfono, Dirección, Email)

AUTOR(Id_autor, Nombre, Dirección, Email)

ALMACÉN(Id_almacén, Teléfono, Dirección)

CESTA(Id_cesta, Datos_compra)

LIBRO(ISBN, Título, Descripción, Año_publicación)

EDITORIAL(Id_editorial, Nombre, Dirección, Teléfono)

PAPEL(Datos, Sitio, Precio)

EBOOK(Tamaño, Precio)

**Justificación:** Cada entidad del modelo E/R se transforma en una tabla independiente. Los atributos simples pasan a ser columnas de esas tablas.

## 3. Identificar las claves primarias (PK)

Identificamos los atributos que permiten distinguir de forma única cada registro.

- PROVINCIA: Código (PK).
- LOCALIDAD: Código (PK).
- CLIENTE: NIF (PK).
- AUTOR: Id_autor (PK).
- ALMACÉN: Id_almacén (PK).
- CESTA: Id_cesta (PK).
- LIBRO: ISBN (PK).
- EDITORIAL: Id_editorial (PK).

En PAPEL y EBOOK no aparece un identificador propio. Por tanto, heredarán el ISBN de LIBRO como clave primaria y clave foránea.

**Justificación:** Utilizamos los identificadores indicados en los atributos del enunciado. En los subtipos, el identificador del supertipo permite identificar también sus registros.

## 4. Transformar las relaciones 1:N

Localizamos las relaciones 1:N del diagrama y añadimos la clave primaria del lado 1 como clave foránea en la tabla del lado N.

**Relación PERTENECE entre PROVINCIA y LOCALIDAD**

Una provincia tiene una o varias localidades y cada localidad pertenece a una única provincia.

Añadimos Código_Provincia como FK en LOCALIDAD.

LOCALIDAD(Código PK, Nombre, Habitantes, Código_Provincia FK)

**Relación VIVE entre LOCALIDAD y CLIENTE**

Una localidad puede tener varios clientes y cada cliente vive en una única localidad.

Añadimos Código_Localidad como FK en CLIENTE.

CLIENTE(NIF PK, Nombre, Teléfono, Dirección, Email, Código_Localidad FK)

**Relación VIVE entre LOCALIDAD y AUTOR**

Una localidad puede tener varios autores y cada autor vive en una única localidad.

Añadimos Código_Localidad como FK en AUTOR.

AUTOR(Id_autor PK, Nombre, Dirección, Email, Código_Localidad FK)

**Relación UBICADO EN entre LOCALIDAD y ALMACÉN**

Una localidad puede tener varios almacenes y cada almacén está ubicado en una única localidad.

Añadimos Código_Localidad como FK en ALMACÉN.

ALMACÉN(Id_almacén PK, Teléfono, Dirección, Código_Localidad FK)

**Relación TIENE entre CLIENTE y CESTA**

Un cliente tiene una o varias cestas y cada cesta pertenece a un único cliente.

Añadimos NIF como FK en CESTA.

CESTA(Id_cesta PK, Datos_compra, NIF FK)

**Relación UBICADO EN entre LOCALIDAD y EDITORIAL**

Una localidad puede tener varias editoriales y cada editorial está ubicada en una única localidad.

Añadimos Código_Localidad como FK en EDITORIAL.

EDITORIAL(Id_editorial PK, Nombre, Dirección, Teléfono, Código_Localidad FK)

**Relación reflexiva COLABORA CON de EDITORIAL**

Una editorial puede colaborar con varias editoriales, mientras que cada editorial puede estar relacionada con cero o una editorial en el otro papel de la relación.

Añadimos una clave foránea que apunta a la propia tabla EDITORIAL.

EDITORIAL(Id_editorial PK, Nombre, Dirección, Teléfono, Código_Localidad FK, Id_editorial_colaboradora FK)

La FK Id_editorial_colaboradora referencia a EDITORIAL(Id_editorial) y puede admitir NULL porque su participación es opcional.

**Justificación:** En las relaciones 1:N colocamos la clave foránea en el lado N. En la relación reflexiva, la clave foránea apunta a la misma tabla.

## 5. Transformar las relaciones N:M

Las relaciones N:M necesitan una tabla intermedia que incluya las claves primarias de las entidades participantes como claves foráneas. Normalmente, ambas claves forman una clave primaria compuesta.

**Relación CONTIENE entre CESTA y LIBRO**

Creamos la tabla CONTIENE.

CONTIENE(
    Id_cesta PK, FK,
    ISBN PK, FK,
    Cantidad
)

- Id_cesta referencia a CESTA(Id_cesta).
- ISBN referencia a LIBRO(ISBN).
- Cantidad es un atributo propio de la relación.

**Relación ESCRIBE entre AUTOR y LIBRO**

Creamos la tabla ESCRIBE.

ESCRIBE(
    Id_autor PK, FK,
    ISBN PK, FK
)

- Id_autor referencia a AUTOR(Id_autor).
- ISBN referencia a LIBRO(ISBN).

**Relación PUBLICA entre LIBRO y EDITORIAL**

Creamos la tabla PUBLICA.

PUBLICA(
    ISBN PK, FK,
    Id_editorial PK, FK
)

- ISBN referencia a LIBRO(ISBN).
- Id_editorial referencia a EDITORIAL(Id_editorial).

**Relación ALMACENA entre ALMACÉN y PAPEL**

Creamos la tabla ALMACENA.

ALMACENA(
    Id_almacén PK, FK,
    ISBN PK, FK,
    Stock
)

- Id_almacén referencia a ALMACÉN(Id_almacén).
- ISBN referencia a PAPEL(ISBN).
- Stock es un atributo propio de la relación.

**Justificación:** En las relaciones N:M no basta con colocar una FK en una de las tablas, porque se pueden producir varias correspondencias en ambos sentidos. Por ello, creamos tablas intermedias. Los atributos propios de las relaciones se incorporan a esas tablas.

## 6. Transformar las relaciones 1:1

Revisamos el diagrama para comprobar si existen relaciones 1:1.

En este modelo no aparecen relaciones 1:1 entre entidades independientes.

**Justificación:** No es necesario añadir claves foráneas con restricciones UNIQUE para representar relaciones 1:1.

## 7. Resolver los casos especiales

**Especialización de LIBRO en PAPEL y EBOOK**

El diagrama muestra que LIBRO se especializa en dos subtipos: PAPEL y EBOOK.

Aplicamos la transformación mediante una tabla para el supertipo y otra para cada subtipo.

LIBRO(
    ISBN PK,
    Título,
    Descripción,
    Año_publicación
)

PAPEL(
    ISBN PK, FK,
    Datos,
    Sitio,
    Precio
)

EBOOK(
    ISBN PK, FK,
    Tamaño,
    Precio
)

- PAPEL.ISBN referencia a LIBRO(ISBN).
- EBOOK.ISBN referencia a LIBRO(ISBN).

**Justificación:** Los subtipos heredan la clave primaria del supertipo. Por eso, ISBN funciona simultáneamente como PK y FK en PAPEL y EBOOK.

**Relación reflexiva**

La relación COLABORA CON de EDITORIAL ya se ha transformado en el paso 4 mediante una clave foránea que referencia a la propia tabla.

**Otros casos especiales**

- Entidades débiles: no aparecen.
- Relaciones ternarias: no aparecen.

## 8. Revisar el modelo relacional

Comprobamos las claves y restricciones del modelo:

- Todas las tablas tienen una clave primaria.
- Las claves foráneas hacen referencia a claves primarias existentes.
- Las relaciones N:M utilizan claves primarias compuestas.
- Las relaciones 1:N tienen las claves foráneas en el lado N.
- Las claves foráneas correspondientes a las relaciones obligatorias no admiten NULL.
- Id_editorial_colaboradora puede admitir NULL porque la participación en esa parte de la relación reflexiva es opcional.
- Las tablas PAPEL y EBOOK utilizan ISBN como PK y FK.
- En CONTIENE, la combinación Id_cesta e ISBN no puede repetirse.
- En ESCRIBE, la combinación Id_autor e ISBN no puede repetirse.
- En PUBLICA, la combinación ISBN e Id_editorial no puede repetirse.
- En ALMACENA, la combinación Id_almacén e ISBN no puede repetirse.
- No se necesitan restricciones UNIQUE adicionales para relaciones 1:1, ya que no existen en el diagrama.

**Justificación:** Estas comprobaciones permiten mantener la integridad de los datos y representar correctamente las relaciones y restricciones del modelo E/R original.

# Modelo relacional final – Ejercicio 1

PROVINCIA(
    Código PK,
    Nombre,
    Densidad
)

LOCALIDAD(
    Código PK,
    Nombre,
    Habitantes,
    Código_Provincia FK → PROVINCIA(Código)
)

CLIENTE(
    NIF PK,
    Nombre,
    Teléfono,
    Dirección,
    Email,
    Código_Localidad FK → LOCALIDAD(Código)
)

AUTOR(
    Id_autor PK,
    Nombre,
    Dirección,
    Email,
    Código_Localidad FK → LOCALIDAD(Código)
)

ALMACÉN(
    Id_almacén PK,
    Teléfono,
    Dirección,
    Código_Localidad FK → LOCALIDAD(Código)
)

CESTA(
    Id_cesta PK,
    Datos_compra,
    NIF FK → CLIENTE(NIF)
)

LIBRO(
    ISBN PK,
    Título,
    Descripción,
    Año_publicación
)

EDITORIAL(
    Id_editorial PK,
    Nombre,
    Dirección,
    Teléfono,
    Código_Localidad FK → LOCALIDAD(Código),
    Id_editorial_colaboradora FK → EDITORIAL(Id_editorial)
)

PAPEL(
    ISBN PK, FK → LIBRO(ISBN),
    Datos,
    Sitio,
    Precio
)

EBOOK(
    ISBN PK, FK → LIBRO(ISBN),
    Tamaño,
    Precio
)

CONTIENE(
    Id_cesta PK, FK → CESTA(Id_cesta),
    ISBN PK, FK → LIBRO(ISBN),
    Cantidad
)

ESCRIBE(
    Id_autor PK, FK → AUTOR(Id_autor),
    ISBN PK, FK → LIBRO(ISBN)
)

PUBLICA(
    ISBN PK, FK → LIBRO(ISBN),
    Id_editorial PK, FK → EDITORIAL(Id_editorial)
)

ALMACENA(
    Id_almacén PK, FK → ALMACÉN(Id_almacén),
    ISBN PK, FK → PAPEL(ISBN),
    Stock
)


# Ejercicio 2. Sistema de gestión bancaria

## 1. Localizar las entidades

En el diagrama E/R aparecen las siguientes entidades:

- **DOMICILIACIÓN:** NIF, Nombre, Dirección.
- **TRANSACCIÓN:** Número, Datos, Cantidad.
- **CUENTA:** Código, Saldo.
- **SUCURSAL:** Código, Dirección.
- **CLIENTE:** DNI, Nombre, Teléfono, Email.
- **PRÉSTAMO:** Código, Interés, Plazos, Cantidad.
- **OPERACIÓN:** Tipo.

Además, aparecen los siguientes casos especiales:

- Una especialización de DOMICILIACIÓN en ÚNICO y RECURRENTE.
- La entidad débil TRANSACCIÓN, que depende de CUENTA.
- Una relación reflexiva de OPERACIÓN consigo misma.

## 2. Crear las tablas

Transformamos cada entidad en una tabla e incluimos sus atributos.

DOMICILIACION(NIF, Nombre, Dirección)

CUENTA(Código, Saldo)

SUCURSAL(Código, Dirección)

CLIENTE(DNI, Nombre, Teléfono, Email)

PRESTAMO(Código, Interés, Plazos, Cantidad)

OPERACION(Tipo)

TRANSACCION(Número, Datos, Cantidad)

**Justificación:** Cada entidad del modelo E/R se transforma en una tabla y sus atributos pasan a ser columnas. TRANSACCIÓN también tendrá su tabla, aunque sea una entidad débil.

## 3. Identificar las claves primarias (PK)

Identificamos los atributos que permiten distinguir de forma única cada registro.

- DOMICILIACIÓN: NIF (PK).
- CUENTA: Código (PK).
- SUCURSAL: Código (PK).
- CLIENTE: DNI (PK).
- PRÉSTAMO: Código (PK).
- OPERACIÓN: Tipo (PK, según el atributo disponible).
- TRANSACCIÓN: Número (clave parcial).

En TRANSACCIÓN, al tratarse de una entidad débil, su clave primaria estará formada por el identificador de CUENTA y su clave parcial Número.

**Justificación:** Utilizamos los identificadores indicados en los atributos del enunciado. En la entidad débil necesitamos combinar su clave parcial con la clave de la entidad fuerte para identificar cada registro.

## 4. Transformar las relaciones 1:N

Localizamos las relaciones 1:N del diagrama y colocamos las claves foráneas en el lado N.

**Relación TIENE entre CUENTA y SUCURSAL**

Una sucursal puede tener varias cuentas y cada cuenta pertenece a una única sucursal.

Añadimos el código de la sucursal como FK en CUENTA.

CUENTA(Código PK, Saldo, Código_Sucursal FK)

- Código_Sucursal referencia a SUCURSAL(Código).
- La FK no admite NULL porque cada cuenta debe pertenecer a una sucursal.

**Relación PERTENECE entre CUENTA y TRANSACCIÓN**

Una cuenta puede tener varias transacciones y cada transacción pertenece a una única cuenta.

Al ser TRANSACCIÓN una entidad débil, su transformación se desarrolla en el paso 7.

**Justificación:** En las relaciones 1:N colocamos la clave foránea en la tabla que participa en el lado N. La relación identificadora de TRANSACCIÓN se resuelve junto con su entidad débil.

## 5. Transformar las relaciones N:M

Las relaciones N:M se transforman creando tablas intermedias que contienen las claves foráneas de las entidades participantes.

**Relación OTORGA entre CLIENTE y PRÉSTAMO**

Un cliente puede recibir varios préstamos y un préstamo puede estar relacionado con varios clientes.

Creamos la tabla OTORGA.

OTORGA(
    DNI PK, FK,
    Código_Préstamo PK, FK
)

- DNI referencia a CLIENTE(DNI).
- Código_Préstamo referencia a PRESTAMO(Código).

**Relación HACE entre CLIENTE y OPERACIÓN**

Un cliente puede realizar varias operaciones y una operación puede estar relacionada con varios clientes.

Creamos la tabla HACE.

HACE(
    DNI PK, FK,
    Tipo_Operación PK, FK
)

- DNI referencia a CLIENTE(DNI).
- Tipo_Operación referencia a OPERACION(Tipo).

**Relación DOMICILIAR entre ÚNICO y CUENTA**

Una cuenta puede tener varias domiciliaciones únicas y una domiciliación única puede estar asociada a varias cuentas.

Creamos la tabla DOMICILIA_UNICO.

DOMICILIA_UNICO(
    NIF PK, FK,
    Código_Cuenta PK, FK,
    Importe
)

- NIF referencia a UNICO(NIF).
- Código_Cuenta referencia a CUENTA(Código).
- Importe es un atributo propio de la relación.

**Relación DOMICILIAR entre RECURRENTE y CUENTA**

Una cuenta puede tener varias domiciliaciones recurrentes y una domiciliación recurrente puede estar asociada a varias cuentas.

Creamos la tabla DOMICILIA_RECURRENTE.

DOMICILIA_RECURRENTE(
    NIF PK, FK,
    Código_Cuenta PK, FK,
    Periodicidad
)

- NIF referencia a RECURRENTE(NIF).
- Código_Cuenta referencia a CUENTA(Código).
- Periodicidad es un atributo propio de la relación.

**Justificación:** Las relaciones N:M necesitan tablas intermedias porque una entidad puede relacionarse con varios registros de la otra y viceversa. Los atributos propios de cada relación se incorporan a su tabla intermedia.

## 6. Transformar las relaciones 1:1

**Relación TITULAR entre CUENTA y CLIENTE**

Una cuenta puede tener cero o un cliente titular y un cliente puede ser titular de cero o una cuenta.

Añadimos DNI como clave foránea en CUENTA.

CUENTA(
    Código PK,
    Saldo,
    Código_Sucursal FK,
    DNI_Cliente FK, UNIQUE
)

- DNI_Cliente referencia a CLIENTE(DNI).
- La FK debe ser UNIQUE porque un cliente no puede ser titular de más de una cuenta.
- La FK puede admitir NULL porque la participación es opcional por ambos lados.

**Justificación:** En una relación 1:1 añadimos una clave foránea en una de las tablas y utilizamos UNIQUE para impedir que se repita. Elegimos CUENTA para guardar la referencia al cliente titular.

## 7. Resolver los casos especiales

**Entidad débil TRANSACCIÓN**

TRANSACCIÓN depende de CUENTA para identificarse.

Su clave primaria estará formada por Código_Cuenta y Número.

TRANSACCION(
    Código_Cuenta PK, FK,
    Número PK,
    Datos,
    Cantidad
)

- Código_Cuenta referencia a CUENTA(Código).
- Número es la clave parcial de TRANSACCIÓN.
- La combinación de ambas columnas forma la clave primaria compuesta.

**Justificación:** TRANSACCIÓN es una entidad débil porque necesita la clave de CUENTA para identificarse. Por eso, su clave primaria incluye la clave foránea de la entidad fuerte y su clave parcial.

**Especialización de DOMICILIACIÓN**

DOMICILIACIÓN se especializa en dos subtipos: ÚNICO y RECURRENTE.

Aplicamos una tabla para el supertipo y otra para cada subtipo.

DOMICILIACION(
    NIF PK,
    Nombre,
    Dirección
)

UNICO(
    NIF PK, FK
)

RECURRENTE(
    NIF PK, FK
)

- UNICO.NIF referencia a DOMICILIACION(NIF).
- RECURRENTE.NIF referencia a DOMICILIACION(NIF).

**Justificación:** Los subtipos heredan la clave primaria del supertipo. Por tanto, NIF funciona como PK y FK en ambas tablas.

**Relación reflexiva SE COMPONE de OPERACIÓN**

Una operación puede estar relacionada con otra operación mediante la relación SE COMPONE.

Añadimos una clave foránea que apunta a la propia tabla OPERACION y establecemos una restricción UNIQUE.

OPERACION(
    Tipo PK,
    Tipo_Operacion_Componente FK, UNIQUE
)

- Tipo_Operacion_Componente referencia a OPERACION(Tipo).
- La FK puede admitir NULL porque la participación es opcional.
- UNIQUE impide que se repita el valor de la clave foránea.

**Justificación:** Las relaciones reflexivas 1:1 pueden transformarse utilizando una FK que apunta a la propia tabla. La restricción UNIQUE mantiene la cardinalidad 1:1.

**Otros casos especiales**

- Relaciones ternarias: no aparecen.

## 8. Revisar el modelo relacional

Comprobamos las claves y restricciones del modelo:

- Todas las tablas tienen una clave primaria.
- Las claves foráneas deben hacer referencia a registros existentes.
- Las relaciones N:M tienen tablas intermedias con claves primarias compuestas.
- La relación TITULAR tiene una FK UNIQUE que admite NULL.
- La relación SE COMPONE tiene una FK reflexiva UNIQUE que admite NULL.
- TRANSACCIÓN utiliza una clave primaria compuesta por Código_Cuenta y Número.
- ÚNICO y RECURRENTE heredan el identificador NIF de DOMICILIACIÓN.
- Las FK que representan relaciones obligatorias no deben admitir NULL.
- Las FK que representan participaciones opcionales pueden admitir NULL.
- No se necesitan tablas adicionales para relaciones ternarias porque no existen en el diagrama.

**Justificación:** Estas comprobaciones permiten mantener la integridad referencial y conservar las cardinalidades y restricciones del modelo E/R original.

# Modelo relacional final – Ejercicio 2

DOMICILIACION(
    NIF PK,
    Nombre,
    Dirección
)

UNICO(
    NIF PK, FK → DOMICILIACION(NIF)
)

RECURRENTE(
    NIF PK, FK → DOMICILIACION(NIF)
)

CUENTA(
    Código PK,
    Saldo,
    Código_Sucursal FK → SUCURSAL(Código),
    DNI_Cliente FK, UNIQUE → CLIENTE(DNI)
)

SUCURSAL(
    Código PK,
    Dirección
)

CLIENTE(
    DNI PK,
    Nombre,
    Teléfono,
    Email
)

PRESTAMO(
    Código PK,
    Interés,
    Plazos,
    Cantidad
)

TRANSACCION(
    Código_Cuenta PK, FK → CUENTA(Código),
    Número PK,
    Datos,
    Cantidad
)

OPERACION(
    Tipo PK,
    Tipo_Operacion_Componente FK, UNIQUE → OPERACION(Tipo)
)

OTORGA(
    DNI PK, FK → CLIENTE(DNI),
    Código_Préstamo PK, FK → PRESTAMO(Código)
)

HACE(
    DNI PK, FK → CLIENTE(DNI),
    Tipo_Operación PK, FK → OPERACION(Tipo)
)

DOMICILIA_UNICO(
    NIF PK, FK → UNICO(NIF),
    Código_Cuenta PK, FK → CUENTA(Código),
    Importe
)

DOMICILIA_RECURRENTE(
    NIF PK, FK → RECURRENTE(NIF),
    Código_Cuenta PK, FK → CUENTA(Código),
    Periodicidad
)
