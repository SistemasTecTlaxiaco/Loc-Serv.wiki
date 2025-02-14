
## 1.  Requisitos de almacenamiento de información

| **RI–001**               | **Gestión de servicios ofrecidos** |
|--------------------------|-------------------------------------|
| **Versión**              | 1.0 (31/10/2024)                   |
| **Autores**              | Ana Kimberly |
| **Fuentes**              | Investigación académica |
| **Objetivos asociados**  | OBJ–01                              |
| **Requisitos asociados** | Ninguno                             |
| **Descripción**          | El sistema deberá almacenar la información correspondiente a los servicios ofrecidos (plomería, jardinería, etc.). |
| **Datos específicos**    | - Descripción del servicio<br>- Requisitos del servicio<br>- Horario de disponibilidad<br>- Precio |
| **Intervalo temporal**   | Pasado y presente                  |
| **Importancia**          | Alta                                |
| **Urgencia**             | Media                               |
| **Estado**               | En desarrollo                       |
| **Estabilidad**          | Alta                                |
| **Comentarios**          | Ninguno                             |


| **RI–002**               | **Gestión de usuarios prestadores de servicios** |
|--------------------------|--------------------------------------------------|
| **Versión**              | 1.0 (31/10/2024)                                 |
| **Autores**              | Ameli Reyes  |
| **Fuentes**              | Investigación académica |
| **Objetivos asociados**  | OBJ–02                                            |
| **Requisitos asociados** | Ninguno                                           |
| **Descripción**          | El sistema deberá almacenar información sobre los prestadores de servicios registrados, incluyendo sus verificaciones y requisitos cumplidos. |
| **Datos específicos**    | - Nombre del prestador<br>- Verificación del perfil<br>- Experiencia<br>- Calificación promedio |
| **Intervalo temporal**   | Solo presente                                    |
| **Importancia**          | Alta                                             |
| **Urgencia**             | Alta                                             |
| **Estado**               | En desarrollo                                    |
| **Estabilidad**          | Alta                                             |
| **Comentarios**          | Ninguno                                          |

| **RI–003**               | **Gestión de solicitudes de servicios** |
|--------------------------|-----------------------------------------|
| **Versión**              | 1.0 (31/10/2024)                       |
| **Autores**              | Vanessa |
| **Fuentes**              | Investigación académica |
| **Objetivos asociados**  | OBJ–03                                  |
| **Requisitos asociados** | Ninguno                                 |
| **Descripción**          | El sistema deberá almacenar la información de solicitudes de servicios realizadas por los usuarios. |
| **Datos específicos**    | - ID de solicitud<br>- Tipo de servicio<br>- Fecha y hora de solicitud<br>- Usuario solicitante |
| **Intervalo temporal**   | Solo presente                           |
| **Importancia**          | Alta                                    |
| **Urgencia**             | Alta                                    |
| **Estado**               | En desarrollo                           |
| **Estabilidad**          | Alta                                    |
| **Comentarios**          | Ninguno                                 |


| **RI–004**               | **Gestión de programación de servicios** |
|--------------------------|------------------------------------------|
| **Versión**              | 1.0 (31/10/2024)                        |
| **Autores**              | Ameli Reyes   |
| **Fuentes**              | Investigación académica |
| **Objetivos asociados**  | OBJ–04                                   |
| **Requisitos asociados** | Ninguno                                  |
| **Descripción**          | El sistema deberá almacenar la información relacionada con la programación de servicios. |
| **Datos específicos**    | - ID del servicio<br>- Fecha y hora programada<br>- Ubicación<br>- Confirmación del prestador |
| **Intervalo temporal**   | Solo presente                            |
| **Importancia**          | Media                                    |
| **Urgencia**             | Media                                    |
| **Estado**               | En desarrollo                            |
| **Estabilidad**          | Alta                                     |
| **Comentarios**          | Ninguno                                  |


## 2.  Requisitos funcionales

| **RF–001**            | Solicitar servicio                                    |
|------------------------|-------------------------------------------------------|
| **Versión**            | 1.0 (31/10/2024)                                      |
| **Autores**            | Ana Kimberly                                          |
| **Fuentes**            | Documentación del proyecto                            |
| **Objetivos asociados**| • OBJ–03 Gestionar las solicitudes de servicios       |
| **Requisitos asociados**| • RX–001 Registro de usuarios                        |
| **Descripción**        | El sistema deberá comportarse tal como se describe en el siguiente caso de uso: Solicitar servicio, cuando un usuario registrado desee contratar un servicio. |
| **Precondición**       | El usuario debe estar registrado y autenticado en la plataforma. |
| **Secuencia normal**   |                                                       |
| Paso                   | Acción                                                |
| p1                     | El usuario selecciona el servicio deseado de la lista de servicios disponibles. |
| p2                     | El sistema muestra los detalles del servicio y las opciones de contratación. |
| p3                     | El usuario confirma la solicitud del servicio.        |
| p4                     | El sistema registra la solicitud y envía una notificación al prestador del servicio. |
| **Postcondición**      | La solicitud de servicio queda registrada en el sistema y se notifica al prestador de servicio. |
| **Excepciones**        |                                                       |
| Paso                   | Acción                                                |
| pi                     | Si el usuario no está autenticado, el sistema le solicita iniciar sesión antes de continuar. |
| pj                     | Si el servicio no está disponible, el sistema muestra un mensaje de indisponibilidad. |
| **Rendimiento**        |                                                       |
| Paso                   | Cota de tiempo                                        |
| q1                     | La respuesta del sistema al mostrar detalles debe ser en menos de 2 segundos. |
| **Frecuencia esperada**| 50 veces / día                                        |
| **Importancia**        | Alta                                                  |
| **Urgencia**           | Media                                                 |
| **Estado**             | Aprobado                                              |
| **Estabilidad**        | Alta                                                  |
| **Comentarios**        | Este caso de uso es fundamental para la funcionalidad del sistema y debe mantenerse actualizado según los cambios en el catálogo de servicios. |


