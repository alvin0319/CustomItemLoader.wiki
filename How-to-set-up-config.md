# Basic config format

The basic config format is as follow:

```yaml
items:
  item_name: item data
```

so, there are some properties that must provided the item data

`id`, `meta`, `namespace`, `name`, `texture`

The `id` property is the id of item. The id must not be duplicated with existing item.

The `meta` property is meta(damage) of item, but it must be always 0(zero) because I didn't implemented complex data.

The `namespace` property is the identifier of item, well known as `minecraft:item_name`, but you can't use minecraft's namespace because they blocked minecraft namespace. You can write this as `yourawesomeitemnamespace:your_awesome_item_name`

The `name` property is the name of item, this will be displayed on screen when player held the item.

The `texture` property is the path of item texture. This will be located at `textures/items/your_item_name.png`, **DO NOT INCLUDE EXTENSION AND PATH**

# Additional properties

`allow_off_hand`: if true, you can equip this item in offhand, but You must use my [OffHand](https://poggit.pmmp.io/p/OffHand) to use this, default is false.

`can_destroy_in_creative`: if true, you can destroy the blocks in creative, default is false. (integer format)

`creative_category`: This is the cartegory of item, 1 is construction, 2 is nature, 3 is items, default is 1. (integer format)

`hand_equipped`: if true, player will equip item like food, default is true. (boolen format)

`max_stack_size`: The max stacks of the item's size, default is 64. (integer format)

`mining_speed`: speed of mining, default is 1. (TODO: find out how to use this) (float format)

`durable`: if true, item will be registered as durable. you also need to set `max_durability` property. default is false. (boolen format)

`max_durability`: This will set the max durability of item, no defaults for this property. (integer format)

`food`: if true, item will be registered as food so that players can eat this item. default is false. (boolen format)

`can_always_eat`: if true, player can eat this item always (even player doesn't hungery). default is false. (boolen format)

`nutrition`: This will set the amount of hunger filled when eating an item. default is 1. (integer format)

`saturation`: This will set the amount of saturation to be filled when ingesting an item. default is 1. (integer format)

`residue`: This will set the item to be returned when eating an item. (ex: beet soup) default is empty (array format)

# Example config

```yaml
items:
  hammer:
    id: 1001
    meta: 0
    namespace: "custom:hammer"
    name: hammer
    allow_off_hand: true
    max_stack_size: 64
    texture: hammer
    durable: true
    max_durability: 64
    mining_speed: 10
  customfood:
    id: 1002
    meta: 0
    namespace: "custom:customfood"
    name: customfood
    food: true
    can_always_eat: false
    nutrition: 2
    saturation: 1
    residue:
      id: 1 # this will give stone
      meta: 0
```