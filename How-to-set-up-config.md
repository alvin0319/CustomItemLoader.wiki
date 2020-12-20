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

The `namespace` property is the namespace of item, well known as `minecraft:item_name`, but you can't use minecraft's namespace because they blocked minecraft namespace. You can write this as `yourawesomeitemnamespace:your_awesome_item_name`

The `name` property is the name of item, this will be displayed on screen when player held the item.

The `texture` property is the path of item texture.