| **RF–002**             | Registro de usuarios                              |
|------------------------|-------------------------------------------------------|
| **Versión**            | 1.0 (31/10/2024)                                      |
| **Autores**            | Ameli Reyes                                           |
| **Fuentes**            | Documentación del proyecto                            |
| **Objetivos asociados**| • OBJ–02 Gestionar a los usuarios prestadores de servicios |
| **Requisitos asociados**| • RX–002 Verificación de usuarios                    |
| **Descripción**        | El sistema debe permitir que nuevos usuarios se registren proporcionando información personal y de contacto para acceder a la plataforma. |
| **Precondición**       | El usuario debe proporcionar información válida de contacto y aceptar los términos de servicio. |
| **Secuencia normal**   |                                                       |
| Paso                   | Acción                                                |
| p1                     | El usuario accede a la página de registro.            |
| p2                     | El sistema presenta un formulario de registro con los campos requeridos. |
| p3                     | El usuario completa el formulario y envía la información. |
| p4                     | El sistema verifica la información y registra al usuario. |
| **Postcondición**      | El usuario queda registrado en el sistema y puede acceder a su cuenta. |
| **Excepciones**        |                                                       |
| Paso                   | Acción                                                |
| pi                     | Si el usuario no completa todos los campos, el sistema muestra un mensaje de error. |
| pj                     | Si el correo electrónico ya está en uso, el sistema solicita un correo alternativo. |
| **Rendimiento**        |                                                       |
| Paso                   | Cota de tiempo                                        |
| q1                     | La respuesta del sistema tras enviar el formulario debe ser en menos de 3 segundos. |
| **Frecuencia esperada**| 20 veces / día                                        |
| **Importancia**        | Alta                                                  |
| **Urgencia**           | Alta                                                  |
| **Estado**             | Aprobado                                              |
| **Estabilidad**        | Alta                                                  |
| **Comentarios**        | Este caso de uso es esencial para la funcionalidad del sistema y la captación de nuevos usuarios. |


| **RF–003**           | Verificación de usuarios                              |
|------------------------|-------------------------------------------------------|
| **Versión**            | 1.0 (31/10/2024)                                      |
| **Autores**            | Vanessa                                               |
| **Fuentes**            | Documentación del proyecto                            |
| **Objetivos asociados**| • OBJ–02 Gestionar a los usuarios prestadores de servicios |
| **Requisitos asociados**| • RX–003 Autenticación                               |
| **Descripción**        | El sistema debe verificar a los usuarios mediante la validación de su identidad y la revisión de sus credenciales. |
| **Precondición**       | El usuario debe estar registrado y haber proporcionado la documentación requerida. |
| **Secuencia normal**   |                                                       |
| Paso                   | Acción                                                |
| p1                     | El sistema envía una solicitud de verificación al usuario. |
| p2                     | El usuario proporciona los documentos requeridos.     |
| p3                     | El sistema revisa y valida la autenticidad de los documentos. |
| p4                     | El sistema aprueba o rechaza la verificación.         |
| **Postcondición**      | El usuario queda verificado y puede ofrecer servicios en la plataforma. |
| **Excepciones**        |                                                       |
| Paso                   | Acción                                                |
| pi                     | Si los documentos no son válidos, el sistema rechaza la verificación y solicita nuevos documentos. |
| pj                     | Si el sistema no puede verificar los documentos, se envía una notificación para revisión manual. |
| **Rendimiento**        |                                                       |
| Paso                   | Cota de tiempo                                        |
| q1                     | La verificación automática debe completarse en menos de 10 segundos. |
| **Frecuencia esperada**| 10 veces / semana                                     |
| **Importancia**        | Media                                                 |
| **Urgencia**           | Alta                                                  |
| **Estado**             | Aprobado                                              |
| **Estabilidad**        | Alta                                                  |
| **Comentarios**        | La verificación es importante para mantener la calidad y confianza en la plataforma. |


