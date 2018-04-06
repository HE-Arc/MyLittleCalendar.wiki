# Date Picker

Django permet la génération de formulaire de manière facilité, mais les champs générés ne conviennent pas toujours aux besoins de l'application. Par exemple, bien qu'ayant spécifié un champ date dans le modèle, le rendu dans le _template_ n'affiche pas de  _date picker_ . Ceci est pourtant utile, car facilite l'utilisation de l'application. Pour parvenir à afficher tout de même un _date picker_ il est possible d'ajouter un attribut aux champs en questions dans la _View_

```
class EventCreateViewForm(forms.ModelForm):
    class Meta:
        model = Event
        fields = [
          'name', 'description','fk_address',
          'date_begin', 'date_end',
          'categories', 'image']
        widgets={
          'date_begin': forms.DateInput(attrs={'type':'date'}),
          'date_end': forms.DateInput(attrs={'type':'date'})}
```

# Recherche filtrée

Il est possible de créer une recherche filtrée assez facilement en utilisant un formulaire afin de créer les requêtes. Dans la _View_ créer une fonction `search`  prenant en paramètre la request et créer également une _View_ `EventFilter`.

```
class EventFilter(django_filters.FilterSet):
    name = django_filters.CharFilter(lookup_expr='icontains')
    categories = django_filters.ModelMultipleChoiceFilter(
        queryset=Category.objects.all(),
        widget=forms.CheckboxSelectMultiple)
    cantons = django_filters.ModelMultipleChoiceFilter(
        name='fk_address__fk_canton', queryset=Canton.objects.all(),
        widget=forms.CheckboxSelectMultiple,label="Canton")

    class Meta:
        model = Event
        fields = ['date_begin', 'date_end']

def search(request):
    event_list = Event.objects.all()
    event_filter = EventFilter(request.GET, queryset=event_list)
    return render(request, 'home/event_search.html', {'filter': event_filter})
```

Créer un _template_ `event_search.html` et afficher le formulaire.

Il est également à noter que dans le modèle Event le champ canton n'existe pas et qu'il se trouve dans le modèle Address. Pour cela il y a possibilité de naviguer depuis la vue dans les modèles de la manière suivante:

```name='fk_address__fk_canton'```

# Formulaire Bootstrap

Afin de rendre les formulaires plus agréables, il est possible d'utiliser _Bootstrap_. Pour cela, il faut installer `django-bootstrap` et l'ajouter à nos applications dans les `settings.py`. Si vous avez suivi [[l'installation du projet|Installation du projet]] ceci sera déjà fait. Sinon utilisez la commande suivante:

`pip install django-bootstrap3`

Puis remplacer dans le _template_ l'affichage du formulaire conventionnel par le formulaire _Bootstrap_. Pensez à charger les fichiers statiques dans les pages où vous les utilisé avec la balise `{% load staticfiles %}`.

```
<form action="" method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <input type="submit" value="Send message" />
</form>
```

```
<form action="" method="post">
    {% csrf_token %}
    {% bootstrap_form form %}
    <input type="submit" value="Send message" class="btn btn-primary"/>
</form>
```
