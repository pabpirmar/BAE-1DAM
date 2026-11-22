# Ejercicio 1- Sistema de gestión de una librería

## Método paso a paso para transformar un modelo E/R

   1. Localiza las entidades del diagrama.
   2. Crea una tabla por cada entidad e incluye sus atributos.
   3. Marca la clave primaria (PK) de cada tabla.
   4. Busca las relaciones 1:N y coloca las FKs en el lado N.
   5. Busca las relaciones N:M y crea las tablas intermedias correspondientes.
   6. Revisa las relaciones 1:1 y decide dónde colocar una FK única.
   7. Comprueba los casos especiales: entidades débiles, reflexivas, jerarquías y ternarias.
   8. Revisa los resultados: ninguna FK debe hacer referencia a un registro inexistente; determina cuáles pueden admitir `NULL` y qué valores deben ser únicos.

## 1. Entidades del modelo

- Provincia
- Localidad
- Cliente
- Autor
- Almacén
- Cesta
- Libro
- Editorial
- Papel
- Ebook

## 2. Tabla por cada entidad con los atributos

<img width="821" height="639" alt="Ejercicio-1-Librería drawio(1)" src="https://github.com/user-attachments/assets/3b0b689d-8ec3-439d-b48e-3ead87aa8c5e" />

## 3. Clave primaria de cada entidad

<img width="782" height="640" alt="Ejercicio-1-Librería-tablas-con-PKs (1)" src="https://github.com/user-attachments/assets/1102f05b-dbd8-4c9a-bd63-d877d30a70bf" />

## 4. Relaciones 1:N

<img width="867" height="640" alt="Ejercicio-1-Librería-tablas-con-PKs (2)" src="https://github.com/user-attachments/assets/0fe9fa2d-456f-4fb3-afd9-75f6de0b9535" />

## 5. Relaciones N:M

<img width="1257" height="740" alt="Ejercicio-1-Librería-tablas-con-PKs (3)" src="https://github.com/user-attachments/assets/15a281b9-af02-4a63-a4a8-67f3b274bc4f" />

## 6. Relaciones 1:1

No hay relaciones 1:1 en el modelo

## 7. Casos especiales

El caso especial de "Reflexiva" lo realice en el paso 4

## 8. Revisión de los resultados

Ninguna FK hace referencia a un registro inexistente

# Ejercicio 2- Sistema de gestión

## 1. Entidades del modelo

- Domiciliación 
- Transacción 
- Cuenta 
- Sucursal 
- Cliente 
- Préstamo 
- Operación

## 2. Tabla por cada entidad con los atributos

<img width="807" height="567" alt="Ejercicio-2-Sistema-gestión-tablas-con-entidades-y-atributos" src="https://github.com/user-attachments/assets/cda3061f-59c2-488b-af96-72e5bbbfb1e6" />

## 3. Clave primaria de cada entidad

<img width="807" height="567" alt="Ejercicio-2-Sistema-gestión-tablas-con-entidades-y-atributos (1)" src="https://github.com/user-attachments/assets/8244da49-2b6b-472d-ab6d-72567831a9e0" />

## 4. Relaciones 1:N

<img width="807" height="567" alt="Ejercicio-2-Sistema-gestión-tablas-con-entidades-y-atributos (2)" src="https://github.com/user-attachments/assets/2404cf58-f611-456b-9c2c-c4e1ca3fc6fd" />

## 5. Relaciones N:M

No puedo realizar la tabla intermedia entre ÚNICO-CUENTA y RECURRENTE-CUENTA porque no sé que entidades tiene ÚNICO y RECURRENTE

<img width="838" height="681" alt="Ejercicio-2-Sistema-gestión-tablas-con-entidades-y-atributos (3)" src="https://github.com/user-attachments/assets/aebecaff-70fa-4e87-a630-f30183a51066" />

## 6. Relaciones 1:1

<img width="838" height="702" alt="Ejercicio-2-Sistema-gestión-tablas-con-entidades-y-atributos (4)" src="https://github.com/user-attachments/assets/0c57d90f-7744-4e35-971d-2d3034897558" />

## 7. Casos especiales

El caso especial de "Reflexiva" lo realice en el paso 6

## 8. Revisión de los resultados

Ninguna FK hace referencia a un registro inexistente
