## Augmentations

Les augmentations doivent être insérées **entre deux paragraphes** :

```
Lorem ipsum dolor sit amet.

{{< hl-augmentation 2 >}}

Lorem ipsum dolor sit amet.
```

où `2` représente l'**identifiant** (`id`) de l'augmentation.

## Références

Pour une référence : 

```
{{< hl-cite "Souchier2019" >}}
```

Pour la page, il suffit d’ajouter le **numéro** comme paramètre supplémentaire : 

```
{{< hl-cite "Souchier2019" 95 >}}
```

Ne pas oublier d’ajouter les **parenthèses**, lorsque c’est souhaité : 

```
({{< hl-cite "Souchier2019" >}})
```