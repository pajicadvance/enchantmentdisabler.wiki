## General info

- It's recommended to edit the configuration using the in-game configuration menu to avoid syntax errors. Connecting to a server as an OP and editing this config will also sync the changes to the server so there is no need to manually edit the config located on the server.
- You can find all of the enchantment IDs by typing `/enchant @p ` in the chat and the game will bring up suggestions which show all the IDs.
- Disabling an enchantment after obtaining it on an item or enchanted book will NOT delete the enchantment from the item. You'll have to destroy the item manually.

## Disabling enchantments

### Using the in-game configuration menu

1. Launch the game and load into a world.
2. Open the mods menu, select Enchantment Disabler and open its configuration screen.
3. Click on the Disabler sub-menu.
4. Click on "Edit map..." next to "Disabled Enchantments".
5. Scroll down and click on the + icon to add a new entry.
6. In the text box, type the ID of the enchantment.
7. Click "Edit..." next to the text box you just typed the ID in.
8. By default, every enchantment added to the list will be disabled from all sources. To allow a source, click on the button next to the source to change it from False to True.
9. Add as many enchantments as you want to the list, then exit and save the config.
10. Restart the game for the changes to apply.

### Editing the configuration file manually

1. Go to `.minecraft/config/enchantmentdisabler` and open `config.toml` with a text editor.
2. Locate the following section:
    ```
    [disabler]
    disabledEnchantmentsV2 = [  ]
    ```
    This is where you'll be adding entries.
    Note the V2 in the name! The other list without the V2 does nothing.
3. Add entries like this:

    `[ "minecraft:fortune", { table = false, loot = false, trade = true } ]`

    This entry will restrict the Fortune enchantment to only appear in villager trades.
4. While adding more entries, separate them with commas. Here's an example of a valid list:
    ```
    [disabler]
    disabledEnchantmentsV2 = [
        [ "minecraft:fortune", { table = false, loot = false, trade = true } ],
        [ "minecraft:efficiency", { table = true, loot = false, trade = false } ],
        [ "minecraft:mending", { table = false, loot = false, trade = false } ]
    ]
    ```

## Modifying enchantment max levels

### Using the in-game configuration menu

1. Launch the game and load into a world.
2. Open the mods menu, select Enchantment Disabler and open its configuration screen.
3. Click on the Max level limiter sub-menu.
4. Click on "Edit map..." next to "Max levels".
5. Scroll down and click on the + icon to add a new entry.
6. In the left text box, type the ID of the enchantment.
7. In the right text box, type the max level you want for the enchantment.
8. Add as many enchantments as you want to the list, then exit and save the config.
9. Restart the game for the changes to apply.

### Editing the configuration file manually

1. Go to `.minecraft/config/enchantmentdisabler` and open `config.toml` with a text editor.
2. Locate the following section:
    ```
    [maxLevel]
    maxLevels = [  ]
    ```
    This is where you'll be adding entries.
3. Add entries like this:

    `[ "minecraft:fortune", 1 ]`

    This entry will restrict the Fortune enchantment to level 1.
4. While adding more entries, separate them with commas. Here's an example of a valid list:
    ```
    [maxLevel]
    maxLevels = [
        [ "minecraft:fortune", 1 ],
        [ "minecraft:efficiency", 3 ],
        [ "minecraft:protection", 5 ]
    ]
    ```
    Note that you can also set a max level higher than the vanilla maximum.