| **RF–004**             | Calificación de servicios                         |
|------------------------|-------------------------------------------------------|
| **Versión**            | 1.0 (31/10/2024)                                      |
| **Autores**            | Ameli Reyes                                           |
| **Fuentes**            | Documentación del proyecto                            |
| **Objetivos asociados**| • OBJ–01 Gestionar los servicios ofrecidos por los usuarios |
| **Requisitos asociados**| • RX–004 Solicitud de servicio                       |
| **Descripción**        | El sistema debe permitir que los usuarios califiquen los servicios que han recibido, proporcionando una puntuación y comentarios. |
| **Precondición**       | El usuario debe haber completado la transacción de servicio para poder calificarlo. |
| **Secuencia normal**   |                                                       |
| Paso                   | Acción                                                |
| p1                     | El usuario accede a la sección de calificación en su cuenta. |
| p2                     | El sistema presenta un formulario para calificar el servicio y añadir comentarios. |
| p3                     | El usuario completa y envía la calificación.          |
| p4                     | El sistema registra la calificación y la asocia con el perfil del prestador de servicios. |
| **Postcondición**      | La calificación queda registrada y es visible en el perfil del prestador. |
| **Excepciones**        |                                                       |
| Paso                   | Acción                                                |
| pi                     | Si el usuario no completa la calificación, el sistema le recuerda que puede completarla más tarde. |
| pj                     | Si ocurre un error al registrar la calificación, el sistema solicita intentar más tarde. |
| **Rendimiento**        |                                                       |
| Paso                   | Cota de tiempo                                        |
| q1                     | La respuesta del sistema al enviar la calificación debe ser en menos de 2 segundos. |
| **Frecuencia esperada**| 30 veces / día                                        |
| **Importancia**        | Alta                                                  |
| **Urgencia**           | Media                                                 |
| **Estado**             | Aprobado                                              |
| **Estabilidad**        | Alta                                                  |
| **Comentarios**        | Este caso de uso es fundamental para retroalimentar a los prestadores de servicios y mejorar la experiencia del usuario. |


| **RF-05**               | **Buscar**                                                                                 |
|-------------------------|---------------------------------------------------------------------------------------------|
| **Versión**             | 1.0 (21/11/2024)                                                                           |
| **Autores**             | [Ana Kimberly] (Organización del proyecto)                                                |
| **Fuentes**             | Documentación del proyecto                                                                 |
| **Objetivos asociados** | - OBJ–03 Permitir la búsqueda eficiente de información dentro del sistema                  |
| **Requisitos asociados**| - RX–03 Requisitos relacionados                                                            |
| **Descripción**         | El sistema deberá permitir al usuario realizar búsquedas específicas de datos dentro de la plataforma. |
| **Precondición**        | El usuario debe estar autenticado en el sistema para realizar búsquedas personalizadas.    |
| **Secuencia normal**    | **Paso** | **Acción**                                                                      |
| p1                      | El usuario accede a la barra de búsqueda.                                                 |
| p2                      | Introduce palabras clave relacionadas con los datos que desea encontrar.                  |
| p3                      | El sistema realiza la búsqueda y muestra los resultados relevantes.                       |
| p4                      | El usuario selecciona el resultado deseado para obtener más detalles.                     |
| **Postcondición**       | Los resultados relevantes se presentan al usuario.                                         |
| **Excepciones**         | **Paso** | **Acción**                                                                      |
| pi                      | Si no se encuentran resultados, el sistema muestra un mensaje indicando la ausencia de coincidencias. |
| **Rendimiento**         | **Paso** | **Cota de tiempo**                                                              |
| q1                      | Menos de 2 segundos para mostrar resultados tras la búsqueda.                              |
| **Frecuencia esperada** | Frecuente (varias veces al día)                                                            |
| **Importancia**         | Alta                                                                                       |
| **Urgencia**            | Media                                                                                      |
| **Estado**              | Pendiente de aprobación                                                                    |
| **Estabilidad**         | Alta                                                                                       |
| **Comentarios**         | La funcionalidad de búsqueda es fundamental para garantizar la accesibilidad y eficiencia en el uso del sistema. |




| **RF–005**          | Actualización de datos                                                                                |
|---------------------|-------------------------------------------------------------------------------------------------------|
| **Versión**         | 1.0 (31/10/2024)                                                                                      |
| **Autores**         | Vanessa (Organización del proyecto)                                                                   |
| **Fuentes**         | Documentación del proyecto                                                                            |
| **Objetivos asociados** | • OBJ–03 Mantener actualizada la información del usuario                                          |
| **Requisitos asociados** | • RX–004 Edición de perfil                                                                       |
| **Descripción**     | El sistema deberá permitir que los usuarios actualicen su información personal y de contacto.         |
| **Precondición**    | El usuario debe estar autenticado en la plataforma.                                                   |
| **Secuencia normal** | Paso Acción |
| p1                  | El usuario accede a su perfil y selecciona la opción de actualización de datos.                       |
| p2                  | El sistema presenta el formulario con la información actual del usuario.                              |
| p3                  | El usuario modifica los datos deseados y envía la información.                                        |
| p4                  | El sistema guarda los cambios y confirma la actualización.                                            |
| **Postcondición**   | La información del usuario queda actualizada en la plataforma.                                        |
| **Excepciones**     | Paso Acción |
| pi                  | Si algún campo obligatorio está vacío, el sistema muestra un mensaje de error y no permite continuar, este caso de uso termina. |
| **Rendimiento**     | Paso Cota de tiempo |
| q1                  | Menos de 2 segundos para guardar los cambios.                                                         |
| **Frecuencia esperada** | 15 veces / día                                                                                    |
| **Importancia**     | Media                                                                                                 |
| **Urgencia**        | Media                                                                                                 |
| **Estado**          | Aprobado                                                                                              |
| **Estabilidad**     | Alta                                                                                                  |
| **Comentarios**     | La actualización de datos permite a los usuarios mantener su información vigente.                     |

---

