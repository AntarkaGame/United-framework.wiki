# Tree API

Tree est un module qui va permettre un ensemble de vérification et d'intéractions avec les assets de l'arbre.

```typescript
const sceneJeu : string = "Assets/Scenes/Jeu";
if(United.tree.exist(sceneJeu)) {
    Sup.loadScene(sceneJeu);
}
else {
    Sup.log(`La scène => ${sceneJeu} est introuvable dans l'arbre superpowers!`);
}
```


## Functions 

```typescript
function exist(path: string) : Sup.Asset
```

Renvoie un asset s'il le chemin de l'asset est correct, sinon la function retourne null; 