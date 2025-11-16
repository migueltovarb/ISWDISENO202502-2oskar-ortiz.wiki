# 🗺️ User Story Map

## Sistema de Gestión de Citas Médicas

---

## Backbone (Actividades principales)
```
┌─────────────┬─────────────┬─────────────┬─────────────┐
│  Registro   │   Gestión   │   Gestión   │    Admin    │
│  y Login    │  de Citas   │  de Agenda  │             │
└─────────────┴─────────────┴─────────────┴─────────────┘
```

---

## Walking Skeleton (MVP - Versión Mínima)

### Sprint 1: Autenticación
- H001: Registro de Paciente
- H002: Inicio de Sesión

### Sprint 2: Gestión de Citas
- H003: Consultar Disponibilidad
- H004: Agendar Cita

### Sprint 3: Funcionalidades Médico
- H006: Gestionar Horarios
- H008: Ver Agenda del Día

---

## Release 2 (Funcionalidades Adicionales)

### Sprint 4: Gestión Avanzada
- H005: Cancelar/Reagendar Cita
- H007: Ver Historial de Citas

---

## Mapa Visual
```
PACIENTE                    MÉDICO                  ADMINISTRADOR
   │                           │                          │
   ├─ H001: Registrarse        ├─ H006: Horarios         ├─ Gestionar Usuarios
   ├─ H002: Login              ├─ H008: Ver Agenda       ├─ Reportes
   ├─ H003: Ver Disponibilidad │                          │
   ├─ H004: Agendar Cita       │                          │
   ├─ H005: Cancelar/Reagendar │                          │
   └─ H007: Ver Historial      │                          │
```

---

## Priorización

**Must Have (Debe tener):**
- H001, H002, H003, H004, H006, H008

**Should Have (Debería tener):**
- H005, H007

**Could Have (Podría tener):**
- Notificaciones automáticas
- Reportes estadísticos