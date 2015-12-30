# Deltatime API

Permets de créer des deltastimes pour gérer le temps dans vos jeux. Nous avons fait le choix de garder les deltastimes dans le framework car il représente un élément flexible qui répond à tous les besoins.

## Exemple

```typescript
awake() {
    this.dt = new United.dt({dt:60});
}

update() {
    if(this.dt.walk()) {
        // 1 Seconde
    }
}
```

## Interface de construction 

```typescript
export interface dt_constructor {
    dt : number
    auto? : boolean // Auto start or not
    while? : boolean
}
```

## Propriétés United 

```javascript
static default_start : boolean = true;
static default_while : boolean = true;
```

## Méthodes 

```typescript
constructor(conf : dt_constructor) 
```

> Permet de créer un nouveau deltatime. Vous devez passer l'interface de construction en argument, par exemple

```typescript
const DT : United.dt = new United.dt({
    dt : 5*United.fps // 5 secondes
    while : false // Exec just one time
    auto : false // Dont start directly
});
```


***


```typescript
get start() : boolean
```

> Retourne true ou false en fonction de si le deltatime est en marche ou non.

```typescript
set start(state: boolean)
```

> Permet de démarrer ou arrêter le deltatime.

```typescript
get dt () : number 
```

> Récupère le deltatime.

```typescript
get tick () : number 
```

> Récupère le tick du deltatime.

```typescript
set(dt : number,reset?: boolean) : void
```

> Permet de redéfinir le deltatime, si reset est à true alors le tick revient à 0.

```typescript
walk() : boolean
```

Permet de savoir si le deltatime à atteint sont objectif ou non ! (Comme dans l'exemple tout en haut).