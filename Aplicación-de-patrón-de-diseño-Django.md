Dentro del desarrollo de la aplicación EAFINDERS, se implementaron dos patrones de diseño propios del framework Django con el fin de mejorar la organización, reutilización y mantenibilidad del código:

### 1. Class-Based Views (CBV) vs Function-Based Views (FBV)

### 2. Managers y QuerySets personalizados

La elección de estos patrones se basó en las necesidades específicas del proyecto y en las buenas prácticas recomendadas para aplicaciones Django escalables.

# 1. Class-Based Views (CBV)

## Decisión

En la versión original del proyecto, la mayoría de las vistas estaban implementadas como Function-Based Views (FBV). Aunque los FBV son sencillos y fáciles de entender, a medida que las funcionalidades crecen, tienden a volverse repetitivas y difíciles de mantener.

Por esta razón, se decidió migrar ciertas vistas a Class-Based Views (CBV), concretamente la vista para crear un foro (crear_foro).

## Implementación

### Antes (FBV en views.py):

```python
@login_required
def crear_foro(request):
    if request.method == 'POST':
        form = ForoForm(request.POST, request.FILES)
        if form.is_valid():
            foro = form.save(commit=False)
            form.initial['creador'] = request.user
            form.save()
            return redirect('lista_foros')
    else:
        form = ForoForm()

    return render(request, 'crear_foro.html', {'form': form})
def detalle_foro(request, foro_id):
    foro = get_object_or_404(Foro, id=foro_id)
    comentarios = foro.comentarios.filter(parent=None).order_by('-fecha_creacion')  # Solo comentarios principales (sin respuestas)

    if request.method == 'POST':
        form = ComentarioForm(request.POST, request.FILES)  # Incluye request.FILES
        if form.is_valid():
            comentario = form.save(commit=False)
            comentario.foro = foro
            comentario.autor = request.user

            # Verifica si hay un parent_id en el POST (lo que indicaría una respuesta)
            parent_id = request.POST.get('parent_id')
            if parent_id:
                parent_comentario = get_object_or_404(Comentario, id=parent_id)
                comentario.parent = parent_comentario  # Asocia la respuesta al comentario principal

            comentario.save()
            return redirect('detalle_foro', foro_id=foro.id)
    else:
        form = ComentarioForm()

    return render(request, 'detalle_foro.html', {'foro': foro, 'comentarios': comentarios, 'form': form})


def lista_foros(request):
    query = request.GET.get('q')  # Obtener la consulta de búsqueda
    etiquetas_ids = request.GET.getlist('etiquetas')  # Obtener múltiples etiquetas seleccionadas
    foros = Foro.objects.all()  # Obtener todos los foros inicialmente

    # Filtrar foros según la consulta de búsqueda
    if query:
        foros = foros.filter(
            Q(titulo__icontains=query) |
            Q(creador__nombres__icontains=query) |
            Q(creador__apellidos__icontains=query) |
            Q(fecha_creacion__icontains=query)
        )

    # Filtrar foros según las etiquetas seleccionadas (lógica "OR" entre etiquetas)
    if etiquetas_ids:
        # Crear una lista de Q() para cada etiqueta seleccionada y combinar con OR
        etiquetas_q = Q()
        for etiqueta_id in etiquetas_ids:
            etiquetas_q |= Q(etiquetas__id=etiqueta_id)
        # Filtrar los foros aplicando la condición OR sobre las etiquetas
        foros = foros.filter(etiquetas_q).distinct()

    # Obtener todas las etiquetas para el filtro
    etiquetas = Etiqueta.objects.all()

    # Renderizar la plantilla con foros y etiquetas
    return render(request, 'lista_foros.html', {'foros': foros, 'etiquetas': etiquetas})
```

### Después (CBV usando CreateView):

