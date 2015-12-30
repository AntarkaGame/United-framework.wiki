# Storage API 

Implémentation de l'API de storage HTML5 `localStorage`. La class n'utilise pas `Sup.Storage` mais ça propre implémentation du localStorage.

## Méthodes 

```typescript
static load(dataName: string,backdoor?: any) : any 
```

> Permet de charger une sauvegarde à partir d'un nom. Si aucune sauvegarde n'est présente le script retournera et enregistera la backdoor à la place.

```typescript
static save(dataName: string,data: any) : boolean
```

> Permet de sauvegarder un tableau, un objet, un string etc.. sous un nom particulier pour pouvoir le recharger plus tard.

```typescript
static clear() : boolean
```

> Permet de clear toutes les sauvegardes ! 

## Exemple d'utilisation sur grognon : 

```typescript
const dataName : string = "grognon_webstorage";
let data = United.storage.load(dataName,{
  firststart : true,
  langage : "EN",
  bestscore : 0,
  soundmuted : false
});

const savedata = () => {
  United.storage.save(dataName,data);
}
```