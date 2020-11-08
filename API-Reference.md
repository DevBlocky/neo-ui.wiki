This page serves as a basic documentation to all of the methods, functions, and objects that are used when interacting with the `neo-ui` script. If this is your first time using `neo-ui`, it is **highly** recommended to read the [Getting Started](#TODO) article before this.

---

## Object Definitions

### Menu Object

| Key Name   | Value Type   | Description                                                                 |
|------------|--------------|-----------------------------------------------------------------------------|
| `id`       | `any`        | A unique identifier for the menu object.                                    |
| `title`    | `string`     | The main title of the menu, displayed at the top of the menu.               |
| `subtitle` | `string`     | The sub title of the menu, displayed below the main title.                  |
| `index`    | `number`     | The current index of the selected item on the menu.                         |
| `buttons`  | `buttonId[]` | An array of the button IDs, in order of how they are displayed on the menu. |

### Button Object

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

## Client Exports

### `get`

#### Parameters
None

#### Description
This export will return global namespace object. To see the functions inside of the global namespace object, see [Global Namespace](#global-namespace).

#### Example
```lua
Neo = exports('neo-ui'):get()
```

---

## Client Events

### `neo:get`

#### Parameters
None

#### Description
Triggering this event will subsequently trigger the `neo:set` event with the global namespace object as the parameter. To see the functions inside of the global namespace object, see [Global Namespace](#global-namespace).

#### Example
```lua
AddEventHandler('neo:set', function(neo)
    Neo = neo
end)

Citizen.CreateThread(function()
    TriggerEvent('neo:get')
end)
```

---

## Global Namespace

TODO
