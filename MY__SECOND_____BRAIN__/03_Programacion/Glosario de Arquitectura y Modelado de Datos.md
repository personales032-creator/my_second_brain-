Haremos una recuento de todos lo términos que son necesarios entender para el desarrollo de backend es decir , palabras las cuales nos ayudaran a entender como hacer las tablas en SQL y como puedo mejorar eso.

---
## Entidad (Tabla) 
Es cualquier objeto, persona o concepto del mundo real sobre el cual necesitas guardar datos (**ej. Usuario, Libro, Factura**). En la fase de diseño se llama **Entidad**; cuando la creas en la base de datos, se convierte en una **Tabla**.
![[image-56.png]]
Aquí tenemos un ejemplo mas detallado de lo que es el cual nos servirá para el proceso el cual estamos siguiendo 

---
## ATRIBUTO (COLUMNA/CAMPO)

Es cada característica o propiedad que describe a una entidad. Si tu entidad es **Usuario**, sus atributos son `nombre`, `correo` y `fecha_nacimiento`. En una tabla, son las **columnas**.

![[102613_2143_BasedeDatos2.png|700]]

---
## REGISTRO (FILA/TUPLA)  

Es un elemento individual y real guardado dentro de tu tabla. Por ejemplo, los datos específicos de Juan Pérez ,  juan@email.com, 1998 forman un registro completo (una fila).

![[db-atributo.jpg]]

---

## TIPO DE DATO (DATA TYPE )

Es la regla que define qué formato tiene cada atributo: texto (**VARCHAR**), número entero (**INT**), número con decimales (**DECIMAL**), fecha (**DATE**) o verdadero/falso (**BOOLEAN**).

![[learn_arduino_DataTypes.jpg]]

---

# 2. IDENTIFICADORES Y CONEXIONES

- **Clave Primaria (Primary Key - PK):** Es el atributo único e irrepetible que identifica a un registro para no confundirlo con otro (como tu número de documento de identidad). Suele llamarse **id**
    
- **Clave Foránea (Foreign Key - FK):** Es el atributo que colocas dentro de una tabla para conectarla con la Clave Primaria de otra tabla. Es lo que permite saber, por ejemplo, a qué `Usuario` le pertenece un `Pedido`.
    
- **Relación:** Es el vínculo lógico entre dos o más entidades (ej. **Un autor escribe muchos libros**).
    
- **Cardinalidad:** Define cuántos registros de una tabla se conectan con cuántos de otra. Las tres básicas son **1:1** (Uno a Uno), **1:N** (Uno a Muchos) y **N:M** (Muchos a Muchos).

![[ejemplo.jpg|678]]


---
# 3 CONCEPTOS DE DISEÑO Y OPERACION 

- **Modelo Entidad-Relación (MER / DER):** Es el mapa o diagrama visual donde dibujas tus entidades, atributos y relaciones antes de escribir código.
    
- **Esquema (Schema):** Es el plano estructural completo de tu base de datos ya definido (todas tus tablas, columnas, tipos de datos y restricciones juntas).
    
- **Normalización:** Es el proceso de organizar tus tablas para evitar datos repetidos (redundancia) y errores al actualizar o borrar información.
    
- **CRUD:** Acrónimo de las 4 operaciones básicas que todo software hace sobre una base de datos: **C**reate (Crear/Insertar), **R**ead (Leer/Consultar), **U**pdate (Actualizar) y **D**elete (Borrar).

---
# ESTRUCTURA Y CONFIGURACION DE DATOS (DDL)

- **DROP DATABASE IF EXISTS:** Elimina la base de datos completa solo si ya existe en el servidor, permitiendo reinstalar todo desde cero sin errores de duplicado.
    
- **CREATE DATABASE IF NOT EXISTS:** Crea el contenedor principal del proyecto únicamente si no ha sido creado previamente.
    
- **CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci:** Configura el diccionario de caracteres del motor para guardar tildes, la letra ñ y símbolos en español sin corromper el texto.
    
- **USE:** Selecciona la base de datos recién creada para que todas las tablas siguientes se construyan dentro de ella.
    
- **CREATE TABLE:** Declara una entidad nueva definiendo entre paréntesis el nombre de cada columna, su tipo de dato y sus reglas de validación.


---

# TIPOS DE DATOS (QUE GUARDA CADA COLUMNA )

Elegir el tipo de dato exacto evita desperdiciar memoria RAM y previene errores matemáticos en los cobros:

