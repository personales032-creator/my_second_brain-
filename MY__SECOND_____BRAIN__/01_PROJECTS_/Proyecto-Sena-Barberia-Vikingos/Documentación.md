 Vikingos Master opera bajo una estructura donde su propietario y barberos asumen múltiples roles simultáneos (atención al cliente, agendamiento, ventas y control de insumos), lo que sumado a sus compromisos académicos genera una alta carga administrativa. Esta dinámica ha proporcionado una dependencia histórica de canales informales de registro, exponiendo al negocio a pérdidas económicas por dobles reservas, pérdida de clientes y desabastecimiento de insumos esenciales.

Debido a estas problemáticas nuestro proyecto (SGC) surge a la transformación digital orientada a optimizar los flujos de trabajos críticos de la organización y asegurándonos de que el software responda estrictamente a los requerimientos evidenciados en el trabajo de campo. 

---
# RF - (REQUISITOS FUNCIONALES)

todo empieza tanto con un resumen y luego empezamos a decir cuales con los requisitos los cuales llevara nuestro software entonces bien empezamos :

| Código | Modulo                 | Nombre del requisito funcional         | Descripción breve                                                                                                                                                   | Prioridad | Rol Autorizado                   |
| ------ | ---------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | -------------------------------- |
| RF-001 | Usuarios/autenticación | Iniciar sesión                         | Autentica al usuario con email y contraseña, validando credenciales contra el hash bcrypt y redirigiendo según su rol.                                              | Alta      | Todos                            |
| RF-002 | Usuarios/autenticación | Cerrar sesión                          | Destruye la sesión activa o token del usuario y bloquea el acceso a rutas privadas mediante el botón atrás del navegador.                                           | Alta      | Todos                            |
| RF-003 | Usuarios/autenticación | Recuperar contraseña                   | Permite restablecer la clave enviando un enlace o código temporal de verificación al correo registrado.                                                             | Media     | Todos                            |
| RF-004 | Usuarios/autenticación | Autorregistro de cliente               | Permite a un cliente nuevo crear su cuenta con nombre, email único, teléfono y contraseña, asignándole rol **CLIENTE** por defecto.                                 | Alta      | Cliente<br><br>(publico)         |
| RF-005 | Usuarios/autenticación | Registrar usuario interno              | Permite al Administrador crear cuentas con rol **BARBERO o ADMINISTRADOR** y definir sus datos básicos.                                                             | Alta      | Administrador                    |
| RF-006 | Usuarios/autenticación | Consultar / Listar Usuarios            | Muestra al Administrador el listado de usuarios con filtros de búsqueda por nombre, rol y estado (ACTIVO/INACTIVO)                                                  | Media     | Administrador                    |
| RF-007 | Usuarios/autenticación | Editar Perfil de Usuario               | Permite a cualquier usuario autenticado actualizar su teléfono, nombre o contraseña sin alterar su rol asignado.                                                    | Media     | Usuario autenticado              |
| RF-008 | Usuarios/autenticación | Desactivar usuario                     | Cambia el estado de un usuario a**INACTIVO** (borrado lógico) para impedir su acceso sin perder el historial de sus citas o ventas .                                | Baja      | Administrador                    |
| RF-009 | Clientes               | Registrar Notas Técnicas del Cliente   | Permite al barbero o administrador guardar observaciones del servicio (ej. tipo de corte o alergias) asociadas a la cita                                            | Media     | Administrador , Barbero          |
| RF-010 | Clientes               | Consultar Historial de Cliente         | Lista cronológicamente los servicios realizados, barberos que lo atendieron, fechas y notas técnicas de un cliente.                                                 | Alta      | Administrador, cliente , barbero |
| RF-011 | Barberos y Horarios    | Registrar Barbero                      | Asocia un usuario con rol **BARBERO** a su perfil laboral registrando su especialidad y fecha de ingreso a la barbería.                                             | Alta      | Administrador                    |
| RF-012 | Barberos y Horarios    | Configurar Horario y Disponibilidad    | Permite definir los días de la semana y bloques de horas laborables del barbero para no cruzar citas con sus estudios.                                              | Alta      | Administrador y Barbero          |
| RF-013 | Catálogo               | Registrar Servicio de Barbería         | Crea un servicio con nombre, precio base, duración en minutos y su receta de insumos asociados para el descuento automático.                                        | Alto      | Administrador                    |
| RF-014 | Catálogo               | Listar / Consultar Servicios           | Muestra el catálogo de servicios activos con sus precios y tiempos estimados de duración para todos los roles.                                                      | Alto      | Todos                            |
| RF-015 | Catálogo               | Editar Servicio de Barbería            | Permite al Administrador actualizar el precio, duración, receta de insumos o cambiar el estado (**ACTIVO/INACTIVO**) de un servicio.                                | Media     | Administrador                    |
| RF-016 | Citas                  | Agendar cita                           | Registra una cita validando que el barbero tenga turno activo (RF-012) y que el rango entre hora de inicio y fin no choque con otra cita.                           | Alta      | Cliente, Administrador           |
| RF-017 | Citas                  | Consultar Disponibilidad de Agenda     | Calcula y muestra los bloques de horaConsultar Disponibilidad de Agendario libres de un barbero en una fecha específica cruzando su turno contra las citas activas. | Alta      | Todos                            |
| RF-018 | Citas                  | Reagendar / Editar Cita                | Modifica la fecha, hora o barbero de una cita pendiente o confirmada, ejecutando de nuevo la validación de disponibilidad.                                          | Media     | Cliente,Administrador            |
| RF-019 | Citas                  | cancelar cita                          | Cambia el estado de una cita a **CANCELADA**, liberando inmediatamente ese bloque de tiempo en la agenda del barbero.                                               | Media     | Clientes , administrador         |
| RF-020 | Citas                  | Confirmar Asistencia / Finalizar Cita  | Cambia el estado de la cita a **FINALIZADA** tras atender al cliente y dispara el descuento automático de insumos (RF-029).                                         | Altas     | Barbero Administrador            |
| RF-021 | Citas                  | Listar Citas por Barbero y Día         | Filtra y ordena cronológicamente la agenda del día para que el barbero o administrador controle los turnos de atención.                                             | Alta      |                                  |
| RF-022 | Inventario             | Registrar Producto de Venta            | Crea artículos comerciales con precio de costo, precio de venta y umbral de stock mínimo.                                                                           | Alta      |                                  |
| RF-023 | Inventario             | Registrar Insumo Operativo             | Registra materiales de trabajo interno definiendo su unidad de medida (unidad, gramo o mililitro).                                                                  | Alta      | Administrador                    |
| RF-024 | Inventario             | Control de Stock y Semáforo Mínimo     | Alerta visualmente en **ROJO** cuando el stock actual de un ítem iguala o baja de su stock mínimo.                                                                  | Alta      | Administrador                    |
| RF-025 | Inventario             | Registrar Entrada / Compra             | Incrementa el stock de un producto o insumo registrando la cantidad comprada y su costo unitario.                                                                   | Alta      | Administrador                    |
| RF-026 | Ventas y Reportes      | Registrar Venta de Producto / Servicio | Procesa el cobro de una cita o producto, registrando el método de pago y el responsable.                                                                            | Alta      | Administrador , Barbero          |
| RF-027 | Ventas y Reportes      | Consultar / Listar Ventas              | Muestra el historial de ventas filtrando por rango de fechas, barbero, método de pago y estado.                                                                     | Alta      | Administrador                    |
| RF-028 | Ventas y Reportes      | Anular Venta                           | Cambia el estado de una venta a **ANULADA**, revierte el stock descontado y guarda el evento en auditoría.                                                          | Baja      | Administrador                    |
| RF-029 | Ventas y Reportes      | Descontar Insumo Automático            | Resta automáticamente del inventario las cantidades de insumos de la receta al finalizar una cita (RF-020) o registrar un servicio por venta directa (RF-033).      | Alta      | Sistema                          |
| RF-030 | Ventas y Reportes      | Generar Reporte Gráfico de Ventas      | Visualiza en gráficas el volumen de ingresos por periodo, servicios más vendidos y rendimiento                                                                      | Media     | Administrador                    |
| RF-031 | Ventas y Reportes      | Generar Comprobante de Venta           | Genera un recibo digital en PDF o vista rápida con el detalle de cobro sin requerir impresora.                                                                      | Alta      | Administrador , Barbero          |
| RF-032 | Ventas y Reportes      | Generar Reporte Neto / Balance         | Calcula la ganancia neta cruzando el total de ventas completadas contra el costo de compras e insumos                                                               | Alta      | Administrador                    |
| RF-033 | Ventas y Reportes      | Registro de venta directa              | Registra un servicio o venta de mostrador al instante sin exigir una cita agendada previamente                                                                      | Alta      | Administrador ,Barbero           |

