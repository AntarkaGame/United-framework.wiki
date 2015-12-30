# Timer API

Permet de crée des timers de jeu avec un affichage en heures / minutes / secondes sur un système de formatage très simple.

## Méthodes 

```typescript
constructor(start?: boolean)
```

```typescript
get(format:string) : string
```

> Permet d'avoir le timer dans un format particulier

```typescript
get start() : boolean
```

> Permet de savoir si le timer est démarrer ou non.

```typescript
set start(state: boolean)
```

> Permet de définir si le timer est démarrer ou non.

```typescript
get tick() : number
```

> Retourne le tick du timer.

```typescript
setMax(tick: number,action: United.callback<void>) : void
```

> Permet de définir un temp maximum qui ce base sur le tick ( donc un calcule en frame ). Une fois que le tick de l'instance dépassera ce pallier alors l'action sera déclencher et le timer arrêter (start false).

```typescript
get seconde() : number
```

> Retourne les secondes du timer.

```typescript
get minute() : number
```

> Retourne les minutes du timer.

```typescript
reset() : void
```

> Permet de ré-initialiser le tick à 0.

```typescript
update() : void
```

> Permet de mettre à jour le timer. (Dans United je vous conseille de mettre update dans la méthode each() de United.Behavior)