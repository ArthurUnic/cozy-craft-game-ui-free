# Cozy Craft · Free sample

Build a small inventory for your next game jam. Unzip this folder and use the
transparent PNGs straight away. The SVGs contain editable paths and gradients.

- **8 icons** in `icons/png/` and `icons/svg/` — sword, potion, log, coin,
  heart, star, settings and bag. Each PNG is 128 × 128 px.
- **3 components** in `ui/png/` and `ui/svg/` — parchment panel, green primary
  button (normal, hover, pressed) and inventory slot with a selection overlay.
- **6 UI textures** in each format. The matching stretch borders are recorded
  in `nine_slice.json` in source pixels, including transparent padding.

## Build a panel

1. Use `panel_parchment.png` as a 9-slice image. Set left and right to 48,
   top to 48 and bottom to 54. Try a 400 × 300 px panel.
2. Place `inventory_slot.png` inside it. Center a 64 px icon and draw
   `inventory_selected.png` at the slot size over the selected cell.
3. Assign the three primary button PNGs to normal, hover and pressed.
   Put the text in your engine. The 200 × 68 px art has no baked-in labels.

In Godot use NinePatchRect → Patch Margin. In Unity choose Sprite (2D and UI),
Full Rect, then Sprite Editor → Border and set the UI Image Type to Sliced.
For HTML, save this beside the `ui` folder in an HTML file.

```html
<div style="box-sizing:border-box;width:400px;height:300px;border:solid transparent;
  border-width:48px 48px 54px;
  border-image:url('ui/png/panel_parchment.png') 48 48 54 48 fill stretch">
  <img width="64" src="icons/png/bag.png" alt="Bag">
</div>
```

## Want the full kit?

On the Cozy Craft demo page, open **Pro pack · $19** for the complete list.
Choose the email option to request a launch notice if checkout is still closed.
No payment is taken by email. Pro includes all 48 icons, 12 component families,
a sprite sheet, native import files and commercial use.

This sample is for non-commercial prototypes and game jams. See
`LICENSE_FREE.txt` before sharing a build.