| **RF-006**          | Eliminación de datos                                                                                          |
|---------------------|-------------------------------------------------------------------------------------------------------|
| **Versión**         | 1.0 (31/10/2024)                                                                                      |
| **Autores**         | Ana Kimberly (Organización del proyecto)                                                              |
| **Fuentes**         | Documentación del proyecto                                                                            |
| **Objetivos asociados** | • OBJ–03 Gestionar la eliminación segura de datos                                                 |
| **Requisitos asociados** | • RX–005 Política de privacidad                                                                  |
| **Descripción**     | El sistema deberá permitir la eliminación de datos específicos del usuario bajo solicitud.            |
| **Precondición**    | El usuario debe estar autenticado y autorizar la eliminación de los datos.                            |
| **Secuencia normal** | Paso Acción |
| p1                  | El usuario accede a su perfil y selecciona la opción de eliminación de datos.                         |
| p2                  | El sistema solicita confirmación para proceder.                                                       |
| p3                  | El usuario confirma la eliminación de los datos seleccionados.                                        |
| p4                  | El sistema elimina los datos y muestra un mensaje de confirmación.                                    |
| **Postcondición**   | Los datos específicos quedan eliminados de la plataforma.                                             |
| **Excepciones**     | Paso Acción |
| pi                  | Si el usuario cancela la acción, el sistema regresa al perfil sin eliminar datos, este caso de uso termina. |
| **Rendimiento**     | Paso Cota de tiempo |
| q1                  | Menos de 3 segundos para confirmar la eliminación.                                                    |
| **Frecuencia esperada** | 5 veces / semana                                                                                  |
| **Importancia**     | Alta                                                                                                  |
| **Urgencia**        | Alta                                                                                                  |
| **Estado**          | Aprobado                                                                                              |
| **Estabilidad**     | Alta                                                                                                  |
| **Comentarios**     | La eliminación de datos permite cumplir con las normativas de privacidad y confidencialidad.          |

---

| **RF–007**          | Modificación de datos                                                                                  |
|---------------------|-------------------------------------------------------------------------------------------------------|
| **Versión**         | 1.0 (31/10/2024)                                                                                      |
| **Autores**         | Ameli Reyes (Organización del proyecto)                                                               |
| **Fuentes**         | Documentación del proyecto                                                                            |
| **Objetivos asociados** | • OBJ–03 Permitir a los usuarios modificar sus datos personales                                   |
| **Requisitos asociados** | • RX–006 Verificación de identidad                                                               |
| **Descripción**     | El sistema permitirá que los usuarios registrados modifiquen ciertos datos personales de su perfil.   |
| **Precondición**    | El usuario debe estar autenticado en la plataforma.                                                   |
| **Secuencia normal** | Paso Acción |
| p1                  | El usuario accede a su perfil y selecciona la opción de modificar datos.                              |
| p2                  | El sistema permite editar los campos modificables del perfil.                                         |
| p3                  | El usuario realiza los cambios y guarda la información.                                               |
| p4                  | El sistema verifica y guarda los cambios, confirmando la modificación.                                |
| **Postcondición**   | Los datos modificados quedan actualizados en la plataforma.                                           |
| **Excepciones**     | Paso Acción |
| pi                  | Si algún campo obligatorio no está completo, el sistema muestra un mensaje de error, este caso de uso termina. |
| **Rendimiento**     | Paso Cota de tiempo |
| q1                  | Menos de 2 segundos para confirmar los cambios realizados.                                            |
| **Frecuencia esperada** | 20 veces / día                                                                                    |
| **Importancia**     | Media                                                                                                 |
| **Urgencia**        | Media                                                                                                 |
| **Estado**          | Aprobado                                                                                              |
| **Estabilidad**     | Alta                                                                                                  |
| **Comentarios**     | La modificación de datos permite a los usuarios tener control sobre la precisión de su perfil.        |

---

| **RF–008**          | Dar de baja a un usuario                                                                                      |
|---------------------|-------------------------------------------------------------------------------------------------------|
| **Versión**         | 1.0 (31/10/2024)                                                                                      |
| **Autores**         | Vanessa (Organización del proyecto)                                                                   |
| **Fuentes**         | Documentación del proyecto                                                                            |
| **Objetivos asociados** | • OBJ–02 Gestionar la baja de usuarios de la plataforma                                           |
| **Requisitos asociados** | • RX–007 Política de cancelación                                                                 |
| **Descripción**     | El sistema permitirá a los usuarios solicitar la baja definitiva de la plataforma, eliminando su cuenta y datos asociados. |
| **Precondición**    | El usuario debe estar autenticado y confirmar la solicitud de baja.                                   |
| **Secuencia normal** | Paso Acción |
| p1                  | El usuario accede a la configuración de cuenta y selecciona la opción de dar de baja su cuenta.       |
| p2                  | El sistema solicita confirmación de la baja definitiva.                                               |
| p3                  | El usuario confirma la baja de la cuenta.                                                             |
| p4                  | El sistema elimina la cuenta y los datos asociados, y notifica la baja.                               |
| **Postcondición**   | El usuario queda dado de baja de la plataforma y sus datos eliminados.                                |
| **Excepciones**     | Paso Acción |
| pi                  | Si el usuario cancela la acción, el sistema no realiza la baja y regresa a la configuración de cuenta. |
| **Rendimiento**     | Paso Cota de tiempo |
| q1                  | Menos de 5 segundos para procesar la baja.                                                            |
| **Frecuencia esperada** | 2 veces / mes                                                                                     |
| **Importancia**     | Alta                                                                                                  |
| **Urgencia**        | Alta                                                                                                  |
| **Estado**          | Aprobado                                                                                              |
| **Estabilidad**     | Alta                                                                                                  |
| **Comentarios**     | Este caso de uso es importante para respetar el derecho de los usuarios a dejar de utilizar la plataforma. |


