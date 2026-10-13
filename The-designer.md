# The designer

The designer is one page with a toolbar, a grid of icons and an editing panel that opens when you click an icon. You open it
from **Site administration → Appearance → Icon Restyle → Icon designer**.

## The whole screen

![The parts of the designer, numbered](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/designer-overview.png)

| № | Part | What it is for |
|---|---|---|
| 1 | **Back** | Goes to the page you came from, or to the administration search when there is none. |
| 2 | **Search icons** | Narrows the grid as you type. Every word must appear in the name, so `forum mono` finds `mod_forum:monologo`. The box is highlighted while a search is on. |
| 3 | **Filters** | Opens the filters panel. A round badge says how many filters are on. See [Finding icons](Finding-icons). |
| 4 | **Select** | Turns the grid into a choice, to export icons or to copy a look to them. See [Copying looks](Copying-looks) and [Export and import](Export-and-import). |
| 5 | Icon count | How many icons match the search and the filters. |
| 6 | Save status | *All changes saved*, *Saving…* or *Could not save*. Changes are saved on their own, a moment after you stop changing a control. |
| 7 | Undo and redo | Ctrl+Z and Ctrl+Y. They also undo what a copy did, in one step. |
| 8 | **⋯** menu | Undo, redo, **Export all customisations** and **Import customisations**. |
| 9 | The grid | Every icon that can be customised, among them every image icon that Moodle can show. While the designer loads, grey blocks hold the place of the bar and of the icons. Only the rows you can see are drawn, so a catalogue of thousands of icons opens as fast as a short one. |
| 10 | A card | One icon. See below. |

### The menu

![The menu of the bar](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/toolbar-menu.png)

| № | Item | What it does |
|---|---|---|
| 1 | **Export all customisations** | Downloads a text package with every customisation of the site. See [Export and import](Export-and-import). |
| 2 | **Import customisations** | Opens a package and shows what it would change before it changes anything. |

## The cards

Each card is an icon with its name and the component it belongs to.

- A **blue dot** on a card means the icon has a customisation.
- The **≡** sign on a card means the icon shares its glyph with others: changing one changes all of them.
- The card you have open is outlined. It always shows the latest look you gave it, even before the site has caught up.
- Move through the cards with the arrow keys and open one with Enter. When the pointer is over a card it is highlighted, so you
  know which one a click will open.

## The editing panel

Click a card and the panel opens at the right. Its upper part is always the same:

![The parts of the editing panel, numbered](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/panel-overview.png)

| № | Part | What it is for |
|---|---|---|
| 1 | Title | The name of the icon, such as `core:a/setting`. |
| 2 | Origin | *Customised here* when the icon has a customisation in the place you are looking at, or *Moodle default* when it draws as Moodle does. |
| 3 | **Copy this look to other icons** | Gives the look of this icon, part by part, to the icons you choose in the grid. See [Copying looks](Copying-looks). |
| 4 | **Close** | Closes the panel. Nothing is lost: it was already saved. |
| 5 | Preview mode | **Edited** shows your look, **Original** shows how Moodle draws the icon and **Compare** shows both. |
| 6 | The preview | The icon at 16, 24, 32 and 48 pixels. When your site has colour modes a **Light**/**Dark** switch appears next to the mode, and a line under the preview says whether the colour can be read on that background. |
| 7 | Tabs | **Style** has the controls of the icon and **Places** says where the look applies. |

Below the tabs, the **Style** tab has eight groups of controls, each explained control by control in
[Editing an icon](Editing-an-icon), and the **Places** tab is explained in [Places and colour modes](Places-and-colour-modes). At
the bottom, **Remove this customisation** deletes the look of this icon in the place you are looking at.

## On a small screen

The designer follows the room it has, not the size of the window. On a phone, or when a drawer of Moodle (the blocks, the bookmarks) is open and leaves the content narrow, the grid goes first and the editing panel appears below it, the toolbar wraps to several rows, and the filters panel uses the whole width.

![The designer on a phone](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/mobile.png)

## Light and dark

The designer uses the colours of the active theme and follows Moodle's colour modes. If your site has them turned on, the preview
shows the page in the mode it is in and follows it when you change it.

![The designer in dark mode](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/colour-modes-dark.png)
