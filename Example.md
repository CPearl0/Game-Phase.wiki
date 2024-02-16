```JavaScript
// In startup_scripts
StartupEvents.postInit(event => {
	GamePhase.addItemRestriction("wool", "minecraft:white_wool");
	GamePhase.addItemModRestriction("ae", "ae2");
	GamePhase.addDimensionRestriction("end", "minecraft:the_end");
});
```