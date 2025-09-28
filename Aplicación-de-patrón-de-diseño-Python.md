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
Principio: Programar hacia interfaces, no hacía implementaciones concretas
```python
class Observer(ABC):
    """Interfaz base para todos los observadores"""
    @abstractmethod
    def update(self, evento, datos):
        pass
```
2. Subject Base
Mantiene la lista de observadores suscritos
Gestiona suscripciones (attach/detach)
Notifica automáticamente a todos cuando ocurre un evento
Desacoplamiento: No conoce qué tipos específicos de observadores tiene

```python
class Subject(ABC):
    def __init__(self):
        self._observers = []  # Lista de observadores suscritos
    
    def attach(self, observer):
        """Agregar un observador a la lista"""
        if observer not in self._observers:
            self._observers.append(observer)
    
    def detach(self, observer):
        """Remover un observador de la lista"""
        if observer in self._observers:
            self._observers.remove(observer)
    
    def notify(self, evento, datos):
        """Notificar a TODOS los observadores suscritos"""
        for observer in self._observers:
            observer.update(evento, datos)

```
4. Subject Específico para Amistad
Extiende Subject para casos específicos de amistad
Implementa lógica de negocio (validaciones, creación)
Notifica automáticamente después de cada operación
Separa responsabilidades: datos vs. notificaciones

```python
class AmistadSubject(Subject):
    def enviar_solicitud(self, user1, user2):
        # 1. VALIDAR negocio
        if Amistad.objects.filter(Q(user1=user1, user2=user2) | Q(user1=user2, user2=user1)).exists():
            raise ValueError("Ya existe una solicitud entre estos usuarios")
        
        # 2. EJECUTAR operación
        amistad = Amistad.objects.create(user1=user1, user2=user2, estado='pendiente')
        
        # 3. NOTIFICAR a observadores
        self.notify('solicitud_enviada', {
            'remitente': user1,
            'destinatario': user2,
            'amistad': amistad
        })
        
        return amistad

```
5. Configuración global
Singleton pattern implícito - una instancia global
Pre-configura observadores que queremos activos
Listo para usar en toda la aplicación

```python
# INSTANCIA GLOBAL CON OBSERVADORES CONFIGURADOS
amistad_subject = AmistadSubject()
amistad_subject.attach(NotificacionConsoleObserver())
amistad_subject.attach(NotificacionEmailObserver())
```
## Cambios
Models.py - Modelo Limpio
Lo que se buscaba era:
✅ Responsabilidad Única
Solo define estructura de datos
Sin lógica de negocio mezclada
Sin dependencias de notificaciones
✅ Principio ORM
El modelo representa solo la tabla de base de datos
Django ORM maneja persistencia
Fácil de migrar y mantener
```python
class Amistad(models.Model):
    """Modelo que SOLO maneja datos - sin lógica de negocio"""
    user1 = models.ForeignKey(settings.AUTH_USER_MODEL, related_name='amigos_user1', on_delete=models.CASCADE)
    user2 = models.ForeignKey(settings.AUTH_USER_MODEL, related_name='amigos_user2', on_delete=models.CASCADE)
    estado = models.CharField(max_length=20, choices=[
        ('pendiente', 'Pendiente'), 
        ('aceptada', 'Aceptada'), 
        ('rechazada', 'Rechazada')
    ], default='pendiente')
    fecha_amistad = models.DateTimeField(auto_now_add=True)

    def __str__(self):
```
