You can easily introduce a new effects processor though there are some steps to take before you have integrated it within Efflux. In order to make your new custom effect usable (and save-able) within the program be sure to follow the next checklists:

### Update model

Keep legacy support and backwards compatibility in mind. Basically loading songs/instrument presets that were saved before your processor was introduced should initialize your processor automatically using default values (and in its disabled state).

* Update _instrument-factory.js_ to create the default properties for your processor
* Update _instrument-def.js_ (used for auto complete in IDE's)
* Update _song-validator.js_ to set the default processor properties when loading a legacy song (see _transformLegacy()_-method)
* Update _song-assembly-service.js_ to serialize and deserialize uses of your processor in the songs instruments, keeping legacy support in mind. Also increment the factory version to easier identify whether saved projects should be transformed to include the new processor.

### Update audio renderers

* Update _audio-service.js_ to instantiate your processor for use with the AudioContext (see _setupRouting()_-method) and to create the node structure for your processor (see _applyModules()_-method and related _module-factory.js_)
* Update _module-router.js_ so your processor can be connected in relation to other modules within the instrument (see _applyRouting()_-method)

### Create user interface

* Add the processor controls to _instrument-editor.vue_ (or its child components when appropriate). Create reactive properties that update the renderer layer on change. Also invalidate the current instrument preset when changes are made.

### Making the processor an automatable module

In case your processors properties should be automatable during playback:

* Define the parameters in _automatable-parameters.js_ (also add/create list of short codes)
* Update _module-routes.js_ to apply the changes of your processor gradually (see _applyModuleParamChange()_-method)
* Update _module-param-handler.js_ so short codes can be used when writing directly in the track editor
* Update _module-param-editor.vue_ so the parameters can be automated in the module automation popup window