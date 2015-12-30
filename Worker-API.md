# Worker API

Worker est une class qui va vous permettre d'exécuter une action sur un temp donner. Par exemple cela peut-être utile coupler avec Tween pour des mouvements d'objets. (A noter que ActorAnimation s'en occupe pour vous si vous cherche un plugin pour cela). 

Elle va permettre un tas d'autres actions dans des contextes de génération ou de déclenchement d'action lourde et longue.

> Worker s'auto-update dans la class game! 

Le worker est capable d'adopter un comportement "step" si la duration est de 0. Cela veut dire qu'il s'éxecutera tant que le retour du worker est `false` et ce supprimera quand le retour sera `true`

## Interface de construction 

```typescript
type WK_Callback = (wk?: United.worker) => boolean | void;
export interface worker_constructor {
    duration? : number
    auto? : boolean
    action : WK_Callback
}
```

## Création d'un worker 

```typescript
new United.worker.add({
    duration : 60,
    action : (wk: United.worker) => {
        Sup.log(`${wk.tick} / ${wk.duration}`);
    }
});
```

## Propriétés United

```typescript
static default_start : boolean = true;
```

## Méthodes 

```typescript
constructor(conf : worker_constructor)
```

> Constructeur interne d'un worker.

```typescript
get start() : boolean
```

> Permet de savoir si un worker est start ou non !

```typescript
set start(new_value : boolean)
```

> Permet de définir si le worker est en marche ou non.

```typescript
get tick() : number
```

> Retourne le tick du worker

```typescript
get duration() : number
```

> Retourne la duration du worker

```typescript
reset() : void 
```

> Permet de reset le tick du worker !

```typescript
kill() : void
```

> Permet de tuer et supprimer un worker.

```typescript
static next(action: WK_Callback,tick?:number) : worker
```

> Permet de crée un worker de type "step" très simplement.

```typescript
static add(conf: worker_constructor) : worker
```

> Permet de crée proprement un worker ! 

```typescript
static update() : void
```

> Permet de mettre à jour le worker et d'exécuter les instances (par défaut le framework le fait lui même).