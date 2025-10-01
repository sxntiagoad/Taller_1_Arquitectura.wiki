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

### Menos código repetido: Django ya gestiona el flujo de creación con CreateView.

### Mayor extensibilidad: se pueden agregar mixins, permisos o validaciones sin reescribir la vista completa.

### Claridad en responsabilidades: el flujo queda encapsulado en una clase clara y reutilizable.