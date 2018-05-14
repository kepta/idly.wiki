Welcome to Idly-Gl's User Guide.

# Map

Idly-gl has two primary mouse intents, which are `hover` and `select`.

## Hover

You can hover over an entity by simply putting your mouse on top of it. The entity would start showing an orange highlight around it.

![image](https://user-images.githubusercontent.com/6966254/39990840-44048fd8-578b-11e8-806c-c27c7264d217.png)

## Selection

You can select an entity by clicking on it. The entity would appear to have a blue highlight around it.

![image](https://user-images.githubusercontent.com/6966254/39990884-6c1bb6a4-578b-11e8-9fcd-b4a00e932507.png)

## Visualing Turn Restriction

Currently Idly-Gl only provides visualization of Turn Restrictions on the map. You can spot a turn restriction by seeing a gray highlight around the members of the entity.

![image](https://user-images.githubusercontent.com/6966254/39991261-8f3f818c-578c-11e8-916f-1a29a92ad804.png)

The gray highlight around an entity suggests that it is a part of turn restriction. If you bring your mouse on this area it will highlight the Turn restriction.

![39991682-f00829fa-578d-11e8-9e67-1469ec803c1a](https://user-images.githubusercontent.com/6966254/39991881-961d10bc-578e-11e8-83fb-2b0954c79f47.png)

**Note: It might possibly be confusing on how to Select a turn restriction. By definition restrictions are just a collection of other entities, bringing mouse near any member entity will only select/hover that member. If you want to select the turn restriction, make sure your mouse stays in the gray highlight of turn restriction!**

`Selecting`/`Hovering` it will show colours around it.

![image](https://user-images.githubusercontent.com/6966254/39991497-5b11fe02-578d-11e8-91ff-c87a530d2450.png)

* `from` member will have a light violet highlight around them.
* `via` members would have gray highlight around them.
* `to` member can either have `red` indicating `no` and `violet` indicating `only`.

# UI

![39989573-f6bd8156-5787-11e8-860c-94e253aa670f](https://user-images.githubusercontent.com/6966254/39989868-bfef50ae-5788-11e8-97fe-fc1b31c896e6.png)

## Action Bar

* You can change the opacity on all idly-gl's layer by clicking the `🌘` button.
* Clicking the `?` will open up this document.
* Clicking the Entity ID will take you Openstreemap's website.

## Tabs

The Idly-Gl UI can be broken down into 4 tabs (`Info`, `Tags`, `Tree`, `Layers`), each serving a special purpose.

### Info

The `Info` tab shows the basic information related to entity.

![image](https://user-images.githubusercontent.com/6966254/39988847-0ff30bb6-5786-11e8-9ac8-9b4054819820.png)

### Tags

The `Tags` tab shows all tags of the entity.

![image](https://user-images.githubusercontent.com/6966254/39990158-889b2bea-5789-11e8-88a5-22b2d5eada89.png)

### Tree

The `tree` tab helps you figure out what other entities are associated with it. It can tell you all the relations the selected entity is part of or all the members of the current relation.

![image](https://user-images.githubusercontent.com/6966254/39992367-2955b630-5790-11e8-905c-e47f1fe0e18b.png)

* Clicking on any of the entity would let you `hover` over that entity and also open a `Peak` window below the Tree.
* You can use this `Peak` window to quickly glance over the entity's information.
* Clicking on the button `◎` on the extreme right of the entity ID will let you select the entity.
* If an orange circle appears next to entity ID, it indicates it is being currently `hovered`, whereas a blue circle would indicate that the entity is currently `selected`.
* Clicking the `►` would let you expand the current entity to see all the entities that are related to it.

### Layers

![image](https://user-images.githubusercontent.com/6966254/39991134-24cbac5e-578c-11e8-959a-ae7d6ea39000.png)

The colouring of the layers has been directly copied from iD editor's colouring scheme, if you find an entity which is rendered differently in iD, it would be helpful to open a Github [issue](https://github.com/kepta/idly/issues/new) so I can fix it.
