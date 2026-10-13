# Icon Restyle

Icon Restyle (`local_iconrestyle`) lets you change how Moodle draws its icons, in one place, without touching a theme and
without writing code. You choose an icon in a grid, change its colour, its shape, add a gradient or an outline, or replace
it with a file of your own, and every page of the site shows it. A change can apply to the whole site or only to a category,
a course or an activity, to some kinds of page or some parts of a page, and to one colour mode of Moodle.

![The icon designer](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/designer-overview.png)

## How to read this manual

Start with the row that looks like what you want to do and read the chapters in that order.

| You want to | Read, in this order |
|---|---|
| **Change your first icon** (about two minutes) | [Getting started](Getting-started) |
| **Learn the whole designer** | [The designer](The-designer) → [Finding icons](Finding-icons) → [Editing an icon](Editing-an-icon) |
| **Make a look apply only somewhere** (a course, a category, some pages, the dark mode) | [Places and colour modes](Places-and-colour-modes) |
| **Give one look to many icons**, or copy a colour mode to another | [Finding icons](Finding-icons) (choosing several icons) → [Copying looks](Copying-looks) |
| **Move customisations between sites** | [Export and import](Export-and-import) |
| **Set the limits, permissions and the command line** | [Administration](Administration) |
| **Fix something that does not look right** | [Troubleshooting](Troubleshooting) |
| **Know how it behaves on a very large site** | [Performance report](Performance-report) |

## The chapters

| Chapter | What it explains |
|---|---|
| [Getting started](Getting-started) | Open the designer and change your first icon in two minutes. |
| [The designer](The-designer) | Every part of the screen. |
| [Finding icons](Finding-icons) | Search, filter, sort and choose several icons at once. |
| [Editing an icon](Editing-an-icon) | Every control of the editing panel: looks, colour, artwork, shape, spacing, effects and filters. |
| [Places and colour modes](Places-and-colour-modes) | Limit a look to a category, a course, an activity, some pages or a colour mode. |
| [Copying looks](Copying-looks) | Give the look of one icon to many, or copy one colour mode to another. |
| [Export and import](Export-and-import) | Move customisations between sites, or choose which ones to take. |
| [Administration](Administration) | Settings, limits, permissions and the command line. |
| [Troubleshooting](Troubleshooting) | What to check when something does not look the way you expect. |
| [Performance report](Performance-report) | The benchmarks of the plugin on a default and on a very large site. |

## Who it is for

- **Site managers** who want the icons of their Moodle to follow the identity of their institution.
- **Course designers** who want the icons of one course or one activity to stand out.
- **Administrators** who move the same look between a test site and production.

You need the capability `local/iconrestyle:manage` to use the designer, which managers have by default. Exporting and
importing needs `local/iconrestyle:exchange`.

## Install it, report a problem

The plugin, its installation steps and its settings are in the [repository](https://github.com/didactika/moodle-local_iconrestyle). Found something wrong?
Open an [issue](https://github.com/didactika/moodle-local_iconrestyle/issues) with your Moodle and PHP versions, the theme, the icon and what you expected to see.
