### If you wish to introduce a new effects processor:

You can. You can take inspiration from the existing FILTER, DELAY, OVERDRIVE, etc. modules and create your own. In order to make your new custom effect usable (and save-able) within the program be sure to follow the next checklist:

1. Create messages to update existing engine properties (_AudioController.handleBroadcast()_)
2. Update _AudioController.reset()_ to unset changes / restore defaults to module
3. Implement UI in _InstrumentController_, and handling to broadcast messages for update (see #1)
4. Describe new properties in _InstrumentFactory_ (create type definition and creation function)
5. Update _InstrumentFactory.loadPreset()_ to create defaults for legacy presets (when applicable)
6. Create method to create module instance in _ModuleFactory_, also add methods to apply configurations onto module instances
7. Update _SongValidator_ to add the modules to legacy song instruments (allows songs saved in application versions prior to introduction of the new module to use the new module upon opening)
8. Update _SongAssemblyService_ to (de)serialize the properties for the module into/from a saved project (also increment factory version to identify whether saved projects support the new module)
9. Update _ModuleUtil.applyRouting()_ to connect the module to the appropriate in- and outputs so you can actually HEAR the results.
