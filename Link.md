# Collection : Link

Link est une collection qui possède des méthodes d'objets et d'array avec quelques nouveaux prototype afin de répondre à une demande du framework.

```typescript
const A : Link<number> = new Link<number>();
A.add("A",5);
A.add("B",10);
A.has("A") // True
A.nextOf("A") // B
A.forEach( (value: number,key: string) => {
    Sup.log(key,value) // A - 5 and B - 10 
});
```

## Méthodes 

```typescript
constructor()
```

> Permet de construire le link ! 

```typescript
add(key: string,value: T) : void 
```

> Permet d'ajouter une clé avec ça valeur.

```typescript
update(key: string,new_value : any) : void
```

> Permet de mettre à jour une valeur.

```typescript
remove(key : string) : void
```

> Permet d'enlever une valeur du link.

```typescript
getValues(key: string) : T
```

> Permet d'avoir la valeur d'une clé.

```typescript
getID(id : number) : string
```

> Retourne la clé par rapport au array d'identifiant.

```typescript
clone() : Link<T>
```

> Permet de cloner un Link.

```typescript
merge(merged : Link<any>) : void
```

> Permet de merger un Link dans l'instance courante.

```typescript
first() : LinkPair<T>
```

> Renvoie le premier Link sous forme { key : K , value : V } 

```typescript
has(key: string) : boolean
```

> Permet de savoir si le link possède une clé ou non.

```typescript
nextOf(key:string) : string
```

> Retourne la valeur supérieur à key (ou la première valeur du link)

```typescript
prevOf(key:string) : string
```

> Retourne la valeur inférieur à key (ou la dernière valeur du link)

```typescript
get size() : number
```

> Retourne le nombre d'entrée(s) dans le link.

```typescript
get isEmpty() : boolean
```

> Permet de savoir si le link est vide ou non.

```typescript
clear() : void
```

> Permet de totalement vider le link.