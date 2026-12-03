# TMSA Trent Muslim Students Association (Demo Website) the entire project I've worked on

This project’s pages, files, and uploads as this browser tab had them at export.
Anything left out is listed below by me but you can seek clarification by emailing me at kamilmbaig@gmail.com

## Contents

- `Header.dc.html`
- `Main.dc.html`
- `canvas.json` — the main canvas basically: its pages, where each artboard and everything else sits, its notes and shapes
- `assets/` — this is the files uploaded to the design (images, fonts, media)
- `_runtime/` — basically what runs the pages in a browser, noot part of the design

## Uploaded files

Any Images, fonts and media uploaded to the design are written once each under
`assets/` — 1 in this export — and the exported files are refer to them there. A
reference a script puts together while the page runs (for example
`"/_blob/" + id`) is not rewritten and does not load from this folder.

A page in a subfolder could not show an upload that reaches it through a script, a data
file or an imported component, because those files link to `assets/` from a different folder? im unsure tbh

## Viewing

To view a page, start a local web server in this folder (for example `python3 -m http.server`), then open an artboard’s `.dc.html` file through it. Opening the file directly may not work, because some browsers block its scripts, I have yet to personally test the mobile version tho. 

## Left out of this export

The export never includes hidden files (files whose names start with a dot) or
files the editor keeps for its own use. I think this is good practice and have done similarly on other assignments of mine. Idm sharing if asked. 
