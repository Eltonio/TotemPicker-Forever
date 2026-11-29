# Changelog

## 1.0.0
- First public release.
- The bar now always shows what the game's totem bar holds, so it matches what Call of the Elements drops: a slot left empty in the game's bar shows as the empty slot, and a totem set there with an older rank is recognised. Before, the bar could show a totem that the Call would not drop.

## 0.3.4 (beta)
- `/tpk diag` now also shows the game language, the Language option and the language of the addon texts, to help with reports.
- Options: removed a temporary option used during the beta tests.

## 0.3.3 (beta)
- Totem lists: new last entry, **empty slot** (greyed element icon with a cross). Any click on it leaves that element empty in the current totem set: it is also cleared in the game's totem bar, so Call of the Elements drops no totem of that element. The element button then shows the crossed icon and does nothing on left click; right click still opens the list to pick a totem again.
- The choice is saved per totem set (Elements, Ancestors, Spirits), like the totems.

## 0.3.2 (beta)
- Totem lists: left and right clicks are swapped, as suggested by players. **Left click now drops the totem** (active totem unchanged), **right click makes it the active totem** (and sets it in the game's totem bar for Call of the Elements). Middle click is unchanged: drop it and make it active.
- Element buttons, Call button and handle: no change.

## 0.3.1 (beta)
- New name: TotemPicker Forever (was TotemBar Forever during the private tests). New folder, command `/tpk`; settings and key bindings from the test versions are not carried over.
- Options window: its width now follows the longest text, so labels never overflow (French texts were cut).
- New option: language (game language, English or Français), applied after a reload.
- English README.

## 0.3.0 (beta)
- Cooldowns: totems with a real cooldown show a dark sweep and the remaining time (centre, yellow) on their icon in the lists and on the element button when they are the active totem. The global cooldown is ignored.
- Totem duration on the element button is now a thin bar that empties plus the time (white), on the edge opposite to the colour strip, so it never hides the cooldown.
- New option: show totem cooldowns.

## 0.2.0 (beta)
- Call button: no more list. Left click casts the current Call; right click switches to the next known Call and its totem set (useful once Call of the Ancestors is learned).
- Drag handle: always visible, blue when unlocked, translucent black when locked. Left drag moves (unlocked only), Shift + right click locks/unlocks, Shift + middle click opens the options. Matching tooltips.

## 0.1.0 (beta)
- First version: element bar, per-element lists (left = set active, right = drop, middle = both), Call button with set switching, Totemic Recall.
- Options: icon size, spacing, list spacing, bar orientation, list direction, element colours, timers, tooltips, lock, hide Blizzard bar.
- Key bindings and /tpk diag.
