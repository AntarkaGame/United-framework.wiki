# 2D Zoning

Permet de savoir si un joueur ce trouve autour d'un acteur. Utilisation directement avec la class ou avec le behavior United.AreaBehavior.

## Exemple behavior

```javascript
class ChestBehavior extends United.AreaBehavior {
    
    public area : number = 2;
    
    configure() {
        this.target = Sup.getActor("Player");
        this.area_length = this.area;
    }
    
    in() {
        Sup.log("player in chest Area!");
    }
}
Sup.registerBehavior(ChestBehavior);
```

#### Behavior info 

La méthode behavior vous offre trois méthodes : in,out,et configure (configure remplace awake et start).

## Exemple via API
```javascript
const Area : United.Area = new United.Area(
    Sup.getActor("object"),
    Sup.getActor("target"),
    2 // Length of area, optionnal (default to 2)
); 

if(Area.in()) {
    // The target is in the area
}
```

## Propriété

#### area
```javascript
Area.area = 4;
```

## Méthodes 

Constructeur de la Zone. 

```javascript
constructor(actor: Sup.Actor,target: Sup.Actor,area?: number)
```
___

Permet de savoir si la target est dans la zone.

```javascript
public in() : boolean
```
___

Permet de savoir si la target est en dehors de la zone.

```javascript
public out() : boolean
```
___