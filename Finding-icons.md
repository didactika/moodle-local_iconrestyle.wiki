# Finding icons

Moodle has hundreds of icons. The search and the filters get you to the ones you want, and the same narrowing is what *Select*
and *All shown* work on.

## Search

Type in **Search icons**. The search looks at the full name (`core:a/setting`, `mod_forum:monologo`, `activity:assign`) and
needs every word you type.

## Filters

Press **Filters** next to the search. The button shows a round badge on its corner with the number of filters that are on, so it does not grow when you apply one, and the panel opens below it.

![The filters panel](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/filters.png)

| № | Part | What it is for |
|---|---|---|
| 1 | Header | The title of the panel. |
| 2 | Reload icon | The circular arrow of Moodle. It resets every filter at once and is dimmed while no filter is on. |
| 3 | Chips | The options of a section. Pass the pointer over one and it lifts and takes the accent colour, so you can see which one a click will turn on; a chip that is on shows a check mark. |
| 4 | **Sort by** | A list with the order of the grid. |

The sections, from the top:

| Section | Narrows to |
|---|---|
| **Type** | Font icons, image icons (every image that Moodle can show, from core, its subsystems, the plugins and the themes, in any format Moodle serves) or activities. |
| **Status** | Customised, not customised, or sharing a glyph. |
| **Sort by** | Catalogue order, name, component, or customised first. |
| **What it customises** | Icons that have colours, shape and border, spacing and size, rotation, skew and flips, effects, a replacement icon, or a look limited to some pages or regions. An icon must have all you choose. |
| **Where it applies** | Customisations for the whole site, a category, a course or an activity. |
| **Colour mode** | Customisations for the light or the dark mode (only when your site has colour modes). |
| **Purpose** | The purpose of an activity: assessment, collaboration, communication, content and so on. |
| **Component** | One or several components, with how many icons each has. Type to find one. |

Within a section, choosing several options shows the icons that match **any** of them, except in *What it customises* and
*Status*, where an icon must match **all** of them. The icon in the header of the panel clears every filter at once.

Because the panel only shows a number, many filters never take room away from the icons.

## Choose several icons

Press **Select** in the toolbar. Every customised icon gets a round box, and a bar appears under the grid:

- Click a card to choose it. **Shift+click** chooses everything between two clicks.
- **All shown** chooses every icon that the search and the filters leave visible. **None** clears the choice.
- Icons that were never customised are dimmed, because there is nothing to export for them.
- Leave with the cross or with **Esc**; nothing changes until you press the action button.

![Choosing icons to export](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/select-export.png)

| № | Part | What it is for |
|---|---|---|
| 1 | The bar | Says what the choice is for (*Choose the icons to export*) and holds its actions. |
| 2 | Count | How many icons are chosen, such as *5 chosen*. |
| 3 | **All shown** | Chooses every icon that the search and the filters leave visible. |
| 4 | **None** | Clears the choice. |
| 5 | **Export** | Downloads a package with only the icons chosen. See [Export and import](Export-and-import). |

When your site has colour modes the bar also has a button with a half-filled circle: it copies the looks of the chosen icons to
another colour mode (see [Copying looks](Copying-looks)). The cross on the right leaves the choice.

A useful pattern: filter first (for example *Status → Customised* and *Component → mod_forum*), then press **All shown**
and export or copy exactly those icons.
