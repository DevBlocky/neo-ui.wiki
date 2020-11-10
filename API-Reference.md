This page serves as a basic documentation to all of the methods, functions, and objects that are used when interacting with the `neo-ui` script. If this is your first time using `neo-ui`, it is **highly** recommended to read the [Getting Started](#TODO) article before this.

---

# Object Definitions

## Menu Object

| Key Name   | Value Type   | Description                                                                 |
|------------|--------------|-----------------------------------------------------------------------------|
| `id`       | `any`        | A unique identifier for the menu object.                                    |
| `title`    | `string`     | The main title of the menu, displayed at the top of the menu.               |
| `subtitle` | `string`     | The sub title of the menu, displayed below the main title.                  |
| `index`    | `number`     | The current index of the selected item on the menu.                         |
| `buttons`  | `buttonId[]` | An array of the button IDs, in order of how they are displayed on the menu. |

## Button Object

| Key Name       | Value Type                       | Description                                                           |
|----------------|----------------------------------|-----------------------------------------------------------------------|
| `id`           | `any`                            | A unique identifier for the button object.                            |
| `text`         | `string` \| `string[]`           | A string that is the main left-aligned text of the button.            |
| `textTemplate` | `string` \| `null`               | An optional parameter containing the custom HTML template for `text`. |
| `desc`         | `string` \| `string[]` \| `null` | The description of the button, displayed at the button of the menu.   |
| `descTemplate` | `string` \| `null`               | An optional parameter containing the custom HTML template for `desc`. |
| `list`         | `string[]` \| `null`             | The array containing items to be displayed at the list of the button. |
| `listIndex`    | `number`                         | The current index of the `list` displayed.                            |
| `check`        | `boolean` \| `null`              | The check status of the button, or `null` for no checkbox.            |

---

# Client Exports

## `get`

### Parameters
None

### Returns
[Global Namespace object](#global-namespace)

### Description
This will provide the caller with the global namespace object. To see the functions inside of the global namespace object, see [Global Namespace](#global-namespace).

### Example
```lua
Neo = exports('neo-ui'):get()
```

---

# Client Events

## `neo:get`

### Parameters
None

### Description
Triggering this event will subsequently trigger the `neo:set` event with the global namespace object as the parameter. To see the functions inside of the global namespace object, see [Global Namespace](#global-namespace).

### Example
```lua
AddEventHandler('neo:set', function(neo)
    Neo = neo
end)

Citizen.CreateThread(function()
    TriggerEvent('neo:get')
end)
```

---

# Global Namespace

## `Neo.init`

### Parameters
None

### Returns
State Manager Unique ID

### Description
Creates a new internal instance of a state manager (or `sm` for short). It returns the ID of that state manager, which you provide when calling subsequent functions in the global namespace.


## `Neo.destroy`

### Parameters
 * `sm` - State Manager Unique ID

### Returns
Nothing

### Description
Destroys the internal instance of a state manager and all associated menus and buttons.


## `Neo.createMenu`

### Parameters
* `sm` - State Manager Unique ID
* `title` - The `title` value of the [menu object](#menu-object)
* `subtitle` - The `subtitle` value of the [menu object](#menu-object)

### Returns
Menu Unique ID

### Description
Creates a new internal menu object based on the parameters, and provides the Menu Unique ID which can be used on subsequent calls.


## `Neo.createButton`

### Parameters
* `sm` - State Manager Unique ID
* `text` - The `text` value of the [button object](#button-object)

### Returns
Button Unique ID

### Description
Creates a new internal button object based on the parameters, and provides the Button Unique ID which can be used on subsequent calls.


## `Neo.destroyMenu`

### Parameters
* `sm` - State Manager Unique ID
* `menuId` - Menu Unique ID

### Returns
Nothing

### Description
Removes a menu object and all references from internal resource memory.


## `Neo.destroyButton`

### Parameters
* `sm` - State Manager Unique ID
* `buttonId` - Button Unique ID

### Returns
Nothing

### Description
Removes a button object from internal resource memory, cleans up references, and removes it from all menus it was on.