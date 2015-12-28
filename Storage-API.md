# Storage API 

## Méthodes 

#### static load(dataName: string,backdoor?: any)
> any

Permet de charger une sauvegarde à partir d'un nom. Si aucune sauvegarde n'est présente le script retournera et enregistera la backdoor à la place.
#### static save(dataName: string,data: any)
> boolean

Permet de sauvegarder un tableau, un objet, un string etc.. sous un nom particulier pour pouvoir le recharger plus tard.
#### static clear()
> boolean

Permet de clear toutes les sauvegardes ! 

## Exemple d'utilisation sur grognon : 

```typescript
type dataStore = {
  langage : string,
  bestscore : number,
  soundmuted : boolean,
  firststart : boolean
}

const dataName : string = "grognon_webstorage";
let data : dataStore = United.storage.load(dataName,{
  firststart : true,
  langage : "EN",
  bestscore : 0,
  soundmuted : false
});

const savedata : () => void = function() {
  United.storage.save(dataName,data);
}
```