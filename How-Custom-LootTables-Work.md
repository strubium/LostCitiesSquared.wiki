## Creating a Custom LootTable
Custom Tables are stored in <code>src/main/resources/assets/lostcities/loot_tables/chests</code> in json files.

You set how many items are chosen with <code>"rolls": {"min": 2,"max": 5}</code> (This will at least 2 items and at most 5)

Items can be added like this. <code>"min"</code> is the minimum of that item and <code>"max"</code> is the maximum. You can also set <code>"min"</code> to 0 to make the item more rare
```json
"entries": [
        {
          "type": "item",
          "name": "minecraft:paper",
          "functions": [
            {
              "function": "set_count",
              "count": {
                "min": 1,
                "max": 3
              }
            }
          ],
          "weight": 5
        }
      ]
```

Once you have created a loottable.json, you then must make it spawn in buildings. You can do that in the file <code>src/main/resources/assets/lostcities/citydata/conditions.json</code>

Here is a example from conditions.json. <code>"factor"</code> is the chance for it to appear in place on the default <code>"value"</code> is the name as declared in your loottable.json file, and <code>"inpart"</code> is the only building it will appear in.   
```json
      {
        "factor": 20,
        "value": "lostcities:chests/raildungeonchest",
        "inpart": "rail_dungeon2"
      },
```
If you want your LootTable to spawn in more than one building, but not all of them, you must make another factor amout. (Ex: Don't do "inpart": "rail_dungeon2", "rail_dungeon" )

## Registering your LootTable
You're nearly done! But you must register you LootTable in <code>src/main/java/mcjty/lostcities/setup/ModSetup.java</code> 

Example:
<code>LootTableList.register(new ResourceLocation(LostCities.MODID, "chests/lostcitychest"));</code>   