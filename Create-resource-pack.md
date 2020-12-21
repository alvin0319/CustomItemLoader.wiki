This plugin have automatic resource pack creation, so you need to put the item png file to resource pack.

# Commands

#### Basic command
The main command of this plugin is `rsc`

## Args
|args|description|usage|
|---|---|---|
|create|Create resource pack folder|/rsc create &lt;pack name&gt; &lt;pack description(optional)&gt;|
|additem|Add an item to resource pack|/rsc additem &lt;pack name&gt; &lt;item name&gt; &lt;item identifier&gt;|
|makepack|Pack the folder resource pack to MCPACK format|/rsc makepack &lt;pack name&gt;|

The order of these commands should be `create -> additem -> makepack`

**Make sure you put the item textures in the textures/items/ folder before making the pack**
**Also item textures name should be `itemname.png`**