###  2.1.  Casos de uso del Sistema

 Caso de Uso: Solicitar Servicio

| **Campo**               | **Descripción**                                                                                                                                                                         |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y Nombre** | CU–001 Solicitar Servicio                                                                                                                                                        |
| **Versión**             | 1.0 (31/10/2024)                                                                                                                                                                      |
| **Autores**             | Ana Kimberly                                                                                                                                                                          |
| **Fuentes**             | Documentación del proyecto                                                                                                                                                            |
| **Objetivos asociados** | • OBJ–03 Gestionar las solicitudes de servicios                                                                                                                                       |
| **Requisitos asociados**| • RF–001 Solicitar servicio mediante tecnología blockchain                                                                                                                                                           |
| **Descripción**         | Este caso de uso describe el proceso por el cual un usuario registrado selecciona y solicita un servicio dentro de la plataforma Web 3.0, utilizando contratos inteligentes para gestionar la transacción de manera descentralizada y segura.                                                 |
| **Precondición**        | El usuario debe estar registrado con una identidad digital descentralizada (DID) y conectado a su billetera Web 3.0.                                                                                                                      |
| **Secuencia**           | 1. El usuario selecciona el servicio deseado de la lista.<br> 2. El sistema muestra los detalles y opciones de contratación.<br> 3. El usuario confirma la solicitud.<br> 4. El sistema registra la solicitud y notifica al prestador del servicio. |
| **Postcondición**       | La solicitud de servicio queda registrada y el prestador recibe una notificación.                                                                                                     |
| **Excepciones**         | • Si el usuario no está autenticado, el sistema solicita iniciar sesión.<br> • Si el servicio no está disponible, el sistema informa de la indisponibilidad.                           |
| **Rendimiento**         | El sistema debe responder en menos de 2 segundos al mostrar los detalles del servicio.                                                                                                |
| **Frecuencia esperada** | 50 veces/día.                                                                                                                                                                         |
| **Importancia**         | Alta                                                                                                                                                                                  |
| **Comentarios**         | Este caso de uso es fundamental para la funcionalidad del sistema y debe mantenerse actualizado.                                                                                      |

---

Caso de Uso: Registro de Usuario

| **Campo**               | **Descripción**                                                                                                                                                                         |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y Nombre** | CU–002 Registro de Usuario                                                                                                                                                      |
| **Versión**             | 1.0 (31/10/2024)                                                                                                                                                                      |
| **Autores**             | Ameli Reyes                                                                                                                                                                           |
| **Fuentes**             | Documentación del proyecto                                                                                                                                                            |
| **Objetivos asociados** | • OBJ–02 Gestionar a los usuarios prestadores de servicios en un entorno descentralizado                                                                                                                            |
| **Requisitos asociados**| • RF–002 Registro de usuarios con identidad digital descentralizada                                                                                                                                                        |
| **Descripción**         | Este caso de uso describe el proceso de registro de nuevos usuarios en una plataforma Web 3.0, utilizando billeteras digitales y credenciales descentralizadas en lugar de información personal tradicional.                      |
| **Precondición**        | El usuario debe conectar su billetera Web 3.0 y aceptar los términos de servicio en la blockchain.                                                                                      |
| **Secuencia**           | 1. El usuario accede a la página de registro.<br>2. El sistema solicita conectar una billetera Web 3.0 (por ejemplo, MetaMask, WalletConnect).<br>3. El usuario firma digitalmente la solicitud de registro.<br>4. El sistema genera una identidad digital descentralizada (DID) y registra al usuario en la blockchain. |
| **Postcondición**       | El usuario queda registrado en la plataforma y puede acceder con su billetera sin necesidad de credenciales tradicionales.                                                                                                               |
| **Excepciones**         | • Si el usuario no conecta una billetera Web 3.0, el sistema no permite continuar el registro.<br>• Si la firma digital falla, el sistema muestra un mensaje de error y permite reintentar.                |
| **Rendimiento**         | La respuesta tras enviar el formulario debe ser en menos de 3 segundos.                                                                                                               |
| **Frecuencia esperada** | 20 veces/día.                                                                                                                                                                         |
| **Importancia**         | Alta                                                                                                                                                                                  |
| **Comentarios**         | El registro en Web 3.0 mejora la seguridad y privacidad del usuario, eliminando la necesidad de almacenar información personal en servidores centralizados.                                                                                                |

---

Caso de Uso: Verificación de Usuario

