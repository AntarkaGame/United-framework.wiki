# Audio 

This is a set of addons which are built for severals audio need.

## Controller

We made controller to split sounds into clear groups. Like "UISounds","Music","Elements","Player" etc...

## Playlist

Make multiple sounds playlist. Use the core class to switch between playlist !

```ts
const P1 : United.Audio.Playlist = new United.Audio.Playlist({
    0 : {
        asset : "Projet/Sounds/V1",
        title : "Capi Electro",
        defaultVolume : 0.2
    },
    1 : {
        asset : "Projet/Sounds/V2",
        title : "Capi Jazz moderne",
        defaultVolume : 0.2
    }
}, {
    defaultTrack : 0,
    autoStart : true
});
```

## Core 

Manage playlist with the core class. You have to call `setPlaylist` to change the playlist. It's very usefull if you made a game with multiple environment like water env, woods env. Just switch between the right playlist.

```ts
United.Audio.Core.addPlaylist("Normal",P1);
United.Audio.Core.setPlaylist("Normal");
```