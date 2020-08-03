# The Visuals
Each component has at least two SVG files to display. One of these is the one shown in the item navigation bar where you drag components from, and the other(s) are shown on the canvas when dragged and dropped.
## itemnav SVG file
The itemnav SVG looks like this:
```svg
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" width="60" height="30">
<path d=" INPUT PATH HERE "
stroke="black" stroke-width="1" stroke-linecap="round" fill="none"></path>
</svg>
```
I like to use [this editor/viewer from rapidtables](https://www.rapidtables.com/web/tools/svg-viewer-editor.html) because it is straightforward unlike a lot of other SVG editors out there. Copy the code above into there and modify `INPUT PATH HERE` to be the actual path ([read up on paths here](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths)). Some icons require more than just a path (i.e. circles and other neat shapes). You can edit these however you like, this is just some starter code.

If you're making an analog component, put your itemnav SVG file into the site/public/img/analog/icons folder, where you will see additional subfolders for each category of component. For digital, site/public/img/icons.  

Additionally, you'll need to add your component as an object in either the analognavconfig.json or the digitalnavconfig.json file. Remember what you put in the `"id"` field, this will be important later. The `"label"` field is what is shown underneath the component in the itemnav, and the `"icon"` field is where you put your itemnav SVG file name.