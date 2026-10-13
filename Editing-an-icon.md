# Editing an icon

Open an icon and the **Style** tab shows its controls in eight groups. Open one group at a time, or several together.

Three rules hold for every control:

- A control that is **empty** means *Moodle's own value*. A control that has a value shows a small cross or a **Default** button
  that takes it away again.
- Everything you change shows at once in the preview and is **saved on its own**, a moment after you stop.
- Every value is checked and kept inside the ranges listed here, on the server too, so a value that is out of range is never
  stored.

Below the groups, **Remove this customisation** deletes the look of this icon in the place you are looking at.

For the top of the panel (title, preview, copy button and tabs) see [The designer](The-designer).

## Quick looks

![Quick looks](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/edit-quick-looks.png)

One click gives the icon a complete look. A quick look gives shape, spacing and border and **keeps the colours you already
chose**, so choosing one never undoes a colour.

| № | Control | What it does |
|---|---|---|
| 1 | The row of looks | The looks that fit the kind of icon you opened. Activity icons offer *Remove Moodle's colour*, *Put in a box* and *Pill*. Other icons offer *Tile*, *Badge* and *Outline*. |
| 2 | **Tile** | A rounded tile in a light colour. |
| 3 | **Badge** | A round badge in the main colour of the theme with a white icon. |
| 4 | **Outline** | A round border around the icon. |
| 5 | Hint | Repeats that a look keeps your colours. |

Activity icons: **Remove Moodle's colour** takes away the coloured box Moodle gives them and nothing else, **Put in a box**
puts a rounded box around the icon and **Pill** makes it a long rounded box with a soft shadow.

## Colour

![Colour](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/edit-colour.png)

| № | Control | What it does |
|---|---|---|
| 1 | Colour picker | The small square opens the colour picker of the browser. |
| 2 | Hex box | Takes a code such as `#e83e8c`, or `#e83e8c80` with transparency; `rgb()`, `rgba()`, `hsl()` and `hsla()` are accepted too. A value that is not valid is marked and not saved. |
| 3 | Cross | Clears the colour, so Moodle's own is used again. |
| 4 | Theme colour list | Offers **every colour the active theme declares**, such as `--bs-primary`. Start typing to search it. |
| 5 | **Background colour** | The colour behind the icon (called **Box colour** for activity icons). The first colour, **Foreground colour** (**Icon colour** for activity icons), is the one above it. |
| 6 | **Gradient colour** | A second colour: with it set, the background becomes a gradient from the background colour to this one. |
| 7 | **Gradient angle** | The direction of the gradient, from 0 to 360 degrees in steps of 5. It rests at 135. |
| 8 | Number box | Type the exact value of the slider instead of dragging it. Every slider has one, and a **Default** button that takes its value away. |

A colour chosen from the theme **keeps following the theme**: change the colours of the theme and the icon follows. A fixed
colour typed as a code never changes.

### The list of theme colours

![The list of theme colours](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/edit-theme-colours.png)

| № | Part | What it shows |
|---|---|---|
| 1 | The box | Start typing the name of a variable, such as `primary` or `--bs-success`. |
| 2 | The list | Each entry has a swatch, the name of the variable and the colour it has now. Light, dark and the special choices of the site come first. |
| 3 | An entry | Click it to use it. The panel says when there are more entries than it shows, and then you can type the name. |

## Replace the icon

![Replace the icon](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/edit-artwork.png)

| № | Control | What it does |
|---|---|---|
| 1 | **Upload an icon (SVG, PNG or WebP)** | Replaces Moodle's icon with a file of your own. SVG files are cleaned and PNG and WebP files are decoded and written again, so a file can never carry a script. |
| 2 | The file | Shows the name of the file that is in use. Its cross takes the artwork away and the icon goes back to Moodle's own. |

A single-colour file can be recoloured with the foreground colour. If the colour cannot be applied, a message says so and the
file keeps its own colours.

## Shape and border

![Shape and border](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/edit-shape.png)

| № | Control | Values | What it does |
|---|---|---|---|
| 1 | **Shape** | Default, Square, Rounded, Circle, Pill | The shape of the box around the icon. |
| 2 | **Corner radius** | 0 to 100 px | An exact radius instead of a shape. |
| 3 | **Border width** | 0 to 12 px | The thickness of the border. |
| 4 | **Border style** | Solid, Dashed, Dotted, Double | How the border is drawn. |
| 5 | **Border colour** | Any colour | Takes the same three forms of colour as above. |

