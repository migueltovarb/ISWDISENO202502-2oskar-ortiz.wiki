# 🩺 Proyecto MediCitas – Escenarios de Calidad

Estos escenarios describen cómo el sistema responde ante condiciones que ponen a prueba sus **atributos de calidad** (rendimiento, seguridad, disponibilidad, etc.).  
Están alineados con los **Requerimientos No Funcionales (RNF)** definidos en el proyecto.

---

## ⚙️ Escenario 1 – Rendimiento
- **Fuente:** Usuario autenticado.  
- **Estímulo:** Consulta su historial médico.  
- **Artefacto:** Servidor de aplicación MediCitas.  
- **Entorno:** Más de 100 usuarios simultáneamente conectados.  
- **Respuesta:** El sistema procesa la solicitud y muestra el historial.  
- **Medida de respuesta:** El tiempo de respuesta no supera los **3 segundos**.  
🟩 *Relacionado con RNF02 – Rendimiento.*

---

## 🔒 Escenario 2 – Seguridad
- **Fuente:** Usuario no autenticado.  
- **Estímulo:** Intenta acceder al módulo de gestión de citas.  
- **Artefacto:** Módulo de autenticación y control de accesos.  
- **Entorno:** Sesión inválida o expirada.  
- **Respuesta:** El sistema bloquea el acceso y redirige al inicio de sesión.  
- **Medida de respuesta:** No se muestra información sensible.  
🟩 *Relacionado con RNF03 – Seguridad.*

---

## 🌐 Escenario 3 – Disponibilidad
- **Fuente:** Sistema (servidor principal).  
- **Estímulo:** Falla en el servidor o pérdida de conexión.  
- **Artefacto:** Infraestructura en la nube.  
- **Entorno:** Durante una cita en curso.  
- **Respuesta:** El sistema cambia automáticamente al servidor de respaldo.  
- **Medida de respuesta:** Recuperación en menos de **10 segundos**.  
🟩 *Relacionado con RNF04 – Disponibilidad.*

---

## 👵 Escenario 4 – Usabilidad
- **Fuente:** Usuario adulto mayor.  
- **Estímulo:** Agenda una cita médica desde su teléfono móvil.  
- **Artefacto:** Interfaz web responsive MediCitas.  
- **Entorno:** Navegador móvil estándar.  
- **Respuesta:** Puede navegar y agendar sin errores ni confusiones.  
- **Medida de respuesta:** Tasa de error del usuario menor al **5%**.  
🟩 *Relacionado con RNF01 – Usabilidad.*

---

## 🧑‍💻 Escenario 5 – Mantenibilidad
- **Fuente:** Desarrollador del sistema.  
- **Estímulo:** Requiere agregar un nuevo módulo de notificaciones.  
- **Artefacto:** Código fuente del backend (Java Spring Boot).  
- **Entorno:** Entorno de desarrollo local.  
- **Respuesta:** Puede integrar la nueva funcionalidad sin alterar módulos existentes.  
- **Medida de respuesta:** El tiempo de integración no supera **2 horas**.  
🟩 *Relacionado con RNF07 – Mantenibilidad.*

---

## 📋 Relación con los RNF

| Escenario | RNF Asociado | Atributo de Calidad |
|------------|---------------|---------------------|
| 1 | RNF02 | Rendimiento |
| 2 | RNF03 | Seguridad |
| 3 | RNF04 | Disponibilidad |
| 4 | RNF01 | Usabilidad |
| 5 | RNF07 | Mantenibilidad |

---

## ✅ Conclusión
Los escenarios de calidad permiten anticipar y evaluar el comportamiento del sistema **MediCitas** bajo diferentes condiciones de uso, asegurando que cumpla con sus atributos de calidad definidos y se mantenga **estable, seguro y eficiente**.
