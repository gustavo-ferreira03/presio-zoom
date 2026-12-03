# presio-zoom

A [Presio](https://presio.xyz) plugin that zooms into the current slide from a
desktop: mouse wheel or keyboard to zoom, drag to pan. Every viewer screen
follows the presenter's zoom.

Presio's own zoom is a two-finger pinch, so it needs a touch screen and stays
on the device that pinches. This plugin draws the zoomed part of the page from
the PDF itself, on the presenter's current slide and on every viewer.

## Use

| Action | How |
| --- | --- |
| Turn mouse zoom on or off | `Z`, or the eye button on the current slide |
| Zoom | mouse wheel (at the cursor) while mouse zoom is on |
| Pan | drag the slide while zoomed |
| Zoom in / out without the mouse | the **Zoom +** and **Zoom −** buttons in the bottom bar, or `+` / `-` (around the centre) |
| Back to the whole slide | `0`, a double-click, or the "Zoom" item in the header |

Changing slide goes back to the whole slide. The keys can be rebound in
**Settings → Keyboard shortcuts**, and the largest zoom and the keyboard step
are under **Settings → Plugins → Zoom**.

## Load it

```
https://presio.xyz/?plugins=gustavo-ferreira03/zoom
```

## Notes

- It needs the "Read your deck" permission: it renders the page with
  [pdf.js](https://mozilla.github.io/pdf.js/), loaded from jsDelivr on the
  first zoom.
- While a slide is zoomed, the zoomed page covers it, so a video or GIF on
  that slide is hidden until the zoom is reset.

## Develop

Serve the folder with CORS and load it from there:

```
npx http-server --cors -p 5174 .
https://presio.xyz/?plugins=http://localhost:5174/
```
