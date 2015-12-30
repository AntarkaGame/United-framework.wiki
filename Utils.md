# Utils

Utils est un module avec divers fonctions Javascript très utile dans divers situation ! 

```typescript
let A = { xd : "yop" };
let B = { test : "Hello world!"};
let C = Utils.merge(A,B);
Utils.objectSize(C) // 2
Utils.has(C,"test") // true
Utils.has(C,"mdr") // false
```

## Functions

```typescript
function merge(obj1, obj2)
```

> Permet de merge deux objets entre eux.

```typescript
function objectSize(obj : any) : number
```

> Permet de connaître la size d'un objet.

```typescript
function has(obj: any, prop: any) : boolean
```

> Permet de savoir si un objet possède une propriété. 

```typescript
function randomObject(object:any) : any
```

> Renvoie une des propriétés au hasard d'un objet.

```typescript
function isFunction(func: any): boolean
```

```typescript
function isUndefined(obj: any): boolean
```

```typescript
function isString(obj: any): boolean
```