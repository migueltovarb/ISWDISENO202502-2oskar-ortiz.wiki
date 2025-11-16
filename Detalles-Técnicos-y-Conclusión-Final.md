# Detalles Técnicos y Conclusión Final

## Descripción General

**MediCitas** es una aplicación desarrollada en **Java** que permite la **gestión de citas médicas** de forma ágil, segura y organizada, facilitando la comunicación entre **pacientes, médicos y administradores del sistema**.  
El objetivo principal del proyecto es **optimizar el proceso de agendamiento, consulta y cancelación de citas**, brindando una plataforma confiable que mejora la eficiencia de los servicios médicos.

La aplicación busca integrar tecnologías modernas, una arquitectura escalable y un diseño orientado a objetos que permita su fácil mantenimiento y evolución.

---

## Arquitectura del Sistema

El sistema **MediCitas** está basado en una **arquitectura multicapa (MVC)**, lo que garantiza una clara separación de responsabilidades:

- **Modelo (Model):** Contiene las clases de negocio y la lógica principal del sistema.  
- **Vista (View):** Proporciona la interfaz de usuario para pacientes, médicos y administradores.  
- **Controlador (Controller):** Coordina las interacciones entre las vistas y el modelo, gestionando el flujo de datos.  

Esta estructura permite mantener un código limpio, escalable y reutilizable, ideal para futuras actualizaciones e integraciones.

---

## Tecnologías y Frameworks Utilizados

| Componente | Herramienta / Framework | Descripción |
|-------------|--------------------------|--------------|
| **Lenguaje principal** | Java 17+ | Lenguaje orientado a objetos utilizado para la lógica del sistema. |
| **Framework Backend** | Spring Boot | Facilita la creación de servicios REST y la gestión de dependencias. |
| **Framework Frontend** | JavaFX | Implementa una interfaz visual moderna e intuitiva para el usuario. |
| **Base de datos** | MongoDB | Almacena la información de usuarios, médicos, pacientes y citas. |
| **ORM / Conexión** | Spring Data MongoDB | Permite mapear clases Java con documentos de MongoDB. |
| **API REST** | Spring Boot (RESTful) | Comunicación entre el backend y la interfaz de usuario. |
| **Control de versiones** | Git / GitHub | Gestión colaborativa del código, documentación y control de versiones. |

---

## Base de Datos

El sistema **MediCitas** utiliza una base de datos **NoSQL (MongoDB)** para garantizar flexibilidad y escalabilidad.  
Las principales colecciones definidas en el sistema son:

- **Usuarios:** Información básica, roles y credenciales de acceso.  
- **Pacientes:** Datos personales, historial médico y citas asociadas.  
- **Médicos:** Especialidad, horario y disponibilidad.  
- **Citas:** Información de fecha, hora, estado y participante.  
- **Notificaciones:** Alertas automáticas generadas por el sistema.  

El modelado se realizó en **MongoDB Compass**, garantizando integridad en la información y eficiencia en las consultas.

---

## Integraciones y APIs

**MediCitas** expone y consume servicios mediante **APIs RESTful**, con las siguientes integraciones principales:

- API de **autenticación y autorización** (Spring Security).  
- API para **gestión de citas y notificaciones automáticas**.  
- API para **consulta y actualización de disponibilidad médica**.  
- API de **correo electrónico** para recordatorios de cita.  

Estas integraciones aseguran una comunicación fluida entre las capas del sistema y los distintos módulos.

---

## Funcionalidades Clave

- Registro e inicio de sesión de usuarios (pacientes y médicos).  
- Creación, consulta, modificación y cancelación de citas médicas.  
- Gestión de horarios y disponibilidad de los médicos.  
- Historial de citas médicas.  
- Notificaciones automáticas por correo o sistema.  
- Interfaz intuitiva y adaptable a distintos perfiles de usuario.  

---

## Recomendaciones Técnicas

- Mantener las buenas prácticas de arquitectura limpia (Clean Architecture).  
- Usar `@Controller`, `@RestController` y `@RequestMapping` para estructurar el backend.  
- Implementar seguridad con **Spring Security**.  
- Realizar pruebas unitarias con **JUnit** y **Mockito**.  
- Documentar endpoints con **Swagger** o **Postman**.  
- Usar **Docker** para posibles despliegues en entornos locales o nube.

---

## Frameworks y Librerías Complementarias

- **Lombok:** Simplifica el código eliminando métodos repetitivos (`@Getter`, `@Setter`, etc.).  
- **Maven:** Manejo eficiente de dependencias.  
- **Spring Data:** Interacción con MongoDB mediante repositorios.  
- **Postman:** Pruebas de APIs REST.  
- **Visual Paradigm:** Creación de diagramas UML y documentación visual.

---

## Conclusión Final

El desarrollo de **MediCitas** representa una solución tecnológica moderna para la gestión de citas médicas, integrando principios de diseño orientado a objetos, herencia, polimorfismo y arquitectura multicapa.  
Gracias al uso de **Java, Spring Boot y MongoDB**, el sistema logra una excelente combinación entre robustez, flexibilidad y escalabilidad.  

Además, su diseño modular y su documentación en GitHub facilitan el mantenimiento, la colaboración en equipo y la futura expansión del sistema hacia nuevas funcionalidades, como recordatorios por SMS o integración con sistemas hospitalarios externos.

---

## Autores y Colaboradores

**Proyecto desarrollado por:**  
Equipo de Ingeniería de Software – *Universidad Cooperativa de Colombia*  
**Desarrollador principal:** Oskar Ortiz  
**Campus:** Pasto  
**Versión:** 1.0  
**Fecha de finalización:** Noviembre de 2025

