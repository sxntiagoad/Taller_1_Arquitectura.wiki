# Patrones de diseño de DJANGO aplicados en EAFINDERS

## 1. Observer
- **Dónde**: `views.py` (`enviar_solicitud_amistad`, `aceptar_solicitud_amistad`, `rechazar_solicitud_amistad`) junto con `observers.py`.
- **Por qué**: permite reaccionar automáticamente a los cambios en solicitudes de amistad sin acoplar la vista a la lógica de notificación.
- **Beneficio**: facilita extender el comportamiento (ejemplo: enviar notificación por email) sin modificar las vistas.