| **Campo**               | **Descripción**                                                                                                                                                                         |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y Nombre** | CU–003 Verificación de Usuario                                                                                                                                                  |
| **Versión**             | 1.0 (31/10/2024)                                                                                                                                                                      |
| **Autores**             | Vanessa                                                                                                                                                                               |
| **Fuentes**             | Documentación del proyecto                                                                                                                                                            |
| **Objetivos asociados** | • OBJ–02 Gestionar la identidad descentralizada de los usuarios prestadores de servicios                                                                                                                            |
| **Requisitos asociados**| • RF–003 Verificación de usuarios mediante identidad digital descentralizada                                                                                                                                                     |
| **Descripción**         | Este caso de uso describe el proceso de verificación de usuarios prestadores de servicios mediante identidad digital descentralizada y validación de credenciales con tecnología blockchain.                        |
| **Precondición**        | El usuario debe estar registrado con una identidad digital descentralizada (DID) y haber firmado digitalmente su solicitud de verificación.                                                                                                    |
| **Secuencia**           | 1. El sistema genera una solicitud de verificación en la blockchain.<br>2. El usuario proporciona sus credenciales verificables (DIDs, NFTs u otros certificados digitales).<br>3. Un contrato inteligente revisa y valida la autenticidad de los documentos. <br>4. El sistema aprueba o rechaza la verificación y registra el resultado en la blockchain. |
| **Postcondición**       | El usuario queda verificado en la blockchain y puede ofrecer servicios en la plataforma.                                                                                                               |
| **Excepciones**         | Si las credenciales no son válidas, el sistema rechaza la verificación y solicita nuevos documentos.<br>Si la validación automática falla, se notifica para revisión manual mediante una DAO (Organización Autónoma Descentralizada).|
| **Rendimiento**         |La verificación automática mediante contratos inteligentes debe completarse en menos de 10 segundos.                                                                                                                  |
| **Frecuencia esperada** | 10 veces/semana.                                                                                                                                                                      |
| **Importancia**         | Media                                                                                                                                                                                 |
| **Comentarios**         | La verificación es importante para mantener la calidad y confianza en la plataforma.                                                                                                  |

---

Caso de Uso: Calificación de Servicios

| **Campo**               | **Descripción**                                                                                                                                                                         |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y Nombre** | CU–004 Calificación de Servicios                                                                                                                                               |
| **Versión**             | 1.0 (31/10/2024)                                                                                                                                                                      |
| **Autores**             | Ameli Reyes                                                                                                                                                                           |
| **Fuentes**             | Documentación del proyecto                                                                                                                                                            |
| **Objetivos asociados** | • OBJ–01 Gestionar los servicios ofrecidos por los usuarios                                                                                                                           |
| **Requisitos asociados**| • RF–004 Calificación de servicios mediante tecnología blockchain                                                                                                                                                    |
| **Descripción**         | Este caso de uso describe el proceso mediante el cual los usuarios califican los servicios recibidos, proporcionando puntuación y comentarios, almacenados en la blockchain para mayor transparencia e inmutabilidad                                      |
| **Precondición**        | El usuario debe haber completado la transacción del servicio y su identidad debe estar verificada en la blockchain.                                                                                                   |
| **Secuencia**           | 1. El usuario accede a la sección de calificación.<br>2. El sistema presenta un formulario para calificar el servicio y añadir comentarios.<br>3. El usuario completa y firma digitalmente la calificación con su billetera Web 3.0.<br>4. Un contrato inteligente registra la calificación en la blockchain y la asocia con el perfil del prestador. |
| **Postcondición**       | La calificación queda registrada de forma inmutable en la blockchain y es visible en el perfil descentralizado del prestador.                                                                                                            |
| **Excepciones**         | • Si el usuario no completa la calificación, el sistema le recuerda que puede completarla más tarde.<br>• Si la transacción en la blockchain falla, el sistema permite reintentar o almacenar temporalmente la calificación hasta que pueda ser procesada.               |
| **Rendimiento**         | La respuesta al enviar la calificación debe ser en menos de 2 segundos y la transacción en la blockchain debe confirmarse en menos de 10 segundos.                                                                                                               |
| **Frecuencia esperada** | 30 veces/día.                                                                                                                                                                         |
| **Importancia**         | Alta                                                                                                                                                                                  |
| **Comentarios**         | Este caso de uso es fundamental para la retroalimentación de los prestadores y la mejora de la experiencia del usuario.                                                               |

Caso de Uso: Cancelar Servicio

| Campo                  | Descripción                                                                                                                                                                                                 |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y Nombre** | CU–002 Cancelar Servicio                                                                                                                                                                                    |
| **Versión**            | 1.0 (12/11/2024)                                                                                                                                                                                            |
| **Autores**            | Ana Kimberly                                                                                                                                                                                                |
| **Fuentes**            | Documentación del proyecto                                                                                                                                                                                  |
| **Objetivos asociados** | • OBJ–04 Gestionar la cancelación de servicios mediante contratos inteligentes                                                                                                                                                               |
| **Requisitos asociados** | • RF–002 Cancelar servicio utilizando tecnología blockchain                                                                                                                                                                                   |
| **Descripción**        | Este caso de uso describe el proceso mediante el cual un usuario registrado solicita la cancelación de un servicio previamente contratado, gestionando la devolución de fondos y términos a través de contratos inteligentes.                                                   |
| **Precondición**       | El usuario debe estar registrado con una identidad digital descentralizada (DID) y tener un servicio contratado activo registrado en la blockchain.                                                                                                                      |
| **Secuencia**          | 1. El usuario selecciona la opción de cancelar el servicio en su perfil.<br>2. El sistema muestra los detalles del servicio a cancelar, incluyendo condiciones de reembolso establecidas en el contrato inteligente.<br>3. El usuario firma la solicitud de cancelación con su billetera Web 3.0.<br>4. Un contrato inteligente procesa la cancelación, liberando o reteniendo fondos según las condiciones acordadas, y notifica al prestador del servicio. |
| **Postcondición**      | El servicio queda cancelado en la blockchain, los fondos se gestionan automáticamente y el prestador es notificado.                                                                                                                                                  |
| **Excepciones**        | • Si el usuario no está autenticado con su billetera Web 3.0, el sistema solicita la conexión.<br>• Si el servicio ya ha finalizado, el sistema informa que no es posible cancelarlo.<br>• Si la transacción en la blockchain falla, el sistema permite reintentar o escalar la disputa a una DAO (Organización Autónoma Descentralizada).                                         |
| **Rendimiento**        | El sistema debe responder en menos de 2 segundos al mostrar los detalles de la cancelación y en menos de 10 segundos al registrar la cancelación en la blockchain.                                                                                                             |
| **Frecuencia esperada** | 10 veces/día.                                                                                                                                                                                              |
| **Importancia**        | Media                                                                                                                                                                                                       |
| **Comentarios**        | Es importante asegurar que la cancelación no afecte otros procesos del sistema.                                                                                                                             |

