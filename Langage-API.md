# Langage API

Permet de crée une gestion de la traduction dans vos jeux 

## Création d'une nouvelle langue : 

```typescript
let FRKey = {
    msg : "Hello world!",
    hello : "Hello {{data.username}}" // Call variable in ! 
    other : "Player1 Position : {{$.playerPosition}}" // GameEnv variable
}
United.langage.register("FR",FRKey);
```

## Propriétés 

```typescript
langage.active : string
```

> Langue actuellement active (par défaut la première ajouter)

```typescript
langage.langages : string[]
```

> Liste des langues charger.

```typescript
langage.keyword: string
```

> Mot clé pour la construction automatique dans la scène (par défault = _lang) 

## Méthodes 

```typescript
static register(name: string,table: any) : void
```

> Permet de créer une nouvelle langue en lui attribuant un nom et un objet qui contient les clés.

```typescript
static get start() : boolean
```

> Permet de savoir si la class est active ou non (elle n'est pas active lorsqu'il n'y a aucune langue)

```typescript
static add(key: string,value: string) : boolean
```

> Permet d'ajouter une clé à la langue courante. 

```typescript
static has(key: string,lang?: string) : boolean
```

> Permet de savoir si la langue courante (ou une langue spécifique) possède une clé.

```typescript
static get(key: string,lang?: string) : string
```

> Permet de récupérer une clé de la langue courante (ou d'une langue spécifique).

```typescript
static update(key: string,new_value: string) : boolean
```

> Permet de mettre à jour une clé dans la langue courante.