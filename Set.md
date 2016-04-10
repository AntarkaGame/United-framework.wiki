# Collection : Set

```typescript
const number : United.Collections.Set<string> = new United.Collections.Set<string>([
    "1","2","3","4","5","6","7","8","9","0"
]);
number.has(["1","2"]); // TRUE
```

## Méthodes 

> Permet d'ajouter une ou plusieurs valeurs.

```typescript
add(value: T | T[]) : boolean
```
___

> Permet de supprimer une ou plusieurs valeur(s) de la collection.

```typescript
del(value: T | T[]) : boolean
```
___

> Permet de vérifier si une valeur est présente dans la collection.

```typescript
has(value: T | T[]) : boolean
```
___