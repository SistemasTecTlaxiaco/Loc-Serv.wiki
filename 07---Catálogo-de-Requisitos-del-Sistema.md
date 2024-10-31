
## 1.  Requisitos de almacenamiento de información

| **RI–001**               | **Gestión de servicios ofrecidos** |
|--------------------------|-------------------------------------|
| **Versión**              | 1.0 (31/10/2024)                   |
| **Autores**              | Autor del documento (<Organización>)|
| **Fuentes**              | Fuente original (<Organización de la fuente>) |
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
| **Autores**              | Autor del documento (<Organización>)              |
| **Fuentes**              | Fuente original (<Organización de la fuente>)     |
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
| **Autores**              | Autor del documento (<Organización>)    |
| **Fuentes**              | Fuente original (<Organización de la fuente>) |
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
| **Autores**              | Autor del documento (<Organización>)     |
| **Fuentes**              | Fuente original (<Organización de la fuente>) |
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


###  2.1.  Diagramas de casos de uso
| DCU  | DCU01 CASOS DE USO |
|------|---------------------|
| **Descripción** | La plataforma primero solicitará los datos personales del usuario, las habilidades que tienen y el servicio o servicios que está dispuesto a intercambiar. Después, se le creará un perfil con dichos datos, donde los demás usuarios podrán ver su curriculum y así poder intercambiar dichos servicios. |
| **Estabilidad** | Alta |
| **Comentarios** | Esto es de suma importancia, ya que estos datos serán los principales aspectos para poder hacer funcionar la plataforma. |


###  2.2.  Definición de actores
| ACT | ACT01 ACTORES |
| --- | -------------- |
| **Descripción** | Los usuarios serán la principal pieza para el funcionamiento de la plataforma, ya que ellos darán la funcionalidad para dicha plataforma. |
| **Comentarios** | Ninguno |


###  2.3.  Casos de uso del sistema



##  3.  Requisitos no funcionales
