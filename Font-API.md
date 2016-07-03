# Font API

Allows to easily manage the fonts for your project through variable accessible from anywhere.

> Warning : The beta framework doesn't have default font, so rewrite the default font by your self.

```ts
this.actor.textRenderer.setFont(United.font.Default); 
```

## Class methode

These method can help you to add or get a font Asset at any moment of the game execution.

```typescript
static add(name:string,asset:Sup.Asset) : boolean
```

```typescript
static get(fontName:string) : string
```