---
# **Estrategia de requisitos**














---
# CASOS DE USO 

-  1.  **MODULO USUARIOS**

![[modulo usuarios arreglado.drawio.png|700]]

-  2.  **MODULO CLIENTES**
![[MODULO CLIENTES.drawio.png|700]]

- 3. MODULO BARBEROS Y HORARIOS 
![[MODULO BARBERO Y HORARIOS.drawio.png]]

- 4. **MODULO CATALAGO** 
 ![[MODULO CATALOGO Y SERVICIOS.drawio.png|696]]

- 5. **MODULO CITAS**
![[MODULO CITAS Y AGENDAMIENTO.drawio.png|700]]

- 6.**MODULO INVENTARIO**
![[MODULO INVENTARIO.drawio.png|700]]

- 7. MODULO **VENTAS Y REPORTES**

![[modulo ventas y reportes mejorado.drawio.png]]

---
# RFN (REQUISITOS NO FUNCIONALES)

recuerda que un **RFN**  es es una  condición, atributo de calidad o restricción que especifica _cómo_ debe funcionar un sistema de software, en lugar de describir "qué" por ejemplo :

## Principales tipos y ejemplos

- **Rendimiento (Performance):** Define la velocidad o la capacidad de respuesta del sistema.
    - _Ejemplo:_ El sistema deberá cargar los resultados de búsqueda en un máximo de 2 segundos.
