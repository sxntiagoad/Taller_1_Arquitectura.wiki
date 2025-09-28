Implementamos inversión de dependencias para la clase que se encargaba de manejar los querys que se enviaban desde el buscador de la web, decidimos hacerlo para esta clase porque originalmente violaba principios SOLID, porque la funcion buscar_usuarios era un modulo que contenia logica de negocio compleja y dependia de modulos de bajo nivel como Usuario.objects.all() y el detonante de todo en esa misma funcion usaba las consultas especificas de django ORM, haciendo que si en un futuro se decide cambiar de la fuente de donde traemos esos datos, como una bd diferente con ORM distinto, o un json desde una API, tiraria el codigo a la basura y tendriamos que cambiar gran parte de la logica de función, ya que dependia de detalles de una implementacion de bajo nivel.

# ¿Como implementamos la inversión de dependencias?

* Primero definimos una interfaz llamada IUsuarioRepository que nada mas define los metodos que necesita el servicio sin importar como se implementen(cualquier ORM, o las distintas fuentes de datos).
```python
class IUsuarioRepository(ABC):
    @abstractmethod
    def get_all(self):
        pass
    
    @abstractmethod
    def filter_by_query(self, queryset, query):
        pass
    
    @abstractmethod
    def filter_by_carrera(self, queryset, carrera):
        pass
    
    @abstractmethod
    def filter_by_semestre(self, queryset, semestre):
        pass
```

* Segundo creamos un service llamado "UsuarioSearchService" que depende de la abstracción o interfaz que ya definimos, no de implementaciones concretas, aqui esta la magia de la inversion porque el modulo de alto nivel que es este service, ya no conoce los detalles de uno de bajo nivel.
```python
class IUsuarioRepository(ABC):
class UsuarioSearchService:
    def __init__(self, usuario_repository: IUsuarioRepository):
        self.usuario_repository = usuario_repository

    def buscar_usuarios(self, query=None, carrera=None, semestre=None):
        usuarios = self.usuario_repository.get_all()

        if query:
            usuarios = self.usuario_repository.filter_by_query(usuarios, query)
        if carrera:
            usuarios = self.usuario_repository.filter_by_carrera(usuarios, carrera)
        if semestre:
            usuarios = self.usuario_repository.filter_by_semestre(usuarios, semestre)
        return usuarios
```

* Tercero implementamos ahora si la abstraccion llamada "DjangoUsuarioRepository" donde colocamos todos la implementacion especifica que requiere django ORM, este modulo de bajo nivel ahora depende de la abstracción definida por el alto nivel.
```python
class DjangoUsuarioRepository(IUsuarioRepository):
    def get_all(self):
        return Usuario.objects.all()
    
    def filter_by_query(self, queryset, query):
        return queryset.filter(
            Q(nombres__icontains=query) |
            Q(apellidos__icontains=query) |
            Q(email_institucional__icontains=query)
        )
    
    def filter_by_carrera(self, queryset, carrera):
        return queryset.filter(carrera=carrera)
    
    def filter_by_semestre(self, queryset, semestre):
        return queryset.filter(semestre=semestre)
```

* Cuarto ya inyectamos la dependencia en la vista creando la implementacion correcta y pasandosela al servicio
```python
def buscar_usuarios(request):
    form = BuscarUsuarioForm(request.GET)
    
    # inversion de dependencias: el modulo de alto nivel recibe la implementacion
    usuario_repository = DjangoUsuarioRepository()  # implementacion concreta
    search_service = UsuarioSearchService(usuario_repository)  # inyeccion
    
    usuarios = Usuario.objects.all()  # default
    
    if form.is_valid():
        usuarios = search_service.buscar_usuarios(
            query=form.cleaned_data.get('query'),
            carrera=form.cleaned_data.get('carrera'),
            semestre=form.cleaned_data.get('semestre')
        )
    
    return render(request, 'buscar_usuarios.html', {'form': form, 'usuarios': usuarios})
```
