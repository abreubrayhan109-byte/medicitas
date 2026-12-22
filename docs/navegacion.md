# Mapa de navegación de MediCitas

```mermaid
flowchart TD
    L[login] --> R[registro]
    R --> L
    L --> P[recuperar]
    P --> L
    L --> IP[inicio-paciente]
    L --> AM[agenda-medico]
    L --> CS[citas-secretaria]
    IP --> AC[agendar-cita]
    AC --> CC[confirmacion-cita]
    CC --> MC[mis-citas]
    IP --> MC
    IP --> PF[perfil]
    MC --> CN[cancelar-cita]
    CN --> MC
    MC --> RP[reprogramar-cita]
    RP --> MC
    AM --> HC[historial-clinico]
    HC --> AM
    CS --> RC[registrar-cita]
    RC --> CS
    CS --> REP[reportes]
    REP --> CS
    IP --> L
    AM --> L
    CS --> L
```

| Pantalla | Archivo | Requisitos |
|----------|---------|------------|
| login | `prototipo/login.html` | RF-02 |
| registro | `prototipo/registro.html` | RF-01 |
| recuperar | `prototipo/recuperar.html` | RF-03 |
| inicio-paciente | `prototipo/inicio-paciente.html` | RF-02 |
| agendar-cita | `prototipo/agendar-cita.html` | RF-05 |
| confirmacion-cita | `prototipo/confirmacion-cita.html` | RF-05 |
| mis-citas | `prototipo/mis-citas.html` | RF-06 |
| cancelar-cita | `prototipo/cancelar-cita.html` | RF-07 |
| reprogramar-cita | `prototipo/reprogramar-cita.html` | RF-08 |
| agenda-medico | `prototipo/agenda-medico.html` | RF-09 |
| historial-clinico | `prototipo/historial-clinico.html` | RF-10 |
| citas-secretaria | `prototipo/citas-secretaria.html` | RF-11, RF-12 |
| registrar-cita | `prototipo/registrar-cita.html` | RF-11 |
| reportes | `prototipo/reportes.html` | RF-13 |
| perfil | `prototipo/perfil.html` | RF-04 |
