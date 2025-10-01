Dentro del desarrollo de la aplicación EAFINDERS, se implementaron dos patrones de diseño propios del framework Django con el fin de mejorar la organización, reutilización y mantenibilidad del código:

### 1. Class-Based Views (CBV) vs Function-Based Views (FBV)

### 2. Managers y QuerySets personalizados

La elección de estos patrones se basó en las necesidades específicas del proyecto y en las buenas prácticas recomendadas para aplicaciones Django escalables.

# 1. Class-Based Views (CBV)

## Decisión

En la versión original del proyecto, la mayoría de las vistas estaban implementadas como Function-Based Views (FBV). Aunque los FBV son sencillos y fáciles de entender, a medida que las funcionalidades crecen, tienden a volverse repetitivas y difíciles de mantener.

Por esta razón, se decidió migrar ciertas vistas a Class-Based Views (CBV), concretamente la vista para crear un foro (crear_foro).

```python
def crear_foro(request):
    if request.method == 'POST':
        form = ForoForm(request.POST, request.FILES)
        if form.is_valid():
            foro = form.save(commit=False)
            foro.creador = request.user
            foro.save()
            form.save_m2m()
            return redirect('lista_foros')
    else:
        form = ForoForm()
    return render(request, 'crear_foro.html', {'form': form})
```