```python

class ForoCreateView(LoginRequiredMixin, CreateView):
    model = Foro
    form_class = ForoForm
    template_name = "crear_foro.html"
    success_url = reverse_lazy("lista_foros")

    def form_valid(self, form):
        form.instance.creador = self.request.user
        return super().form_valid(form)


class ForoDetailView(DetailView):
    model = Foro
    pk_url_kwarg = "foro_id"  # Para mantener compatibilidad con tu URL
    template_name = "detalle_foro.html"
    context_object_name = "foro"

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        foro = self.object
        context["comentarios"] = foro.comentarios.filter(parent=None).order_by("-fecha_creacion")
        context["form"] = ComentarioForm()
        return context

    def post(self, request, *args, **kwargs):
        self.object = self.get_object()
        form = ComentarioForm(request.POST, request.FILES)
        if form.is_valid():
            comentario = form.save(commit=False)
            comentario.foro = self.object
            comentario.autor = request.user

            parent_id = request.POST.get("parent_id")
            if parent_id:
                comentario.parent = Comentario.objects.get(id=parent_id)

            comentario.save()
            return redirect("detalle_foro", foro_id=self.object.id)

        context = self.get_context_data(form=form)
        return self.render_to_response(context)


class ForoListView(ListView):
    model = Foro
    template_name = "lista_foros.html"
    context_object_name = "foros"

    def get_queryset(self):
        qs = super().get_queryset()
        query = self.request.GET.get("q")
        etiquetas_ids = self.request.GET.getlist("etiquetas")

        if query:
            qs = qs.filter(
                Q(titulo__icontains=query) |
                Q(creador__nombres__icontains=query) |
                Q(creador__apellidos__icontains=query) |
                Q(fecha_creacion__icontains=query)
            )

        if etiquetas_ids:
            etiquetas_q = Q()
            for etiqueta_id in etiquetas_ids:
                etiquetas_q |= Q(etiquetas__id=etiqueta_id)
            qs = qs.filter(etiquetas_q).distinct()

        return qs

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["etiquetas"] = Etiqueta.objects.all()
        return context

```
## Beneficios de este cambio

* Menos código repetido: Django ya gestiona el flujo de creación con CreateView.

* Mayor extensibilidad: se pueden agregar mixins, permisos o validaciones sin reescribir la vista completa.

* Claridad en responsabilidades: el flujo queda encapsulado en una clase clara y reutilizable.

# 2. Managers y QuerySets Personalizados

## Decisión

La lógica de negocio relacionada con consultas de datos estaba dispersa en las vistas y servicios. Esto violaba el principio “fat models, skinny views”, ya que las vistas hacían demasiado trabajo filtrando y organizando datos.

Para mejorar esta situación, se decidió mover esa lógica hacia Managers y QuerySets personalizados, particularmente en los modelos Foro y Amistad.

### Queryset para foros
```python
class ForoQuerySet(models.QuerySet):
    def recientes(self, dias=7):
        return self.filter(fecha_creacion__gte=timezone.now() - timedelta(days=dias))

    def populares(self, min_likes=10):
        return self.annotate(num_likes=models.Count("likes")).filter(num_likes__gte=min_likes)

    def por_etiqueta(self, etiqueta_nombre):
        return self.filter(etiquetas__nombre__iexact=etiqueta_nombre)
```
### Manager para Foros:

```python
class ForoManager(models.Manager):
    def get_queryset(self):
        return ForoQuerySet(self.model, using=self._db)

    def recientes(self, dias=7):
        return self.get_queryset().recientes(dias)

    def populares(self, min_likes=10):
        return self.get_queryset().populares(min_likes)

    def por_etiqueta(self, etiqueta_nombre):
        return self.get_queryset().por_etiqueta(etiqueta_nombre)

```

### Integración en el modelo:

```python
class Foro(models.Model):
    titulo = models.CharField(max_length=255)
    descripcion = models.TextField()
    creador = models.ForeignKey("Usuario", on_delete=models.CASCADE)
    fecha_creacion = models.DateTimeField(auto_now_add=True)
    foto_foro = models.ImageField(upload_to="foros_media/", blank=True, null=True)
    likes = models.ManyToManyField("Usuario", related_name="foros_likes", blank=True)
    etiquetas = models.ManyToManyField("Etiqueta", related_name="foros", blank=True)

    objects = ForoManager()

    def total_likes(self):
        return self.likes.count()

    def __str__(self):
        return self.titulo
```

### Uso en vistas o servicios

```python
# Foros de la última semana
foros_recientes = Foro.objects.recientes()

# Foros populares con más de 20 likes
foros_populares = Foro.objects.populares(20)

# Foros de la etiqueta "Python"
python_foros = Foro.objects.por_etiqueta("Python")
```
### Beneficios

* Se centraliza la lógica de negocio: las vistas quedan más ligeras.

* Mayor reutilización: cualquier vista, API o servicio puede reutilizar los mismos métodos.

* Consultas más legibles: en lugar de escribir filtros complejos en cada vista, se usan métodos claros (recientes(), populares(), etc.).
# Conclusión 
Conclusión

La implementación de Class-Based Views (CBV) y Managers/QuerySets personalizados permitió mejorar la arquitectura de EAFINDERS al aplicar patrones propios de Django que promueven:

* Reutilización del código

* Claridad en la organización

* Mayor facilidad de mantenimiento

* Escalabilidad para futuras funcionalidades