- **Seguridad:** Protege el sistema y los datos contra accesos no autorizados.
    - _Ejemplo:_ «Los datos de los usuarios deben estar cifrados con AES-256 y utilizar autenticación multifactor (2FA).

- **Disponibilidad y Fiabilidad:** El tiempo que el sistema debe estar operativo y su capacidad para recuperarse de fallos.
    - _Ejemplo:_ El tiempo de actividad (_uptime_) del servicio debe ser del 99,95% anual». 
- **Escalabilidad:** La capacidad del sistema para manejar un crecimiento en la carga de trabajo o en el número de usuarios.
    - _Ejemplo:_ La plataforma debe soportar hasta 10,000 usuarios concurrentes sin degradación del servicio. 

- **Mantenibilidad y Portabilidad:** Facilidad para corregir errores, actualizar el código o hacer que funcione en distintas plataformas.
    - _Ejemplo:_ La aplicación debe ser compatible con dispositivos iOS y Android. 

- **Usabilidad:** Qué tan fácil es para el usuario aprender y utilizar la interfaz.
    - _Ejemplo:_ Un usuario nuevo debe poder completar el registro en menos de tres pasos. 



Ay que tenerlo muy en cuenta ya que este aveces se me complica pensando ingenuamente que es lo del local es decir , los sevicios de la luz agua etc eso es un rotunfo **NO** no olvidar eso.

| Código  | Categoría      | Nombre del Requisito             | Especificación técnica                                                                                                                                                                                                                 |
| ------- | -------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RNF-001 | Seguridad      | Cifrado y Autenticación          | Las contraseñas **deben** almacenarse cifradas mediante el algoritmo hash bcrypt (costo ). Toda comunicación cliente-servidor **debe** usarse bajo el protocolo HTTPS/TLS 1.3                                                          |
| RNF-002 | Usabilidad     | Diseño Responsivo (Mobile First) | La interfaz **debe** adaptarse fluida y responsive en pantallas desde 360px de ancho (smartphones) hasta 1920px (escritorio), logrando una tasa de completitud de tareas por el usuario en menos de 3 minutos sin entrenamiento previo |
| RNF-003 | Rendimiento    | Tiempo de Respuesta              | Las peticiones del Dashboard y la consulta de disponibilidad de agenda **deben** responder en un tiempo menor a 1.5 segundos bajo una carga normal de operación.                                                                       |
| RNF-004 | Fiabilidad     | Disponibilidad (Uptime)          | El servicio web **debe** mantener una disponibilidad del 99.0% en horario operativo comercial (lunes a Domingo de 8:00 AM a 9:00 PM).                                                                                                  |
| RNF-005 | Mantenibilidad | Arquitectura MVC / Limpieza      | El código fuente **debe** implementarse siguiendo el patrón de arquitectura Modelo-Vista-Controlador (MVC), documentando las clases, rutas y métodos bajo el estándar JSDoc.                                                           |
| RNF-006 | Integridad     | Auditoría de Transacciones       | El sistema **debe** implementar registros de auditoría (logs) que almacenen fecha, hora, usuario e IP de cada modificación o anulación realizada en los módulos de ventas e inventario                                                 |

---
