# Diagramas del Sistema MediCitas

En esta sección se presentan los principales diagramas UML utilizados para representar el diseño orientado a objetos del sistema **MediCitas**.

---

## Diagrama de Casos de Uso

**Descripción:**  
Representa las interacciones entre los usuarios del sistema (paciente, médico y administrador) y las funcionalidades principales que ofrece la aplicación.

**Actores Principales:**
- Paciente  
- Médico  
- Administrador del sistema

**Casos de Uso:**
- Registrar usuario  
- Iniciar sesión  
- Agendar cita  
- Cancelar cita  
- Consultar historial de citas 
- Gestionar disponibilidad de médicos
- Actualizar perfil de usuario    
- Notificaciones automáticas  

*(Este diagrama debe crearse y adjuntarse en Visual Paradigm y luego subir la imagen al repositorio en la carpeta `/diagramas`.)*

---

## Diagrama de Clases

**Descripción:**  
Muestra la estructura del sistema mediante clases, atributos, métodos y relaciones como herencia y asociaciones.

**Clases Principales:**
- Usuario *(clase base)*  
- Paciente *(subclase)*  
- Médico *(subclase)*  
- Cita  
- Notificación  
- Agenda  
- Historial  

**Relaciones:**
- `Paciente` hereda de `Usuario`.  
- `Médico` hereda de `Usuario`.  
- `Paciente` tiene una o varias `Cita`.  
- `Médico` gestiona una o varias `Cita`.  
- `Cita` genera una `Notificación`.

*(Este diagrama también debe realizarse en Visual Paradigm y guardarse como imagen en la carpeta `/diagramas` del repositorio.)*

---

## Diagrama de Secuencia

**Descripción:**  
Ilustra el flujo de mensajes entre los objetos del sistema durante el proceso de **agendar una cita médica**.

**Participantes:**
- Paciente  
- Sistema  
- Médico  
- Base de datos  

**Secuencia:**
1. El paciente selecciona “Agendar cita”.  
2. El sistema muestra los médicos disponibles.  
3. El paciente elige médico, fecha y hora.  
4. El sistema verifica disponibilidad.  
5. Si hay disponibilidad, se registra la cita en la base de datos.  
6. El sistema envía notificaciones al paciente y médico.

*(Este diagrama se diseña en Visual Paradigm y se adjunta al repositorio.)*
