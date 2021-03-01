# Developer Docs
**IMPORTANT: This is specific to CustomItemLoader v2.0.0.**

* Get the registered items
```php
$items = \alvin0319\CustomItemLoader\CustomItemManager::getItems();
```
* Register new item
```php
$item = new \alvin0319\CustomItemLoader\item\CustomItem("CustomItem", [
    "id" => 1002,
    "meta" => 0,
    "namespace" => "custom:mycustom"
    "name" => "CustomItem",
    "texture" => "custom"
]);
\alvin0319\CustomItemLoader\CustomItemManager::registerItem($item);
```