The outline is drawn outside the border and takes no room:

| № | Control | Values | What it does |
|---|---|---|---|
| 6 | **Outline width** | 0 to 12 px | The thickness of the outline. |
| 7 | **Outline offset** | 0 to 20 px | The gap between the border and the outline. |
| 8 | **Outline colour** | Any colour | The colour of the outline. |

## Spacing and size

![Spacing and size](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/edit-spacing.png)

| № | Control | Values | What it does |
|---|---|---|---|
| 1 | **Padding** | 0 to 3 em on each side | The air between the icon and its box. |
| 2 | The link | on / off | While linked, the four sides move together. Unlink it to set one side only, which keeps a row of icons aligned when only the top or the bottom needs air. |
| 3 | **Margin** | −1 to 3 em on each side | The air between the box and its neighbours. A negative value pulls them closer. |
| 4 | **Scale** | 25 % to 400 % | Makes the icon larger or smaller. A large icon pushes its neighbours aside instead of covering them. |

## Rotation and flip

![Rotation and flip](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/edit-transform.png)

| № | Control | Values | What it does |
|---|---|---|---|
| 1 | **Rotation** | −180° to 180° | Turns the icon. |
| 2 | **Skew horizontally** | −45° to 45° | Slants the icon sideways. |
| 3 | **Skew vertically** | −45° to 45° | Slants the icon up or down. |
| 4 | **Flip horizontally** | on / off | Mirrors the icon left to right. |
| 5 | **Flip vertically** | on / off | Mirrors the icon top to bottom. |

## Effects

![Effects](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/edit-effects.png)

| № | Control | Values | What it does |
|---|---|---|---|
| 1 | **Opacity** | 0 % to 100 % | How solid the icon is. |
| 2 | **Shadow** | None, Soft, Medium, Strong, Glow, Inner, Lifted, Hard | A shadow of the box. |
| 3 | **Icon shadow** | None, Soft, Medium, Strong, Glow | A shadow that follows the shape of the glyph and not its box. |
| 4 | **Shadow colour** | Any colour | The colour of both shadows. |
| 5 | **Blend with the background** | Normal, Multiply, Screen, Overlay, Darken, Lighten, Difference | How the icon mixes with what is behind it. |
| 6 | **When the pointer is over it** | None, Grow, Shrink, Lift, Tilt, Fade | A short transition when the pointer is over the icon, and nothing that runs by itself. |

## Filters

![Filters](https://raw.githubusercontent.com/wiki/didactika/moodle-local_iconrestyle/images/edit-filters.png)

| № | Control | Values | Rests at |
|---|---|---|---|
| 1 | **Brightness** | 0 % to 200 % | 100 % |
| 2 | **Contrast** | 0 % to 200 % | 100 % |
| 3 | **Saturation** | 0 % to 300 % | 100 % |
| 4 | **Grayscale** | 0 % to 100 % | 0 % |
| 5 | **Hue** | −180° to 180° | 0° |
| 6 | **Sepia** | 0 % to 100 % | 0 % |
| 7 | **Invert** | 0 % to 100 % | 0 % |
| 8 | **Blur** | 0 to 20 px | 0 |

## What costs something

Blur, shadows, filters and a few other effects make the browser paint an icon in an extra step, so each design has a **cost**, and
the cost of a whole site is limited (see [Administration](Administration)). What adds to it: **blur**, either **shadow**, a
**blend** other than Normal, a **hover** effect, each colour filter that is not at its resting value, any move (a scale other than
100 %, a rotation, a flip or a skew) and an opacity below 100 %. Everything else, such as shape, spacing, border, outline and
colour, costs nothing. When a change would go past a limit it is refused whole and a red message says which limit.

## Shared glyphs

Moodle sometimes draws two icons with the same glyph, for example `a/setting` and `t/edit`. They cannot be styled apart, so the
panel says **This glyph is shared by 2 icons including this one: changing it changes all of them.** Close the message with its
cross when you have read it.

## Next

Say where the look applies in [Places and colour modes](Places-and-colour-modes), or give it to other icons in
[Copying looks](Copying-looks).
