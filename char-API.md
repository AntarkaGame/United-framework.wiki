# char API

Permet d'appliquer une contrainte au retour char de `Sup.Input.getTextEntered()`

```typescript
awake() {
    this.filter = new United.char.filter(United.filter.number); 
}

update() {
    Sup.log(this.filter.textEntered); // Print only on number ! 
}
```

## Les filtres de base 

| Nom | Description |
| --- | --- | 
| United.filter.generic | Tout les caractères du clavier |
| United.filter.number | Tout les chiffres | 

***

# Filter 

La class qui vous servira pour filter ! 

## Les méthodes 

```typescript
constructor(table: United.char.table)
```

>  Construit le filtre, prend en argument une table de filtrage.

```typescript
get charTable() : United.char.table
```

> Permet d'avoir la table qu'utilise un filtre.

```typescript
get textEntered() : string
```

> Permet d'avoir le retour en fonction de la table de filtrage de la function `Sup.Input.getTextEntered()`

***

# Table

Cet class vous permet de crée vos propres tables de filtrage.

```typescript
const mycharTable : United.char.table = new United.char.table({
   "1" : true , "2" : true , "3" : true, "4" : true, "5" : true
});
const filter = new United.char.filter(mycharTable);
```

## Typage  

```typescript
type entry = { [key:string] : boolean };
```

## Les méthodes 

```typescript
constructor(charEntry : United.char.entry)
```

> Création de la table avec un objet de type Entry (voir ci-dessus dans la section typage).

```typescript
has(key: string) : boolean
```

> Permet de savoir si une clé ce trouve dans la table ou non.

```typescript
get(key: string) : boolean
```

> Permet de récupérer la valeur d'une clé, si non-existante renvoi "false".

```typescript
add(key: string,value: boolean) : boolean
```

> Permet d'ajouter une clé à la table.

```typescript
remove(key: string) : boolean
```

> Permet de supprimer une clé de la table.