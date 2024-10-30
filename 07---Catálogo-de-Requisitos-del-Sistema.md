
## 1.  Requisitos de almacenamiento de información

| **ID**                          | **Plataforma de Intercambio de Servicios Locales**                                                                                                                                                            |
|---------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y nombre descriptivo** | RI–02 Plataforma de Intercambio de Servicios Locales                                                                                                                                                        |
| **Versión**                     | 1.0 (2024-10-22)                                                                                                                                                                                                   |
| **Autores**                     | • Ana Kimberly (Estudiante) • Ameli (Estudiante) • Vanessa (Estudiante)                                                                                                                                                           |
| **Fuentes**                     | • Investigación de necesidades locales (Organización de investigación)                                                                                                                                               |
| **Objetivos asociados**         | • OBJ–02 Facilitar el intercambio de servicios locales entre usuarios mediante un sistema de emparejamiento basado en habilidades y necesidades                                                                   |
| **Descripción**                 | El sistema deberá almacenar información relevante para facilitar el intercambio de servicios locales entre usuarios utilizando un sistema de emparejamiento basado en habilidades y necesidades específicas.        |
| **Datos específicos**           | • Registro de usuarios con habilidades y necesidades específicas<br>• Registro y validación de criptomonedas ganadas por ofrecer servicios<br>• Sistema de emparejamiento inteligente por proximidad                  |
| **Intervalo temporal**          | Sólo presente                                                                                                                                                                                                       |
| **Requisitos asociados**        | • R2–01 Intercambio de criptomonedas entre usuarios para solicitar servicios                                                                                                                                        |
| **Importancia**                 | Alta                                                                                                                                                                                                                |
| **Urgencia**                    | Alta                                                                                                                                                                                                                |
| **Estado**                      | En planificación                                                                                                                                                                                                    |
| **Estabilidad**                 | Moderada                                                                                                                                                                                                            |
| **Comentarios**                 | Ninguno                                                                                                                                                                                                             |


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
| CUS              | PASO | ACCIÓN                                                                                             |
|------------------|------|----------------------------------------------------------------------------------------------------|
| SECUENCIA NORMAL | 1    | La plataforma solicitará su contraseña para accesar                                               |
|                  | 2    | Se comprobará que los datos sean correctos                                                        |
|                  | 3    | Solo tendrá 3 intentos para poder colocar la información en dado caso de que falle                 |
|                  | 4    | De lo contrario, se le permitirá ingresar a la plataforma                                         |
| EXCEPCIONES      | PASO | ACCIÓN                                                                                             |
|                  | 3    | Si llega a fallar los 3 intentos, se le bloqueará la plataforma y tendrá que solicitar un cambio de contraseña |


##  3.  Requisitos no funcionales
| RNF   | RNF01 REQUISITOS NO FUNCIONALES                                                                                           |
|-------|---------------------------------------------------------------------------------------------------------------------------|
| Descripción | La plataforma será intuitiva para usuarios, con un interfaz amigable, accesible y de fácil navegación.               |
| Estabilidad | Media                                                                                                               |
| Comentarios | Existen muchos requisitos, por lo tanto siempre serán las ideas de como debe funcionar y no que debe hacer.         |
