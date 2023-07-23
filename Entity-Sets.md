# About Entity Sets

Entity set in Fivem is a set of entities of a certain mlo that can be switched on or off and provide different variations of props inside an interior. This is a very useful feature for creating interiors with different variations of props and furniture. For example, you can create a house with different furniture and props inside, and then switch between them using the entity set.

## What entity sets are included in the mlo?

- Logistic Company
    - `gcom_lc_garage_1` [(defaut garage)](https://media.discordapp.net/attachments/1123497785740775474/1127180080284717076/update_2.png?width=1193&height=671)
    - `gcom_lc_garage_2` [(garage with storage)](https://media.discordapp.net/attachments/1123497785740775474/1127180079651356742/update_1.png?width=1193&height=671)

## Why our scripts do not include entity set switching?

We do not include entity set switching in our scripts because it is a very simple feature that can be easily implemented in your script. We do not want to overload our scripts with unnecessary features. The problem with implementing entity sets is that every buyer wants a different entity set switching system. Some want to switch entity sets using a command, some want to switch them using a menu or to switch sets using a marker, others want to integrate the switch in another script and so on. Therefore, we decided to leave this feature to the buyers to implement it in their own way.

## Are there free scripts for entity set switching? (on the internet)

We didn't find any free scripts for entity set switching on the internet except some mod menus that have this feature. If you know any free script for entity set switching, please let us know and we will add it here.

## How to implement entity set switching in my script?

We will show you how to implement entity set switching in your script using the example of the Logistic Company mlo.

### 1. Create a client event or thread for entity set switching

```lua
-- Client event
RegisterNetEvent('my_script:switchEntitySet', function(entitySet)
    -- code here
end)
```

or 

```lua
CreateThread(function()
    -- code here
end)
```

### 2. Activate the entity set
> Entity set is activated one time (not every frame) so you need to activate it only once.

```lua
    -- inside an event or thread
    local interiorId = GetInteriorAtCoords( 0.0, 0.0, 0.0 )
    ActivateInteriorEntitySet( interiorId, entitySet )
```
*check Extra Info for how to get coords*
- `interiorId` - interior id of the mlo, used to activate the entity set
- coordinates inside `GetInteriorAtCoords` are coordinates of the mlo (inside the interior)
- `entitySet` - name of the entity set to activate (example: `gcom_lc_garage_1`)

**Links:**
- [GetInteriorAtCoords](https://docs.fivem.net/natives/?_0xB0F7F8663821D9C3)
- [ActivateInteriorEntitySet](https://docs.fivem.net/natives/?_0x55E86AF2712B36A1)

### 4. Deactivate the entity set

```lua
    -- inside an event or thread
    local interiorId = GetInteriorAtCoords( 0.0, 0.0, 0.0 )
    DeactivateInteriorEntitySet( interiorId, entitySet )
```
*check Extra Info for how to get coords*
- `interiorId` - interior id of the mlo, used to deactivate the entity set
- coordinates inside `GetInteriorAtCoords` are coordinates of the mlo (inside the interior)
- `entitySet` - name of the entity set to deactivate (example: `gcom_lc_garage_1`)

**Links:**
- [GetInteriorAtCoords](https://docs.fivem.net/natives/?_0xB0F7F8663821D9C3)
- [DeactivateInteriorEntitySet](https://docs.fivem.net/natives/?_0x420BD37289EEE162)

### 4. Refresh the interior

```lua
    -- inside an event or thread after activating or deactivating the entity set
    RefreshInterior( interiorId )
```

**Links:**
- [RefreshInterior](https://docs.fivem.net/natives/?_0x41F37C3427C75AE0)

### Extra Info and Tips

- Entity sets **MUST** be activated for every client that is near the interior, because entity sets are not synced between clients automatically. (the function is client-side only)
- You **MUST** use `RefreshInterior` after activating or deactivating the entity set, otherwise the entity set will be activated or deactivated, but the changes will not be visible.
- If you activate an entity set, you **MUST** deactivate it before activating another entity set, otherwise the sets will overlap.
- You can use `IsInteriorEntitySetActive` to check if the entity set is active or not. [link](https://docs.fivem.net/natives/?_0x35F7DD45E8C0A16D)
- To get coordinates you can use `/acoord` command on the server