---
Caso de Uso: Eliminar Usuario

| Campo                  | Descripción                                                                                                                                                                                                 |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y Nombre** | CU–003 Eliminar Usuario                                                                                                                                                                                    |
| **Versión**            | 1.0 (12/11/2024)                                                                                                                                                                                            |
| **Autores**            | Ameli Reyes                                                                                                                                                                                              |
| **Fuentes**            | Documentación del proyecto                                                                                                                                                                                  |
| **Objetivos asociados** | • OBJ–05 Gestionar la eliminación de usuarios en un entorno descentralizado                                                                                                                                                                |
| **Requisitos asociados** | • RF–003 Eliminar usuario y revocar credenciales digitales                                                                                                                                                                                   |
| **Descripción**        | Este caso de uso describe el proceso mediante el cual un usuario puede eliminar su cuenta descentralizada y revocar sus credenciales digitales almacenadas en la blockchain.                                                                                  |
| **Precondición**       | El usuario debe estar autenticado con su billetera Web 3.0 y no tener servicios o transacciones pendientes.                                                                                                                              |
| **Secuencia**          | 1. El usuario accede a la opción de eliminar su cuenta.<br>2. El sistema muestra un resumen de sus datos y consecuencias de la eliminación.<br>3. El usuario firma digitalmente la solicitud de eliminación con su billetera Web 3.0.<br>4. Un contrato inteligente procesa la eliminación, revoca las credenciales y anonimiza la información almacenada en la blockchain.|
| **Postcondición**      | El usuario es eliminado de la plataforma, sus credenciales son revocadas y sus datos personales se eliminan o se anonimizan en la blockchain.                                                                                                                                          |
| **Excepciones**        | • Si el usuario tiene servicios pendientes, el sistema informa que la eliminación no es posible hasta completar esos procesos.<br>• Si la revocación de credenciales falla, se notifica al usuario y se permite reintentar. |
| **Rendimiento**        |El proceso de registro y verificación debe completarse en menos de 5 segundos.                                                                                                                                        |
| **Frecuencia esperada** | 2 veces/mes.                                                                                                                                                                                               |
| **Importancia**        | Alta                                                                                                                                                                                                        |
| **Comentarios**        | La eliminación de usuarios en Web 3.0 debe garantizar el derecho al olvido sin comprometer la integridad de la blockchain, mediante técnicas como el cifrado o la desvinculación de datos personales.                                                                                                         |


