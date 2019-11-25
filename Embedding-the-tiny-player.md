The Efflux Tiny Player can be used to play back an Efflux song using a lightweight, headless JavaScript API which can be embedded in a web page or used in demos. The Tiny Player reuses the same code as the full blown Efflux application to ensure songs and instruments sound the same, have the same features and remain in sync whenever updates occur.

# !! TINY PLAYER IS STILL UNDER DEVELOPMENT !!

## Building the Tiny Player

Simply execute the following command from the repository root (after having resolved all NPM dependencies) :+1: 

```
npm run tiny
```

after which _./dist/tiny.js_ is created. This file can be included in a webpage and will expose an Object called _eTiny_ onto Window.

## Tiny Player API

The eTiny Object exposes the following methods:

```
window.eTiny = {
    load: function( xtkObject ),
    play: function(),
    pause: function()
};
```