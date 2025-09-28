Se realizó la implementación del `Patrón Observer` para manejar notificaciones de solicitudes de amistad. El patrón permite una arquitectura desacoplada donde múltiples observadores pueden reaccionar a eventos de amistad sin que el modelo principal conozca los detalles de la implementación.
## Cómo implementamos el Patrón Observer en EAFINDERNS?
### Estructura de archivos
```
EAFINDERSAPP/
├── App/
│   ├── models.py                 # Modelos limpios (solo datos)
│   ├── observers.py              # Implementación del patrón Observer
│   ├── views.py                  # Vistas que usan el patrón
│   ├── context_processors.py     # Procesadores de contexto

```
1. Interfaces Base
Define el contrato que deben cumplir todos los observadores
Usa ABC (Abstract Base Class) para garantizar que las clases hijas implementen update()
Principio: Programar hacia interfaces, no hacia implementaciones concretas
```
class Observer(ABC):
    """Interfaz base para todos los observadores"""
    @abstractmethod
    def update(self, evento, datos):
        pass

```