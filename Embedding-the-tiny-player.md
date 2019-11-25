The Efflux Tiny Player can be used to play back an Efflux song using a lightweight, headless JavaScript API which can be embedded in a web page or used in demos. The Tiny Player reuses the same code as the full blown Efflux application to ensure songs and instruments sound the same, have the same features and remain in sync whenever updates occur.

The Tiny Player is aimed to be as small as possible and while it reuses the same code as Efflux itself, it does not include Vue nor its reactivity model. Error messages are also kept to a bare minimum. Efforts to squeeze every last byte out of the package are welcomed, but should not come at the expense of readability and maintainability of the shared code. The Webpack configuration of the Tiny Player build is located in _./webpack.config.tiny.js_.

# !! TINY PLAYER IS STILL UNDER DEVELOPMENT !!

## Building the Tiny Player

Simply execute the following command from the repository root (after having resolved all NPM dependencies) :

```
npm run tiny
```

after which _./dist/tiny.js_ is created. This file can be included in a webpage and will expose an Object called _eTiny_ onto Window.

## Tiny Player API

The eTiny Object exposes the following methods:

```
window.eTiny = {
    l: function( xtkObject ),
    p: function(),
    s: function()
};
```
**l** _(load)_ : is invoked with a JSON Object which is basically the definition of an .XTK Object. It is your responsibility to fetch / create this Object outside of the Tiny Player. This method will create the _audioContext_, generate the audio events and setup the instruments and modules for playback. Boolean result / thrown Error will indicate whether the player is ready for playback.

**p** _(play)_  : starts playback of the song. This should be called directly after an interaction event (such as a click) as this will initialize the _audioContext_, the reason being that automatic playback is disabled on certain browsers / devices as the audio should be user initiated.

**s** _(stop)_ : stops playback of the song.