# API Reference

This page contains references to all functions or methods that are able to be called externally. Internal handlers and methods will not be listed here since they are not relevant to developers looking to use this resource.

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
