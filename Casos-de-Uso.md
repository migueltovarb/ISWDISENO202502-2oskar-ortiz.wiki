# Casos de Uso del Sistema MediCitas

En esta sección se detallan los principales **casos de uso** del sistema con su respectiva descripción, actores involucrados y flujo de eventos.

---

## **CU01 – Registro de Usuario**
**Actores:** Paciente, Médico  
**Descripción:** Permite a los usuarios crear una cuenta en el sistema ingresando sus datos personales.  

**Flujo Principal:**  
1. El usuario ingresa a la opción “Registrarse”.  
2. El sistema solicita los datos requeridos.  
3. El usuario completa el formulario.  
4. El sistema valida la información.  
5. El sistema confirma el registro y permite iniciar sesión.  

---

## **CU02 – Inicio de Sesión**
**Actores:** Paciente, Médico, Administrador  
**Descripción:** Permite a los usuarios acceder al sistema utilizando sus credenciales.  

**Flujo Principal:**  
1. El usuario selecciona la opción “Iniciar Sesión”.  
2. El sistema solicita correo y contraseña.  
3. El usuario ingresa sus datos.  
4. El sistema valida la información.  
5. El usuario accede al panel correspondiente según su rol.  

---

## **CU03 – Agendar Cita Médica**
**Actores:** Paciente, Sistema  
**Descripción:** Permite al paciente programar una cita con el médico disponible.  

**Flujo Principal:**  
1. El paciente accede al módulo “Agendar Cita”.  
2. El sistema muestra los médicos y horarios disponibles.  
3. El paciente selecciona médico, fecha y hora.  
4. El sistema guarda la cita en la base de datos.  
5. Se envía confirmación de la cita al paciente.  

---

## **CU04 – Consultar Citas Agendadas**
**Actores:** Paciente, Médico  
**Descripción:** Permite visualizar las citas programadas según el rol del usuario.  

**Flujo Principal:**  
1. El usuario accede a “Mis Citas”.  
2. El sistema muestra las citas próximas y pasadas.  
3. El usuario puede filtrar por fecha o estado.  
4. El sistema actualiza la información en tiempo real.  

---

## **CU05 – Cancelar Cita**
**Actores:** Paciente  
**Descripción:** Permite cancelar una cita previamente agendada.  

**Flujo Principal:**  
1. El paciente selecciona la cita que desea cancelar.  
2. El sistema solicita confirmación.  
3. El paciente confirma la cancelación.  
4. El sistema actualiza el estado de la cita y notifica al médico.  

---

## **CU06 – Gestión de Médicos (Administrador)**
**Actores:** Administrador  
**Descripción:** Permite al administrador agregar, modificar o eliminar médicos del sistema.  

**Flujo Principal:**  
1. El administrador ingresa al panel de gestión.  
2. El sistema muestra la lista de médicos registrados.  
3. El administrador realiza la acción deseada (agregar, editar o eliminar).  
4. El sistema actualiza la información y confirma la operación.  