###  2.2.  Diagramas de casos de uso
![Captura de pantalla 2025-02-11 230405](https://github.com/user-attachments/assets/f6f9e94e-653a-4547-b869-d5250a8a2f1c)

![image](https://github.com/user-attachments/assets/dab17880-aa04-40fa-bea8-83bc1ba44558)

![image](https://github.com/user-attachments/assets/9cefb196-d4ea-4db7-95e2-dbae34c66e9c)

 
![image](https://github.com/user-attachments/assets/86ff6d27-d3c4-4243-be5a-9607f087edf6)




###  2.3.  Definición de actores
| **ACT–001**       | Usuario solicitante                |
|-------------------|------------------------------------|
| **Versión**       | 1.0 (31/10/2024)                   |
| **Autores**       | Ana Kimberly (Institución educativa) |
| **Fuentes**       | Documentación del proyecto         |
| **Descripción**   | Este actor representa a un usuario que solicita servicios ofrecidos en la plataforma |
| **Comentarios**   | Usuario que utiliza la plataforma para solicitar distintos servicios como plomería, jardinería, reparaciones, etc. |


| **ACT–002**       | Prestador de servicios             |
|-------------------|------------------------------------|
| **Versión**       | 1.0 (31/10/2024)                   |
| **Autores**       | Ameli Reyes (Institución educativa) |
| **Fuentes**       | Documentación del proyecto         |
| **Descripción**   | Este actor representa a un usuario que ofrece servicios en la plataforma |
| **Comentarios**   | Prestador registrado y verificado para ofrecer servicios a otros usuarios, cumpliendo con los requisitos establecidos. |


| **ACT–003 **      | Administrador del sistema          |
|-------------------|------------------------------------|
| **Versión**       | 1.0 (31/10/2024)                   |
| **Autores**       |  Vanessa |
| **Fuentes**       | Documentación del proyecto         |
| **Descripción**   | Este actor representa al administrador que gestiona y supervisa la plataforma |
| **Comentarios**   | Responsable de la gestión de usuarios, servicios y resolución de disputas en el sistema. |


###  3.  Requisitos no funcionales


| **RNF–001 **           | Seguridad de la información                          |
|------------------------|------------------------------------------------------|
| **Versión**            | 1.0 (31/10/2024)                                     |
| **Autores**            | Ana Kimberly                                         |
| **Fuentes**            | Documentación de seguridad, estándares ISO/IEC 27001 |
| **Objetivos asociados**| • OBJ–02 Gestionar a los usuarios prestadores de servicios |
| **Descripción**        | El sistema debe asegurar la protección de los datos personales y de contacto de los usuarios frente a accesos no autorizados. |
| **Criterios de aceptación** | La plataforma debe cumplir con estándares de seguridad, cifrado de datos personales y autenticación de dos factores. |
| **Frecuencia esperada**| Permanente                                           |
| **Importancia**        | Crítica                                              |
| **Urgencia**           | Alta                                                 |
| **Estado**             | En desarrollo                                        |
| **Estabilidad**        | Alta                                                 |
| **Comentarios**        | Requiere revisión periódica para garantizar el cumplimiento de los estándares de seguridad más recientes. |


| **RNF–002**            | Rendimiento y tiempo de respuesta                   |
|------------------------|------------------------------------------------------|
| **Versión**            | 1.0 (31/10/2024)                                     |
| **Autores**            | Ameli Reyes                                          |
| **Fuentes**            | Documentación de rendimiento                         |
| **Objetivos asociados**| • OBJ–03 Gestionar las solicitudes de servicios      |
| **Descripción**        | El sistema debe garantizar que el tiempo de respuesta promedio en las operaciones clave sea menor a 3 segundos. |
| **Criterios de aceptación** | La plataforma debe poder soportar 1,000 usuarios concurrentes sin degradación significativa en el tiempo de respuesta. |
| **Frecuencia esperada**| Permanente                                           |
| **Importancia**        | Alta                                                 |
| **Urgencia**           | Media                                                |
| **Estado**             | Aprobado                                             |
| **Estabilidad**        | Alta                                                 |
| **Comentarios**        | Se deben realizar pruebas de rendimiento cada trimestre. |


| **RNF–003**            | Escalabilidad                                        |
|------------------------|------------------------------------------------------|
| **Versión**            | 1.0 (31/10/2024)                                     |
| **Autores**            | Vanessa                                              |
| **Fuentes**            | Buenas prácticas de desarrollo escalable             |
| **Objetivos asociados**| • OBJ–01 Gestionar los servicios ofrecidos por los usuarios |
| **Descripción**        | El sistema debe ser capaz de escalar vertical y horizontalmente para manejar un crecimiento en la cantidad de usuarios y datos. |
| **Criterios de aceptación** | La plataforma debe soportar un incremento del 200% en la cantidad de usuarios activos en un período de 6 meses sin afectación en el rendimiento. |
| **Frecuencia esperada**| Permanente                                           |
| **Importancia**        | Media                                                |
| **Urgencia**           | Media                                                |
| **Estado**             | En desarrollo                                        |
| **Estabilidad**        | Media                                                |
| **Comentarios**        | Es necesario revisar la arquitectura y realizar pruebas de carga cada semestre. |


| **RNF–004 **           | Usabilidad                                           |
|------------------------|------------------------------------------------------|
| **Versión**            | 1.0 (31/10/2024)                                     |
| **Autores**            | Ameli Reyes                                          |
| **Fuentes**            | Estándares de usabilidad (ISO 9241)                  |
| **Objetivos asociados**| • OBJ–03 Gestionar las solicitudes de servicios      |
| **Descripción**        | El sistema debe ser intuitivo y fácil de usar, permitiendo a los usuarios completar tareas en menos de 5 minutos sin ayuda externa. |
| **Criterios de aceptación** | Los usuarios deben poder navegar y realizar solicitudes de servicio con un mínimo de errores y consultas de ayuda. |
| **Frecuencia esperada**| Permanente                                           |
| **Importancia**        | Alta                                                 |
| **Urgencia**           | Alta                                                 |
| **Estado**             | Aprobado                                             |
| **Estabilidad**        | Alta                                                 |
| **Comentarios**        | Se realizarán pruebas de usabilidad dos veces al año para mejorar la experiencia del usuario. |


| **RNF–005**            | Disponibilidad                                       |
|------------------------|------------------------------------------------------|
| **Versión**            | 1.0 (31/10/2024)                                     |
| **Autores**            | Ana Kimberly                                         |
| **Fuentes**            | Documentación de disponibilidad y tiempo activo      |
| **Objetivos asociados**| • OBJ–01 Gestionar los servicios ofrecidos por los usuarios |
| **Descripción**        | El sistema debe estar disponible al 99.9% del tiempo durante cada mes para asegurar que los usuarios puedan acceder a los servicios en cualquier momento. |
| **Criterios de aceptación** | El sistema debe contar con infraestructura de redundancia y un plan de recuperación ante fallos. |
| **Frecuencia esperada**| Permanente                                           |
| **Importancia**        | Crítica                                              |
| **Urgencia**           | Alta                                                 |
| **Estado**             | En desarrollo                                        |
| **Estabilidad**        | Alta                                                 |
| **Comentarios**        | La disponibilidad debe ser monitoreada en tiempo real para evitar interrupciones en el servicio. |
