# Legacy Connector documentation

Legacy Connector runs unmodified legacy Forge mods (1.4.7, 1.5.2, 1.6.4, 1.7.10, 1.12.2, 1.20.1 and Beta 1.7.3; 1.2.5 and 1.7.2 are alpha, see [Legacy 1.7.2](Legacy-1.7.2.md)) on NeoForge 1.21.1 by translating them at load time. This is the
technical documentation; the [README](https://github.com/KyleBeep/Legacy-Connector#readme) has installation and the status overview, and the
[compatibility site](https://kylebeep.github.io/Legacy-Connector/) lists how each mod works.

## Pages

| Page | What |
|---|---|
| [Architecture](Architecture) | Loader, shim, synthesized API, runtime; the legacy loader behaviour that is reproduced |
| [Coremods](Coremods) | Legacy coremods that patch Minecraft itself: how their hooks are recorded and replayed, what works, what cannot, how to add a place |
| [Cache and Redistribution](Cache-and-Redistribution) | What the translation cache contains, the provenance watermark, why translated jars are not loaded from mods/ |
| [Bridges](Bridges) | Outdated dependencies replaced by modern mods, and every engine bridge with its state |
| [Library candidates](Library-Candidates) | Modern libraries that could replace hand-rolled code |
| [World generation](World-Generation) | Biomes, world types, structures, fluids and input |
| [Original worlds](Original-Worlds) | Converting a world saved by 1.7.10 to 1.12.2 Forge |
| [Mod dimensions](Mod-Dimensions) | Dimensions registered by legacy mods, runtime dimensions, mixed 1.7.10/1.12.2 packs |
| [Name mappings](Name-Mappings) | Readable names for numbered dimensions, biomes and unreadable block/item ids; the resolved table |
| [Entities](Entities) | Entity hosts, AI, attributes, renderers and models |
| [Rendering](Rendering) | Textures, block models, tile entity renderers, item renderers |
| [Resource packs](Resource-Packs) | Which namespace, folders and blockstate names a resource pack for a legacy mod uses |
| [Fabric 1.20.1](Fabric-1.20.1.md) | Fabric mods of 1.20.1, translated for Sinytra Connector (off by default; about 30 mods start in automatic tests, nobody has played with them yet) |
| [Fabric 1.19.2](Fabric-1.19.2-Estimate.md) | The same for Fabric mods of 1.19.2: design and first tables (off by default, one server start) |
| [Fabric 1.18.2](Fabric-1.18.2.md) | The same for Fabric mods of 1.18.2 (off by default; a first small set loads on a test server) |
| [Fabric 1.16.5](Fabric-1.16.5.md) | The same for Fabric mods of 1.16.5 (on by default; a first set of six mods loads on a test server and in a test client) |
| [Create and Sable](Create-and-Sable) | Legacy blocks on Create contraptions and Aeronautics/Sable ships |
| [Recipes](Recipes) | Changing legacy recipes with data packs, KubeJS and MineTweaker |
| [Configuration](Configuration) | `config/legacyconnector.properties` |
| [Diagnostic switches](Diagnostic-Switches) | Every `-Dlegacyconnector.*` system property: type, default, what it does (generated from the code) |
| [Diagnostics](Diagnostics) | Runtime ledgers (swallowed failures, stub and miss census, world generation and render audits), the in-game probe, the triage script |
| [Performance](Performance) | Measured memory, frame rate and startup cost |
| [Diagnostics](Diagnostics) | What the report files, the bug report bundle and the offline probe tell you: the translation-time audit (overrides the layer never calls, fields nobody updates, stubs, reflection misses), how to read it, how to extend it |
| [Troubleshooting](Troubleshooting) | Start-up failures (Mixin modules, file names, missing dependencies), join failures such as "length wider than 21-bit", measuring join payload sizes |
| [Compatibility and status](Compatibility-and-Status) | Status per legacy version, known issues, reading the report |
| [Development](Development) | Building, testing, project layout |
| [Mixin audit](Mixin-Audit) | Every mixin of the layer checked against the performance mods (Sodium, FerriteCore, ModernFix, C2ME...): rules for new mixins |
| [Gameplay test log](Gameplay-Test-Log) | What has been exercised in a real client, per version |
| [Addon API](Addon-API) | Writing addons for legacy mods |
| [Version estimates and plans](Version-Estimates-and-Plans) | Index of the per-version estimates, corpus measurements, the version roadmap, host upgrade notes and planning pages |
