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

#### static merge<T>(A: Link<T>,B:Link<T>)
> Link<T>

#### add(key:string,value: T)
> void 

#### clone() 
> Link<T>

#### merge<T>(A: Link<T>)
> void 

#### forEach(callback: (value:T,key?:string) => any)
> void 

#### remove(key:string)
> void 

#### getValues(key: string)
> T 

#### getID(id : number) : string