- **INT:** Guarda números enteros estándar sin decimales, utilizado para llaves primarias, códigos de usuario y minutos de duración.
    
- **BIGINT:** Entero de gran capacidad pensado para tablas que acumulan millones de filas con el tiempo, como la tabla de auditoría.
    
- **TINYINT:** Entero ultraligero de 1 byte de memoria, ideal para guardar los días de la semana del 1 al 7 en los horarios del barbero.
    
- **DECIMAL(10,2):** Almacena números exactos de hasta 10 dígitos en total con 2 decimales, obligatorio para precios y gramos de inventario.
    
- **VARCHAR(n):** Texto de longitud variable con un tope máximo de caracteres, como 100 para nombres o 255 para el hash de contraseña.
    
- **TEXT:** Campo de texto largo sin límite pequeño fijo, reservado para párrafos abiertos como observaciones o notas técnicas del corte.
    
- **ENUM('A', 'B'):** Lista cerrada de valores permitidos; si el código intenta guardar una palabra distinta a las declaradas, MySQL rechaza el registro.
    
- **DATE, TIME y DATETIME:** Guardan por separado solo la fecha (`AAAA-MM-DD`), solo la hora (`HH:MM:SS`) o la fecha y hora combinadas.
    
- **JSON:** Almacena objetos en formato clave-valor dentro de una celda para registrar en auditoría qué datos tenía una venta antes de anularse.

---

## RESTRICCIONES DE COLUMNA (CONSTRAINTS)

Las restricciones son leyes internas que obligan a la base de datos a rechazar datos basura aunque el backend se equivoque:

- **NOT NULL vs NULL:** `NOT NULL` exige que el dato sea obligatorio, mientras que `NULL` permite dejarlo vacío (como `id_cita` en una venta directa sin cita).
    
- **UNIQUE:** Prohíbe valores repetidos en toda la columna, garantizando que dos personas nunca se registren con el mismo correo electrónico.
    
- **DEFAULT:** Asigna un valor automático (como estado `'ACTIVO'` o saldo `0.00`) cuando creas un registro y no envías ese campo.
    
- **CURRENT_TIMESTAMP:** Captura automáticamente la fecha y hora exacta del reloj del servidor en el instante en que se inserta la fila.
    
- **AUTO_INCREMENT:** Suma 1 automáticamente al ID de cada registro nuevo para que el sistema numere las filas sin intervención humana.
    
- **COMMENT:** Guarda una nota de documentación interna dentro de la columna para explicar su propósito al consultar la estructura de la tabla.

---
## LLAVES Y RELACIONES (INTEGRIDAD REFERENCIAL)

Estas instrucciones conectan las 14 tablas entre sí e impiden que queden ventas o citas huérfanas:

- **PRIMARY KEY (Llave Primaria Simple):** Columna que identifica de forma única cada registro dentro de su tabla, como `id_usuario` o `id_venta`.
    
- **PRIMARY KEY Compuesta:** Agrupa dos columnas como llave única, como `(id_servicio, id_producto)`, para impedir que agregues dos veces el mismo insumo a una receta.
    
- **FOREIGN KEY … REFERENCES:** Conecta una columna hija con la llave primaria de una tabla padre, obligando a que el cliente o producto exista previamente.
    
- **ON DELETE CASCADE:** Si borras el registro padre (ej. una cita o servicio), MySQL elimina en cadena sus filas dependientes en las tablas de detalle.
    
- **ON DELETE SET NULL:** Si se elimina el registro padre (una cita), el recibo de venta se conserva intacto cambiando únicamente su casilla `id_cita` a `NULL`.
    
- **Bloqueo por defecto (Sin ON DELETE):** Cuando una llave foránea no lleva `CASCADE` ni `SET NULL` (como de `venta` hacia `usuario`), MySQL bloquea el borrado físico del usuario para proteger la contabilidad.****

---
## RENDIMIENTO Y MOTOR TRANSACCIONAL 

Estas tres cláusulas separan una base de datos académica de una base de datos lista para producción:

- **ENGINE=InnoDB:** Activa el motor transaccional de MySQL/MariaDB que valida llaves foráneas y revierte operaciones completas si ocurre un fallo a mitad de un cobro.
    
- **INDEX (Índices de búsqueda):** Crea una estructura de búsqueda rápida por fechas o barberos para que el sistema filtre la agenda en milisegundos sin leer toda la tabla.
    
- **UNIQUE KEY Compuesta:** Combina varias columnas en una sola regla (barbero, día y hora) para impedir que un empleado registre dos turnos idénticos el mismo día.

