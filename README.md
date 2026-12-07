# Swappable Weapon Prosthetics (Barotrauma mod)

A mod for **Barotrauma** (v1.15.34.1) that adds hand mode toggling to the weapon prosthetics from the **Home & Harbor Expansion**, so they behave like the multi-mode prosthetics (armblade, utility arm, propulsion arm) already do in vanilla.

Мод для **Barotrauma** (версия 1.15.34.1), добавляющий переключение режимов «имплант ↔ обычная кибер-рука Потомков» для оружейных протезов из дополнения **Home & Harbor** — по аналогии с тем, как это уже работает у клинка, инструментальной и пропульсионной руки в ваниле.

## What it does / Что делает мод

In vanilla, these arm prosthetics are locked in weapon mode (`SwappableProsthetic ForceMode="1"`), so you can never use the arm as a normal hand. This mod removes the lock and adds proper hand sprites, letting you toggle between modes with the fire-mode hotkeys (`PreviousFireMode` for the left arm, `NextFireMode` for the right arm — same keys as for the utility/armblade prosthetics):

В ваниле эти протезы рук зафиксированы в режиме оружия (`SwappableProsthetic ForceMode="1"`), поэтому руку нельзя использовать как обычную. Мод снимает блокировку и добавляет спрайты кибер-кисти, позволяя переключаться между режимами горячими клавишами режима огня (левая рука — `PreviousFireMode`, правая — `NextFireMode`, те же клавиши, что у инструментальной руки и клинка):

| Prosthetic / Протез | Identifier |
|---|---|
| Kinetic Hammer / Кинетический молот | `kinetichammerprosthetic` |
| Flamer Arm / Рука-огнемёт | `flamerarmprosthetic` |
| HMG Arm / Рука-HMG | `prosthetichmgarm` |
| Harpoon Gun Arm / Рука-гарпун | `prostheticharpoongun` |

Mode 0 shows a cybernetic hand and frees the hand slot so you can hold items normally; mode 1 deploys the weapon.

В режиме 0 отображается кибернетическая кисть, а слот руки освобождается — можно брать предметы как обычной рукой. В режиме 1 выдвигается оружие.

## Requirements / Требования

- Barotrauma v1.15.34.1
- Home & Harbor Expansion (DLC) — the mod only overrides items defined by the DLC.
- Enable the mod **after** the Home & Harbor Expansion in the mod list.

## Installation (local) / Установка (локально)

Copy the folder into `Barotrauma/LocalMods/` and enable it in the Mods menu **below** the Home & Harbor Expansion.

Скопируйте папку в `Barotrauma/LocalMods/` и включите мод в меню модов **ниже** Home & Harbor Expansion.

## Testing / Тестирование

Debug console (F3):

```
spawnitem kinetichammerprosthetic inventory
spawnitem flamerarmprosthetic inventory
spawnitem prosthetichmgarm inventory
spawnitem prostheticharpoongun inventory
```

Install the prosthetic, then use the fire-mode hotkey to toggle.

## Notes / Примечания

- Pure XML mod, no code; safe to enable/disable and compatible with existing saves (override applies to prefabs).
- Existing prosthetics in old saves pick up the new behavior on load.
- Crude (cyborg enemy) variants are intentionally not modified.
- Textures and sounds are taken from the Home & Harbor Expansion content, which is required for this mod anyway.

## Files / Структура

```
filelist.xml
Content/
  Items/Prosthetics/ProstheticsOverride.xml   # overrides for the 4 prosthetics
  Items/Prosthetics/Prosthetics.png           # sprite atlas (from H&H)
  Items/Prosthetics/OTHER_prostheticBladeSwitch.ogg
  Items/Prosthetics/OTHER_prostheticToolSwitch.ogg
  UI/InventoryIconAtlas.png                   # inventory icons (from H&H)
```
