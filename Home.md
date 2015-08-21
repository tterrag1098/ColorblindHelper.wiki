# What is this mod?

Colorblind Helper is a mod that allows you to customize the look of any item in the game, to better distinguish certain items from others.

The main use of this is for those players who are colorblind. For colorblind players, many items, such as ingots, ingot blocks, conduit types (*cough* Vaygrim), etc. are very hard to distinguish from one another. This mod aims to fix that.

___

##  How do I use it?

Upon first launching with this mod, a new file will be generated in the config folder, `colorblind.json`. This contains all the customizations for items. By default it includes many overlays for common ingots.

For help with writing JSON configs in my mods, read [this page](https://github.com/wyldmods/KitchenCraft/wiki/JSON-Tips-and-Tricks).

The JSON objects you will be writing for this mod have 4 fields. The first field is always required, and that is the `stack` field. See [here](https://github.com/tterrag1098/CustomThings/wiki/Defining-a-Custom-ItemStack) for help on defining ItemStacks.

The following 3 fields are `overlay`, `overlayColor`, and `underlay`. All of these are strings but are interpreted in different ways.

### The `overlay` field

`overlay` is the text to draw on top of the item. This text will appear in the top left corner, like so:

![](http://i.imgur.com/ZCflu9s.jpg)

In the above case, iron ingot has this JSON code:

```json
{
    "stack": "ingotIron",
    "overlay": "Fe"
},
```

It doesn't stop at simple text though, if you begin the overlay string with a `#` character, you can specify a shape to draw in that corner. For example, #circle gives this (the one on the right):

![](http://i.imgur.com/VavFcYm.png)

Here's a list of valid shapes:

- `square`
- `circle`
- `triangle`
- `star`
- `plus`
- `cross` (this is an X shape)
- `horiz_bar` (a horizontal rectangle)
- `vert_bar` (a vertical rectangle)
- `square_outline` (unfilled square)
- `diamond`

### The `overlayColor` and `underlay` fields

`overlayColor` and `underlay` are both colors, represented as strings. "How can a color be represented as a string?" you may ask. It's simple, the colors are given in ARGB format, meaning hex codes, starting with alpha (transparency), then red, green and blue. You can use a site like [colorpicker](http://www.colorpicker.com/) to find a color you like.

For example, a light purple color can be accomplished with the string "90EE99FF". The actual color part is only the last 6 digits, that is, ["EE99FF"](http://www.colorpicker.com/ee99ff).

Here is that light purple color used in the `underlay` field (the one on the left):

![](http://i.imgur.com/VavFcYm.png)

Alpha is a more complicated concept. The "alpha" of a color is how transparent it is. "FF" is full opacity, you cannot see through it at all, and "00" is completely invisible. **Alpha does not apply to text, only to shapes and the underlay.**.