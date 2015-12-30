# Font API

Permet de gérer les fonts dans votre projet, la class est assez simple et légère. Par défault le framework implémente la police `Exo`.

## Exemples

```typescript
this.actor.textRenderer.setFont(United.font.Default); 
```

## Font de base 

- Default
- Exo [regular]

## Méthodes 

```typescript
static add(name:string,font:Sup.Asset) : boolean
```

Permet d'ajouter une font à n'importe quel moment du jeu ! 