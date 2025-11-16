# 📖 Historias de Usuario

## Sistema de Gestión de Citas Médicas

---

## H001: Registro de Paciente en el Sistema

**Como:** Paciente nuevo  
**Quiero:** Registrarme en el sistema de gestión de citas  
**Para:** Poder agendar citas médicas de forma digital

### Criterios de Aceptación:

1. **Dado que** soy un paciente nuevo sin cuenta  
   **Cuando** completo el formulario con mis datos (nombre, apellido, cédula, email, teléfono, contraseña, fecha de nacimiento)  
   **Entonces** el sistema valida que el email y cédula no estén registrados y crea mi cuenta

2. **Dado que** intento registrarme con un email existente  
   **Cuando** envío el formulario  
   **Entonces** el sistema muestra error indicando que el email ya está registrado

3. **Dado que** completo el registro exitosamente  
   **Cuando** el sistema crea mi cuenta  
   **Entonces** recibo un email de confirmación y puedo iniciar sesión

**Prioridad:** Alta  
**Estimación:** 5 puntos

---

## H002: Inicio de Sesión de Usuarios

**Como:** Usuario registrado (Paciente, Médico o Administrador)  
**Quiero:** Iniciar sesión en el sistema  
**Para:** Acceder a las funcionalidades según mi rol

### Criterios de Aceptación:

1. **Dado que** tengo credenciales válidas  
   **Cuando** ingreso email y contraseña correctos  
   **Entonces** el sistema me autentica y redirige a mi dashboard según rol

2. **Dado que** ingreso credenciales incorrectas  
   **Cuando** intento iniciar sesión  
   **Entonces** el sistema muestra "Credenciales incorrectas"

**Prioridad:** Alta  
**Estimación:** 5 puntos

---

## H003: Consultar Disponibilidad de Médicos

**Como:** Paciente autenticado  
**Quiero:** Consultar disponibilidad de médicos por especialidad  
**Para:** Saber qué horarios están libres antes de agendar

### Criterios de Aceptación:

1. **Dado que** selecciono una especialidad  
   **Cuando** elijo una fecha en el calendario  
   **Entonces** veo los horarios disponibles de médicos de esa especialidad

2. **Dado que** no hay horarios disponibles  
   **Cuando** busco en una fecha  
   **Entonces** el sistema sugiere las 3 fechas más próximas con disponibilidad

**Prioridad:** Alta  
**Estimación:** 8 puntos

---

## H004: Agendar Cita Médica

**Como:** Paciente autenticado  
**Quiero:** Agendar una cita con un médico disponible  
**Para:** Recibir atención médica

### Criterios de Aceptación:

1. **Dado que** encontré un horario disponible  
   **Cuando** selecciono médico, fecha, hora y motivo  
   **Entonces** el sistema crea la cita y me da un código de confirmación

2. **Dado que** agendé exitosamente  
   **Cuando** el sistema confirma  
   **Entonces** recibo notificación por email con los detalles

**Prioridad:** Alta  
**Estimación:** 8 puntos

---

## H005: Cancelar o Reagendar Cita

**Como:** Paciente con cita agendada  
**Quiero:** Cancelar o reagendar mi cita  
**Para:** Liberar el horario si no puedo asistir

### Criterios de Aceptación:

1. **Dado que** tengo una cita  
   **Cuando** selecciono "Cancelar" y confirmo  
   **Entonces** el estado cambia a CANCELADA y se libera el horario

2. **Dado que** intento cancelar con menos de 2 horas  
   **Cuando** intento cancelar  
   **Entonces** el sistema muestra advertencia

**Prioridad:** Media  
**Estimación:** 5 puntos

---

## H006: Gestionar Horarios de Disponibilidad (Médico)

**Como:** Médico registrado  
**Quiero:** Configurar mis horarios de disponibilidad  
**Para:** Que pacientes agenden solo cuando estoy disponible

### Criterios de Aceptación:

1. **Dado que** configuro días y horas laborables  
   **Cuando** guardo mi plantilla semanal  
   **Entonces** el sistema la aplica automáticamente

**Prioridad:** Alta  
**Estimación:** 8 puntos

---

## H007: Ver Historial de Citas (Paciente)

**Como:** Paciente registrado  
**Quiero:** Consultar mi historial de citas  
**Para:** Revisar consultas anteriores

### Criterios de Aceptación:

1. **Dado que** accedo a "Mi Historial"  
   **Cuando** el sistema carga  
   **Entonces** veo todas mis citas ordenadas por fecha

**Prioridad:** Media  
**Estimación:** 5 puntos

---

## H008: Gestionar Agenda del Día (Médico)

**Como:** Médico autenticado  
**Quiero:** Ver mi agenda del día actual  
**Para:** Conocer qué pacientes atenderé

### Criterios de Aceptación:

1. **Dado que** inicio sesión  
   **Cuando** accedo a dashboard  
   **Entonces** veo mis citas del día ordenadas cronológicamente

**Prioridad:** Alta  
**Estimación:** 8 puntos

---

## 📊 Resumen

| ID | Historia | Prioridad | Puntos |
|----|----------|-----------|--------|
| H001 | Registro Paciente | Alta | 5 |
| H002 | Inicio Sesión | Alta | 5 |
| H003 | Consultar Disponibilidad | Alta | 8 |
| H004 | Agendar Cita | Alta | 8 |
| H005 | Cancelar/Reagendar | Media | 5 |
| H006 | Gestionar Horarios | Alta | 8 |
| H007 | Ver Historial | Media | 5 |
| H008 | Gestionar Agenda | Alta | 8 |

**Total:** 52 puntos de historia