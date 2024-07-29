# Multiple Resource Browser Page

![](https://raw.githubusercontent.com/etkmlm/CoreLauncher/master/images/wiki/mbrowser1.png)

![](https://raw.githubusercontent.com/etkmlm/CoreLauncher/master/images/wiki/mbrowser2.png)

[1](#back-button) -
[2](#profile-info) -
[3](#loader-selector) -
[4](#resource-type-selector) -
[5](#search-button) -
[6](#query-box) -
[7](#world-scanner-button) -
[8](#folder-scanner-button) -
[9](#resource-info) -
[10](#remove-button) -
[11](#clear-button) -
[12](#apply-button)

## Back Button

Navigate to the [profile page](Profile-Page).

## Profile Info

1) Profile icon.
2) Profile name.

## Loader Selector

**Available Loaders:**
- Curse Forge
- Modrinth

## Resource Type Selector

**Available Resource Types:**
- Mod
- Resourcepack
- Shader
- World

## Search Button

Starts the search process from the query box. Includes the found resources into the right list, others stay in the box.

## Query Box

Query area to search easily.

Resource type is required.

All queries are read line-by-line, and each line represents one resource. Write like you are searching in the browser.

You have two options to mark the source. You can write the lowercase source name in the query as a word (like `actually additions curseforge` or `actually curseforge additions`), or select directly from the loader selector. If you don't both, the search marks the query as invalid.

## World Scanner Button

Extract all mod names from the selected world, and write them into the query box. Works with only Forge.

## Folder Scanner Button

Extract all mod names from the metadata of the selected mods, and write them into the query box.

If the extraction process fails, it writes the filename of the mod.

## Resource Info

1) Resource icon.
2) Resource name.
3) Authors.
4) Description.

## Remove Button

Removes the resource from the list.

## Clear Button

Clears the list.

## Apply Button

Adds all resources to the profile, then navigates to the [profile page](Profile-Page).