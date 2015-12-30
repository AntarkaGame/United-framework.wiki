# United Behaviors

Le framework United possède ça propre version de behavior (lui même extends de Sup.Behaviors) 

> Prototype

## Propriétés 

```typescript
preventUpdateCollisions: boolean
```

> Permet de gérer les collisions inter-update.

```typescript
active : boolean
```

> Permet de gérer le faite que le script soi actif ou non.

## Méthodes 

```typescript
each()
```

> Nouvelle méthode régulière qui s'exécute toutes les premières frame d'un cycle de jeu (FPS). Par défaut 1/60.

```typescript
pause(tick : number) : void
```

> Permet de mettre en pause le script (totalement) sur un temps en frame.

```typescript
sync(o: any) : void
```

> Permet de charger un plugin sur le behavior.

```typescript
call(triggerName: string) : void
```

> Permet d'appeler un trigger.